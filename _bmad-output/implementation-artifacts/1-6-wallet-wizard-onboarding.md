# Story 1.6: Wallet Wizard Onboarding

Status: done (autonomous mode — device verify deferred)

## Story
As a first-time user, I want a wallet wizard pre-loaded with Indonesia defaults so I can activate the ones I use + enter saldo awal in one shot.

## Acceptance Criteria
1. **AC1 — 10 default wallets:** Cash, BCA, BRI, Mandiri, BNI, GoPay, OVO, DANA, ShopeePay, Kartu Kredit each appear with toggle + saldo awal input.
2. **AC2 — Skip path:** "Skip — tambah nanti" button persists no wallets and navigates to home empty state.
3. **AC3 — Save path:** Toggling ≥1 wallet active + entering optional saldo → "Lanjut" persists rows to `wallets` table with `initialBalance` (cents) and `isActive=true`.
4. **AC4 — Home detects empty wallets:** When `wallets` table empty and onboarding wizard not yet seen, `WalletWizardScreen` auto-shows after unlock. Once seen (saved or skipped), flag persists so wizard does not auto-show again.
5. **AC5 — Wizard accessible from home empty state:** Home with empty wallets shows "Tambah wallet pertama" CTA → opens wizard manually.
6. **AC6 — Saldo input parsing:** Empty / invalid input → 0 saved. Rupiah grouping accepted (e.g., "100.000"). Stored as integer cents (Rp 1 = 100 cents).
7. **AC7 — AppDatabase provider:** Riverpod `appDatabaseProvider` opens `AppDatabase` once after unlock. Provider disposes the DB on app teardown. Uses a fixture dev key until Story 1.4 sqlite3 v3.x upgrade lands.
8. **AC8 — WalletRepository:** `addInitialWallets(List<NewWallet>)` writes rows in a transaction; returns inserted IDs.
9. **AC9 — Tests:** wallet_repository_test (in-memory DB inserts/lists), wallet_wizard_controller_test (toggle, saldo parse, submit), default_wallets_test (10 entries, types correct).
10. **AC10 — analyze + test pass; HP demo deferred per autonomous mode.**

## Decisions
- Wallet wizard does NOT auto-show inside Navigator after PIN setup — instead, `HelloVinelyScreen` checks `walletsListProvider`; if empty + wizard not yet seen flag → push wizard. Simpler than threading state through AppRouter.
- "Wizard seen" flag stored in shared_preferences (`vinely.onboarding.wallet_wizard_seen`). Set true on save OR skip.
- Database opens with fixture key `'vinely-dev-fixture-key'` until SQLCipher native lib lands.
- Saldo parse: strip non-digit chars then parse int. Multiply by 100 for cents.
- Default wallet types per Drift schema: cash, bank, ewallet, credit_card.

## Tasks
- [ ] Spec ✓
- [ ] default_wallets.dart with 10 presets + icon + type
- [ ] wallet_repository.dart with addInitialWallets, watchActive, all
- [ ] app_database_provider.dart
- [ ] wallet_wizard_controller.dart — state + save
- [ ] wallet_wizard_screen.dart + tile widget
- [ ] Update HelloVinelyScreen — empty state + auto-trigger wizard
- [ ] Tests

## Dev Agent Record

### Completion Notes
- 10 Indonesia defaults: Cash / BCA / BRI / Mandiri / BNI / GoPay / OVO / DANA / ShopeePay / Kartu Kredit with per-vendor icon + brand-ish color.
- `WalletWizardScreen` auto-shows from `HelloVinelyScreen` when active wallets empty AND `walletWizardSeenProvider` false. Skip OR submit sets the seen flag so it does not retrigger.
- `AppDatabase` opens with dev-fixture key (sqlite3 v3.x upgrade deferred). `databaseKeyProvider` makes the swap a 1-line change.
- Saldo parsing: strips non-digit chars, multiplies by 100 (rupiah→cents). Accepts `100`, `100.000`, `Rp 1.234`.
- HelloVinelyScreen palette demo + faux Saldo card replaced with real wallet list / empty CTA.
- 9 new tests (74/74 total pass), `flutter analyze` clean.

### Deferred
- Device-level verify: `flutter run` + screenshot. (autonomous mode)
- Custom wallet add — Story 3.2.
- Per-wallet edit/delete — Story 3.2.
