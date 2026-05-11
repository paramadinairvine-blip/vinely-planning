# Story 2.2: Capture Confirm Sheet

Status: done (autonomous mode)

## Summary
Modal bottom sheet for reviewing/correcting parsed transaction before save. Fields: jumlah (editable), merchant/note, wallet dropdown (active wallets), tanggal (with date picker). Save inserts via TransactionRepository, success shows "Tersimpan." SnackBar; cancel preserves textbox draft.

## Completion Notes
- `CaptureConfirmSheet.show(context, parsed)` returns `bool?` — true on save, false on cancel.
- Uses `MediaQuery.viewInsets.bottom` so keyboard does not occlude content.
- Wallet dropdown uses `activeWalletsProvider` stream; if empty → red message + Simpan disabled. Practically Story 1.6 guarantees ≥1 wallet before user reaches home.
- Date picker `2020..now+1d` is acceptable for now; backfill story (Epic 6) reuses.

## Deferred
- Snackbar "Undo" action (5s) — current SnackBar is informational only. Implement when transaction list edit (Story 2.7) lands so undo flow shares code.
- Category picker — currently passed-through hint shown in textbox preview but not editable in sheet. Story 4.2 (custom category CRUD) wires the picker.
- Animation timing 300ms easeOut — Flutter Material defaults are sufficient; revisit if UX motion testing finds it sluggish.
