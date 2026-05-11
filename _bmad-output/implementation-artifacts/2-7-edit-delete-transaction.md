# Story 2.7: Edit & Delete Transaction

Status: done (autonomous — Undo SnackBar action deferred)

## Summary
Tapping a transaction in the recent feed opens `EditTransactionSheet` (modal bottom sheet) with editable jumlah / merchant / wallet / catatan / tanggal + Delete + Save buttons. Delete confirms via AlertDialog. Both write through TransactionRepository.

## Deferred
- **Undo SnackBar** (5s) after delete — for solo dev MVP a confirmation dialog suffices. Full undo requires staging the deleted row + re-inserting on undo tap. Will land alongside Story 7.5 (delete-my-data) which already needs reversibility considerations.
- **Type switch** (expense ↔ income ↔ transfer) inside edit sheet — current sheet keeps type fixed. User can delete + re-create if needed. Add toggle when transfer flow (Story 3.3) lands.
