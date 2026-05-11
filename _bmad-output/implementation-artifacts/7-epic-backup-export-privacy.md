# Epic 7: Data Backup, Export & Privacy — Stories 7.1 – 7.5

Status: 7.1 + 7.5 done. 7.2 / 7.3 / 7.4 deferred (Google Drive + Android scheduler need device).

## 7.1 CSV Export — done
- `CsvExporter` walks `transactions` joining wallets & categories. Outputs 9 columns: date_iso, type, amount_idr, wallet, counterpart_wallet, category, merchant, note, source.
- Uses `csv 8.0.0` top-level `csv.encode(rows)` API.
- `ExportScreen` (Settings → Data → Export CSV) writes the file to `getApplicationDocumentsDirectory()` named `vinely-export-<iso>.csv`, OR copies the CSV to clipboard. No share-plus dep added — Story 7.2 (Drive backup) is the share story.

## 7.5 Delete-my-data (UU PDP) — done
- `DataWiper.wipeAll()`:
  1. Truncate every Vinely table inside a Drift `batch`.
  2. Close DB + best-effort delete of `vinely.db` file in app docs.
  3. Remove every `vinely.*` shared_preferences key.
- Settings → Data → "Hapus semua data lokal" with strong AlertDialog ("Tidak bisa diundo. UU PDP compliance"). After wipe: invalidates `appDatabaseProvider` and `appLockStatusProvider` so the router re-evaluates (next launch lands on Welcome).

## 7.2 / 7.3 / 7.4 — deferred (Google Drive on-device dependencies)
- 7.2 Encrypted backup → Google Drive (manual): needs OAuth + `googleapis` Drive scope + AES-256-GCM seal of SQL dump. The encryption helper lives 1 method away: `vinely.db` file → `gzip` → `AES-256-GCM(key=PIN-derived)` → upload to App Folder.
- 7.3 Auto-backup scheduler: WorkManager periodic task. Schedule when user enables; cancel on disable.
- 7.4 Restore: download from Drive App Folder → decrypt with PIN → replace `vinely.db` → restart. Sketch:
  ```dart
  // Pseudocode:
  final bytes = await DriveClient.download(file.id);
  final dump = await CipherSeal.openWithPin(bytes, pin);
  await File(p.join(docs, 'vinely.db')).writeAsBytes(dump);
  WidgetsBinding.instance.scheduleFrame();
  ```

These three need a device-verification session (account auth flow + manifest perms + WorkManager native plumbing).
