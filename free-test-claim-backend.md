# Free test "claim" — required backend change

**Status:** backend change required · client side already implemented in this repo
**Repos:** client `quizly_market_new` · backend `quizly_market_backend` (Go, branch `samandar`)

---

## 1. Problem

A free test (e.g. the shared `startapp=188D212BAA` deep link — "Makroiqtisodiyot
(1-qism)", *"Bepul va hamma uchun ochiq"*) opens straight into the **paid purchase
flow** ("Sotib olish"). A free test should instead be **added to the user's
collection** in one tap and opened — no payment UI.

### Why it lands on the purchase screen

The deep link / recommendation taps route by `is_purchased`:

- `is_purchased == true`  → `testMode` (take the test)
- `is_purchased == false` → `purchaseTest` (buy screen)

For a free test the user hasn't claimed yet, the backend returns
`is_purchased == false` (there is no `test_purchases` row), so it is funnelled into
the buy screen. See client `lib/src/common/dependency/widget/splash_screen.dart`
(deep link) and `lib/src/feature/recommendation/state/*` (card taps).

### Why the client can't just "add" it today — the backend blocks it

The only "add to collection" primitive the client can call is
`POST /api/payments/tests/:id/purchase`. For a free test the backend **rejects** it:

`internal/modules/payment/service.go` → `saleableTest()`:

```go
if t.Price == 0 || t.IsFree {
    return t, ErrTestIsFree          // "test is free, no purchase needed"
}
```

`saleableTest()` is shared by both `PurchaseTest` (wallet) and
`InitiateTestPurchase` (card checkout), and the handler maps `ErrTestIsFree` to
**HTTP 409 Conflict** (`internal/modules/payment/handler.go:101,136`).

So a free test can be *attempted* by anyone (`service.go:330`
`entitled := t.EffectivelyFree() || ...`), but it can never be **owned** — it stays
out of "My Tests" and keeps reading as `is_purchased == false`.

---

## 2. Required change

Let the **wallet** purchase endpoint `POST /api/payments/tests/:id/purchase`
**claim** a free test instead of rejecting it: insert a `test_purchases` row at no
cost. The backend already has the exact primitive — `repo.GrantAccess` (used by the
admin grant) — which inserts an idempotent row with **no charge, no cashback, no
wallet transaction**:

`internal/modules/payment/repository.go:1330`

```go
func (r *repository) GrantAccess(ctx context.Context, userID, testID uuid.UUID) error {
    _, err := r.db.ExecContext(ctx,
        `INSERT INTO test_purchases (user_id, test_id) VALUES ($1, $2) ON CONFLICT DO NOTHING`,
        userID, testID,
    )
    return err
}
```

(`price_paid` is nullable — left NULL here = "granted, not bought".)

### Proposed edit — `service.PurchaseTest`

`internal/modules/payment/service.go` (around line 332). `saleableTest` already runs
the not-found / draft-hidden / own-test gates **before** the free check, so when it
returns `ErrTestIsFree` those gates have passed and it is safe to claim:

```go
func (s *service) PurchaseTest(ctx context.Context, userID, testID uuid.UUID, expectedPrice *int64) error {
    t, err := s.saleableTest(ctx, userID, testID, expectedPrice)

    // Free test → claim it (grant a 0-cost entitlement) instead of charging.
    // not-found / draft / own-test are already rejected by saleableTest above.
    if err == ErrTestIsFree {
        ok, e := s.repo.IsPurchased(ctx, userID, testID)
        if e != nil {
            return e
        }
        if ok {
            return nil // idempotent: already in the user's collection
        }
        return s.repo.GrantAccess(ctx, userID, testID) // repo call → no owner notification
    }

    if err != nil {
        return err
    }

    // ---- existing paid path unchanged ----
    ok, err := s.repo.IsPurchased(ctx, userID, testID)
    if err != nil {
        return err
    }
    if ok {
        return ErrAlreadyPurchased
    }
    if err := s.repo.PurchaseTest(ctx, userID, testID, t.FinalPrice); err != nil {
        return err
    }
    s.notifyPurchase(ctx, userID, testID, t.FinalPrice)
    return nil
}
```

### Semantics this must honor

- **No charge, no wallet tx, no cashback.** Use `s.repo.GrantAccess` (not
  `s.repo.PurchaseTest`, which deducts balance and credits cashback). Calling
  `repo.PurchaseTest` with price `0` would also create spurious `amount: 0` wallet
  and cashback ledger rows — avoid it.
- **No owner notification.** Call `s.repo.GrantAccess` directly, **not**
  `s.GrantAccess` (which calls `notifyPurchase` — meant for admin grants). A free
  self-claim earns the owner nothing, so no "someone bought your test" push.
- **Idempotent.** Already-claimed → return `nil` (204), not `ErrAlreadyPurchased`,
  so re-opening the link never errors.
- **Owner guard preserved.** The owner of a free test still hits `ErrOwnTest` inside
  `saleableTest` (checked before the free branch) → 409, as today.

### What stays unchanged

- **Card checkout** `POST /api/payments/tests/:id/checkout` keeps returning
  `ErrTestIsFree` → 409. You never pay by card for a free test, and the client never
  calls checkout in the free flow.
- **Handler / routes.** No change. `PurchaseTest` already returns **204 No Content**
  on success and the error switch already maps the paid cases. The free path now
  simply reaches 204.

---

## 3. Client side (already done in `quizly_market_new`)

On the test-detail screen, a free test (`price == 0 || price == null`) now renders as
a one-tap **claim-and-start** instead of a purchase:

- Payment-method selector is hidden; the CTA reads *"Testni boshlash"*.
- The CTA calls `POST /api/payments/tests/:id/purchase` (wallet, empty body) — i.e.
  the claim above — then drops the user straight into `testMode`; no "purchased"
  dialog.
- Title no longer shows "Sotib olish" for free tests.

Files: `lib/src/feature/my_tests/screen/purchase_test_screen.dart`,
`lib/src/feature/my_tests/state/purchase_test_screen_state.dart`,
`lib/src/feature/my_tests/bloc/my_test_cubit.dart` (reuses `purchaseTest`).

**Deploy coupling:** until the backend change ships, the free-test CTA returns
**409 `ErrTestIsFree`** and shows the error dialog. Ship both together.

---

## 4. Result after the change

- Opening a free test's link → one-tap "Testni boshlash" → test is claimed
  (`test_purchases` row, `price_paid = NULL`) and opened.
- `is_purchased` becomes `true` → the test now shows in **My Tests**, and future
  deep-link opens route straight to `testMode`.
- No balance movement, no cashback, no owner notification.

> Note: "My Tests" already unions *started* attempts (`library.go` `lib_src`), so a
> free test surfaces there once answered even without this change — but it would read
> `is_purchased == false` and keep re-entering the buy screen. The claim row is what
> makes it a real owned entry.

---

## 5. Tests to add (backend)

- `PurchaseTest` on a **free** test by a non-owner → 204, a `test_purchases` row
  exists, wallet balance **unchanged**, **no** cashback/wallet ledger rows.
- Repeat claim → 204 (idempotent), still one row.
- Owner claiming **own** free test → 409 `ErrOwnTest`.
- Card `checkout` on a free test → still 409 `ErrTestIsFree`.

---

## 6. Alternative (not recommended)

A dedicated `POST /api/payments/tests/:id/claim` (customer-auth) that calls
`repo.GrantAccess` for `price == 0 || is_free` tests only. Cleaner URL semantics, but
needs a new route **and** a client change. Reusing `/purchase` (above) needs **zero**
further client work, so prefer it.
