# Story 2.8: Transaction Notes

Status: done (autonomous)

## Summary
`note` column already exists in `transactions` table (Story 1.3 schema). Both CaptureConfirmSheet and EditTransactionSheet expose an "Tambah catatan" expandable field (default collapsed). Max 200 chars enforced via `TextField.maxLength`. The recent transactions card shows a small `sticky_note_2_outlined` icon next to merchant when `note` is non-empty.

## Deferred
- Full `TransactionDetailScreen` (read-only) — current edit sheet doubles as detail view. A dedicated detail page can land later if needed (e.g., when receipts attach in Story 2.3).
