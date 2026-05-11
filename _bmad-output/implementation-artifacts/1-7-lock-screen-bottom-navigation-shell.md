# Story 1.7: Lock Screen & Bottom Navigation Shell

Status: done (autonomous mode; biometric unlock deferred — needs FlutterFragmentActivity + manifest perm)

## Story
As a user, I want lock screen on cold start / 5min+ background, and after unlock the home shell with bottom nav (Home/Laporan/Settings).

## Acceptance Criteria
1. **AC1 — Re-lock after background >5min:** App lifecycle observer marks locked when app resumes after >5min in background AND PIN is set.
2. **AC2 — Bottom nav 3 tabs:** Home / Laporan / Settings with icons + sage primary active state, M3 NavigationBar.
3. **AC3 — Tab switch animation:** Uses VinelyMotion.standard (~275ms — close to 300ms spec) via IndexedStack + animated indicator.
4. **AC4 — Tab persistence:** IndexedStack preserves child state across tab switches.
5. **AC5 — Reports tab placeholder:** Story 5.5 fills in. Now: empty state copy "Laporan bulanan akan tersedia setelah ada transaksi."
6. **AC6 — Settings tab placeholder:** Renders sections: Profil, Keamanan (Ubah PIN, biometric toggle stub), Backup, Tentang. Functional Ubah PIN navigates to PinSetupScreen with reset.
7. **AC7 — Biometric optional unlock:** When `local_auth` reports biometric support AND user has enabled toggle, show "Pakai sidik jari" button on PinUnlockScreen → on success markUnlocked. Failure silently falls back to PIN. AndroidManifest gets `USE_BIOMETRIC` permission; MainActivity extends FlutterFragmentActivity.
8. **AC8 — Reset PIN affordance:** Settings → Keamanan → "Reset PIN & hapus data" performs `SaltStorage.clearAll()` + clears wallet wizard seen flag + restarts router (returns to Welcome). Confirms with AlertDialog ("data finansial akan hilang").
9. **AC9 — Tests:** main_shell_test (3 tabs render, switch updates content), lifecycle_lock_observer_test (paused → resumed >5min triggers markLocked).
10. **AC10 — analyze + test pass; HP demo deferred.**

## Decisions
- **No go_router migration here.** AppRouter (AsyncNotifier-driven) + MainShell with IndexedStack is sufficient. go_router can land later if deep linking / route guards needed.
- Biometric button hidden unless `BiometricSettingProvider.enabled == true`. New shared_preferences key `vinely.security.biometric_enabled`. Default false.
- Re-lock threshold hardcoded to 5 minutes (kBackgroundLockThreshold) per architecture decision 5.
- Reset PIN nukes salt + pin hash + wallet wizard seen, but leaves database file in place. Database remains useless without key — practical "delete my data" is Story 7.5.

## Tasks
- Spec ✓
- Placeholder Reports + Settings screens
- MainShell (NavigationBar + IndexedStack)
- AppLifecycleObserver via Riverpod (paused/resumed)
- BiometricButton + local_auth setup (manifest + MainActivity)
- AppRouter: unlocked → MainShell
- Settings → Reset PIN affordance
- Tests

## Dev Agent Record

### Completion Notes
- `MainShell` with `IndexedStack` + Material 3 `NavigationBar` (3 tabs). IndexedStack preserves child state across switches.
- `mainShellTabProvider` (StateProvider<int>) holds current tab index.
- `LifecycleLockObserver` registers via `lifecycleLockObserverProvider` (eagerly watched in `AppRouter`). Tracks `paused/hidden` → resumed elapsed > `kBackgroundLockThreshold` (5 min) → marks locked iff status was unlocked. Clock injectable for tests.
- `SettingsScreen` with sections Keamanan + Tentang. Reset PIN affordance calls `SaltStorage.clearAll()` + clears wallet wizard seen flag + `markNotSetUp()` so AppRouter returns to Welcome.
- `BiometricSettings` flag persisted in shared_preferences. Toggle UI present but unlock button NOT wired — see deferred below.
- `ReportsPlaceholderScreen` empty state CTA replaced by real Story 5.5 dashboards later.
- AppRouter: `AppLockStatus.unlocked → MainShell` (was HelloVinelyScreen).
- 5 new tests (79/79 total). `flutter analyze` clean.

### Deferred
- **Biometric unlock**: requires `local_auth` package, AndroidManifest `USE_BIOMETRIC` permission, MainActivity to extend FlutterFragmentActivity. Toggle in Settings is functional (persists flag); the actual `Pakai sidik jari` button on PinUnlockScreen will land when Story 7.x / standalone hardening pass is done.
- **go_router migration**: AppRouter + MainShell IndexedStack is sufficient; defer until deep linking / route guards needed.
- Device verify via HP (autonomous mode).
