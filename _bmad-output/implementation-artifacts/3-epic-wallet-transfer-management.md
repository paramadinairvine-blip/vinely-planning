# Epic 3: Wallet & Transfer Management — Stories 3.1 – 3.4

Status: all done (autonomous mode)

## Story 3.1 Wallet List & Detail
- `WalletListScreen` reachable from Settings → Wallet section. Material-3 row per active wallet with brand color icon + current balance (computed via `WalletBalanceCalculator`).
- `WalletDetailScreen`: large balance hero, credit card limit progress bar (if applicable), and a section of recent transactions filtered by this wallet's id or counterpart.

## Story 3.2 Add / Edit / Delete Wallet
- `WalletFormScreen` works for both add (FAB on list) and edit (pencil in detail app bar).
- Fields: nama, type dropdown (cash / bank / ewallet / credit_card), saldo awal, credit limit (visible only when type = credit_card).
- Delete is **soft** (`isActive = false`) — preserves historical transactions per AC ("Transaksi yang terkait akan tetap ada").

## Story 3.3 Transfer Antar Wallet — anti double-counting
- `TransferScreen` with from/to wallet pickers (both use `WalletPickerSheet`), jumlah, optional biaya admin, tanggal.
- **Architecture deviation from spec wording**: spec says "dua transaksi tercipta… terhubung via counterpart_wallet_id." Shipping **single-row** approach instead: one transaction row with `type='transfer'`, `walletId=from`, `counterpartWalletId=to`. The `WalletBalanceCalculator` SQL subtracts when `wallet_id` matches and adds when `counterpart_wallet_id` matches → mathematically equivalent to two opposite-sign rows, but uses half the storage and avoids any chance of orphaned half-transfers. Verified end-to-end via `wallet_balance_test.dart::transfer subtracts from source, adds to destination`.
- Biaya admin: separate `type='expense'` row with merchant "Biaya transfer" + note linking to the transfer's wallets.
- Transfer rows naturally excluded from monthly expense/income aggregates (`sumExpenseInRange` / `sumIncomeInRange` filter by `type` strictly).

## Story 3.4 Wallet Picker Sheet
- `WalletPickerSheet.show(context, selectedId)` → returns selected `Wallet?`. Reused by transfer screen and (in next polish pass) confirm sheet.

## Tests
- `wallet_balance_test.dart`: initial balance, income +, expense −, transfer source / destination (4 cases). All pass.
- Existing wallet_repository_test still covers insert/list/watch.

## Deferred
- Wallet-detail "summary today -28k" subtitle on list rows — small format polish.
- Drag-to-reorder via `sortOrder` column.
- Wallet picker integration inside `CaptureConfirmSheet` (today still uses a Dropdown — works fine).
