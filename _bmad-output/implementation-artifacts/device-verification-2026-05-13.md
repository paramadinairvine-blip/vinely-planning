# Device Verification — 2026-05-13

**Device:** Samsung Galaxy A55 (SM A556E), serial `RRCXA07L9VW`, Android 15 (API 35)
**Build:** vinely commit `7ab8548` (debug APK, `app-debug.apk` from `flutter build apk --debug`)
**Operator:** Irvine
**Method:** ADB-mediated (`adb install`, `dumpsys`, `screencap`, `logcat`, `reboot`)

## Verified ✅

### Permissions + Manifest
- `POST_NOTIFICATIONS`: `granted=true, flags=[USER_SET]` — runtime grant prompt fired on first launch and user accepted.
- `RECEIVE_BOOT_COMPLETED`: granted at install (install permission, no prompt needed).
- `SCHEDULE_EXACT_ALARM` and `USE_EXACT_ALARM` are **absent** from the declared permissions — confirms the cleanup in commit `7ab8548` (we use `inexactAllowWhileIdle` mode and don't need exact-alarm grants).

### Cold-start alarm registration
- After install + first launch:
  - Daily: `Alarm{...} origWhen=2026-05-13 20:00:00.000` (default `dailyTime = 20:00`).
  - Weekly: `Alarm{...} origWhen=2026-05-16 10:00:00.000` (next Saturday 10:00 — `computeNextWeekly` correct from a Wednesday).
- Receiver target: `com.dexterous.flutterlocalnotifications.ScheduledNotificationReceiver` (matches the manifest entry from `7ab8548`).
- Mode: `flags=0x20` (AllowWhileIdle), `window=+1h0m0s0ms` — matches `AndroidScheduleMode.inexactAllowWhileIdle`.

### Settings toggle → live re-apply
- User changed daily time from `20:00` to `14:11` via Settings → Notifikasi → Jam pengingat.
- `dumpsys alarm` then showed:
  - **Old alarms cancelled**: snapshot records `Reason=alarm_cancelled` for both prior PendingIntents at 14:10:13.
  - **New daily alarm**: `origWhen=2026-05-13 14:11:00.000` registered.
  - **Weekly alarm preserved**: still pointing at Sat 10:00.
- This confirms `NotificationSettingsScreen._reapply()` correctly triggers `NotificationScheduler.apply()` → cancel + reschedule on every toggle.

### Daily reminder actually fires
- At ~14:11, the system fired the alarm. Logcat shows:
  - `StatusBarNotification(pkg=com.irvine.vinely user=UserHandle{0} id=1001 tag=null ... Notification(channel=vinely_daily ...))`
  - `id=1001` matches `kDailyReminderId` const.
  - `channel=vinely_daily` matches the `_dailyChannelId` const.
- User tapped the notification → `SELECT_NOTIFICATION` intent fired, `am start` brought MainActivity to front. Tap behavior works.

### BOOT_COMPLETED reschedule (critical, retro action #1)
- `adb reboot` issued at ~14:18.
- Pre-unlock: `dumpsys alarm` returned **no Vinely alarms** — expected because shared_preferences uses credential-encrypted storage which is locked until first unlock post-boot.
- After user unlocked: re-registration timestamps `14:19:01.957` (weekly) and `14:19:02.021` (daily) appeared. App was **never launched** between boot and this check — the reschedule came purely from `com.dexterous.flutterlocalnotifications.ScheduledNotificationBootReceiver`.
- Daily alarm now at `2026-05-14 14:11:00.000` — `matchDateTimeComponents.time` correctly rolled today→tomorrow because today's 14:11 had passed.
- Weekly alarm at `2026-05-16 10:00:00.000` preserved.

### App rendering (smoke)
- Settings screen: all categories visible (Daftar wallet, Transfer antar wallet, Kantong, Kategori, Tag, Ubah PIN, Pakai sidik jari, Reset PIN & hapus data lokal, Pengaturan notifikasi, Export CSV, Hapus semua data lokal, Vinely v0.1.0).
- Home screen (empty state): "Hello Vinely / Catat keuangan, tanpa drama." header + `_EmptyWalletsCallout` ("Belum ada wallet" + "Tambah wallet pertama" CTA). Bottom nav 3-tab (Home / Laporan / Settings).
- Dark theme + sage-green accent rendering correctly.
- Logcat clean: no exceptions, no Flutter errors, no native crashes for `com.irvine.vinely`.

## Deferred to next session ⏸️

- **WalletStackCard live balance** — device has no wallets (empty state shown). Verification requires walking the wallet wizard, creating 2-3 wallets with initial balances, then optionally transactions. Skipped because empty-state already renders correctly and `wallet_balance_test.dart` covers the balance computation logic.
- **Backfill banner** — requires creating wallets + leaving 3+ day gaps. Same blocker.
- **WalletStackCard live balance refresh after transfer** — requires data setup. Defer.
- **Pin unlock flow on fresh install** — current device has `Pakai sidik jari` enabled and was already unlocked, so we didn't see PIN entry. Worth verifying on a clean install.
- **OCR receipt photo** — Story 2.3/2.4 are still marked deferred in sprint-status. Out of scope this session.

## Issues found 🐞

**None.** Everything tested behaved as designed. The cleanups from code review commit `7ab8548` (drop unused exact-alarm permissions, add POST_NOTIFICATIONS runtime request, fix double-apply on rebuild, error handler on apply) are reflected on the device.

## Retro action items — status update

| Retro item (from `epic-8-retro-2026-05-13.md`) | Status |
|---|---|
| #1 Device verification on Samsung A55 — notifications fire | ✅ DONE |
| #1 Device verification — Doze / battery optimization | ⏸️ partial — alarms registered with `idle-options` allowlist; full Doze behavior across hours not exercised |
| #1 Device verification — BOOT_COMPLETED reschedule | ✅ DONE |
| #1 Device verification — POST_NOTIFICATIONS runtime grant UX | ✅ DONE |
| #1 Device verification — SQLCipher smoke | ⏸️ skipped — no data on device |
| #1 Device verification — WalletStackCard live balance refresh | ⏸️ deferred |
| #1 Device verification — Backfill banner appears for gaps | ⏸️ deferred |

## Conclusion

Notification subsystem (Epic 8) is **functionally verified on real device**. This was the primary MVP risk identified in the retrospective. The remaining device checks (wallet UI render with data, SQLCipher smoke) are lower-priority because the underlying logic is already unit-tested; they can be done in any future session where the device has real user data.

**Recommended next move:** publish the verification result, then either (a) walk through wallet setup if you want full UI coverage on device, or (b) pivot to Phase 2 story breakdown via `/bmad-create-epics-and-stories`.
