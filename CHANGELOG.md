# Changelog

## 0.2.0 - 2026-12-15

Click SHOP-API hardening.

- **Security:** a Complete must carry the same `click_trans_id` as its Prepare. A Complete that points at
  another payment's `merchant_prepare_id` is now refused with `-6` instead of confirming it.
- A failed Click payment (Complete with `error < 0`) now cancels only that payment attempt, not the order.
  The customer can pay the same order again with a new Click transaction. Repeats of a cancelled Complete
  keep returning `-9`.
- `ClickPrepare.cancelled` and `ClickPrepare.asCancelled()`. `ClickBackend.cancel` docs now say to mark the
  prepare cancelled and keep the order payable; use `ClickOrderStatus.cancelled` only for orders your shop
  cancelled itself.
- `InMemoryClickBackend.cancel` follows the new rule.
- Dev dependency `lints` accepts 4.x to 6.x.
- `analysis_options.yaml` records the 120-column page width, so `dart format .` and pub.dev's scoring match
  CI (current pana would otherwise take 10 points for formatting).
- README roadmap no longer uses `[x]` checkboxes, which dartdoc reported as unresolved references.
- 55 tests.

**Upgrading:** if your `ClickBackend.cancel` marked the whole order cancelled, change it to mark the prepare
record cancelled and return it with `cancelled: true` from `findPrepare`. Nothing else changes.

## 0.1.0 - 2026-11-02

First release.

- `PaymeCheckout` and `ClickCheckout`: build checkout links, with sandbox support and input validation.
- `PaymeMerchantHandler`: the full Payme Merchant API (`CheckPerformTransaction`, `CreateTransaction`,
  `PerformTransaction`, `CancelTransaction`, `CheckTransaction`, `GetStatement`, `ChangePassword`).
- `ClickMerchantHandler`: the Click SHOP-API (Prepare and Complete) with MD5 signature verification.
- Money helpers in tiyin: `formatSom`, `parseSomToTiyin`, `somToTiyin`.
- `InMemoryPaymeBackend` and `InMemoryClickBackend` reference implementations.
- Client-safe entry point `package:uz_payments/checkout.dart`.
- 52 tests.
