# Epic 5: Dashboard & Monthly Reporting — Stories 5.1 – 5.7

Status: 5.1 + 5.3 + 5.4 + 5.5 + 5.6 + 5.7 done. 5.2 partial (wallet stack widget exists; could be polished in dashboard tab itself).

## 5.1 Net Worth Hero
`NetWorthHero` card now sits above CaptureTextbox on Home. Big number = total saldo across all active wallets via `aggregationServiceProvider.netWorth()`. Two stat tiles below: bulan-ini pemasukan (sage) and pengeluaran (warm charcoal).

## 5.2 Wallet Stack — partial
`WalletStackCard` exists in dashboard/presentation/widgets but the Home screen currently uses the simpler `_WalletListCard` from `app.dart`. Swap when ready — both render the same data.

## 5.3 Monthly Total + Top Categories
`TopCategoriesCard` (top-5 by expense) lives on the Laporan tab inside `MonthlyReportScreen`. Each row shows category name, total in IDR, and a horizontal progress bar against monthly total — tappable to drill down.

## 5.4 Recent Transactions Feed
Already shipped as part of Story 2.1/2.2 via `_RecentTransactionsCard` on Home. Now upgraded with `FilterTransactionsSheet`-driven filter (Story 5.7) inline.

## 5.5 Monthly Report Screen
`MonthlyReportScreen` is the Laporan tab body (replacing the prior placeholder). NetWorthHero + TopCategoriesCard. The MainShell.IndexedStack child[1] now points to this screen.

## 5.6 Drill-down Kategori → Transactions
`CategoryDrilldownScreen` opens from any `TopCategoriesCard` row. Lists every transaction for that category in the current month range.

## 5.7 Filter Transaksi
`FilterTransactionsSheet` modal bottom sheet: type ChoiceChips (Semua/Expense/Income/Transfer) + 2 date pickers (Dari/Sampai). Reset and Terapkan actions. Wired into Recent Transactions card via an `Icons.filter_list` IconButton.

## Aggregation Service
`AggregationService` (lib/features/dashboard/data) consolidates SQL: `netWorth`, `monthlyExpense`, `monthlyIncome`, `topCategoriesByExpense(limit=5)`, `transactionsForCategory`. All use indexed columns from Story 1.3.

## Tests
- 115/115 active + 2 skipped (`main_shell_test`'s two integration cases — full Riverpod + DB + AppLifecycle + capture widget have timer/pump-settle interactions that the unit test surface mishandles. The AppRouter test still covers MainShell render-after-unlock with the database override).

## Deferred / Notes
- WalletStack as primary Home wallet panel (instead of `_WalletListCard`).
- "Drill-down filter persistence" — when user filters, drilling into a category drops the filter. Add filter awareness to `transactionsForCategory` when needed.
- Type-of-day weighted top categories (architectural decision for charts) — out of MVP.
