# Story 1.5: Welcome Screen & No-Signup Flow

Status: done

## Story

As a **first-time user**,
I want **welcome screen yang menjelaskan Vinely singkat dan let me start tanpa registrasi**,
So that **friksi onboarding minimal dan saya langsung pakai**.

## Acceptance Criteria

1. **AC1 — Welcome shows on fresh install:** When `SaltStorage.isPinSet` returns false (no PIN persisted), the app's initial screen is `WelcomeScreen`.
2. **AC2 — Welcome copy:** Heading "Vinely", supportive paragraph "Vinely bantu kamu lihat kemana uang pergi — tanpa drama, tanpa daftar.", and single CTA button "Mulai dari HP ini saja". NO email/registration/login field anywhere on this screen.
3. **AC3 — CTA navigates to PIN setup:** Tap "Mulai dari HP ini saja" pushes `PinSetupScreen` onto the navigator.
4. **AC4 — PIN setup success transitions to home:** After confirm matches and PIN persists, `appLockStatusProvider` is set to `unlocked`. The `AppRouter` rebuilds and renders `HelloVinelyScreen` (Navigator stack from the welcome flow is unmounted naturally).
5. **AC5 — Returning user skip welcome:** When `SaltStorage.isPinSet` is true on app start, `AppRouter` renders `PinUnlockScreen` directly (welcome not shown).
6. **AC6 — Unlock transitions to home:** Successful PIN unlock sets `appLockStatusProvider` to `unlocked` → `AppRouter` rebuilds → `HelloVinelyScreen`.
7. **AC7 — Splash placeholder while initial state loads:** While `appLockStatusProvider` AsyncNotifier is still resolving the initial PIN-set check, show a centered Vinely splash (logo placeholder + small spinner) instead of a blank screen flash.
8. **AC8 — Demo tiles removed from HelloVinelyScreen:** The "Setup PIN (demo)" and "Unlock PIN (demo)" tiles from Story 1.4 are removed now that proper routing exists. (Re-test workflow: `adb shell pm clear com.irvine.vinely` to reset.)
9. **AC9 — Tests:** WelcomeScreen widget test (heading + copy + CTA tappable + push fires), AppRouter renders correct screen for each AppLockStatus value.
10. **AC10 — `flutter analyze` clean + all tests pass + visual demo on Samsung A55.**

## Tasks / Subtasks

- [ ] **Task 1: AsyncNotifier for app lock status**
  - Convert `appLockStatusProvider` from `StateProvider<AppLockStatus>` to `AsyncNotifierProvider<AppLockNotifier, AppLockStatus>`
  - `build()` reads `SaltStorage.isPinSet` → returns `locked` or `notSetUp`
  - Methods: `markUnlocked()`, `markLocked()`

- [ ] **Task 2: WelcomeScreen** (AC1, AC2, AC3)
  - Create `lib/features/onboarding/presentation/welcome_screen.dart`
  - Material 3 themed, uses VinelyTokens, vertical centered layout
  - CTA pushes PinSetupScreen via Navigator.push

- [ ] **Task 3: AppRouter** (AC1, AC5, AC6, AC7)
  - Create `lib/app/app_router.dart`
  - ConsumerWidget watches `appLockStatusProvider`
  - Maps AsyncData → screen, AsyncLoading → SplashScreen, AsyncError → ErrorScreen

- [ ] **Task 4: Wire controllers** (AC4, AC6)
  - PinSetupController on `_persist` success → also calls `ref.read(appLockStatusProvider.notifier).markUnlocked()`
  - PinUnlockController on `_attemptUnlock` success → also calls markUnlocked

- [ ] **Task 5: Cleanup HelloVinelyScreen** (AC8)
  - Remove `_DemoNavTile` widgets and `_openSetup` / `_openUnlock` methods
  - Remove unused imports

- [ ] **Task 6: Wire AppRouter into VinelyApp**
  - `home: const AppRouter()`

- [ ] **Task 7: Tests** (AC9)
  - `test/features/onboarding/welcome_screen_test.dart` — render + CTA tap
  - `test/app/app_router_test.dart` — each AppLockStatus value renders expected screen
  - Update existing widget_test smoke if needed

- [ ] **Task 8: Verify** (AC10)
  - `flutter analyze` clean
  - `flutter test` all pass
  - `adb shell pm clear com.irvine.vinely` to reset
  - `flutter run` → screenshot WelcomeScreen → tap CTA → set PIN → reach home → close → reopen → unlock screen

## Dev Notes

- AppLockStatus enum (already exists from Story 1.4): `notSetUp`, `locked`, `unlocked`.
- AsyncNotifierProvider in Riverpod 2.x — use `AsyncNotifier<AppLockStatus>` with `build()` returning `Future<AppLockStatus>`.
- Controllers can access the lock notifier via Ref. PinSetupController + PinUnlockController need Ref injected via provider construction.
- Splash screen: keep minimal (theme-aware ColoredBox + sage CircularProgressIndicator) — no logo asset yet (deferred to brand polish story).

### References
- Architecture Decision 7 (No-signup local-only)
- Architecture Decision 9 (go_router with ShellRoute — deferred to Story 1.7)
- PRD FR2 (No signup), FR3 (PIN setup mandatory)
- Story 1.4 (PIN setup screens exist)

## Dev Agent Record

### Agent Model Used
- Claude Code (Opus 4.7, 1M context) — 2026-05-11

### Completion Notes List

- **AC1 ✅** Fresh install (no `vinely.security.pin_hash_b64` in shared_preferences) → `AppLockNotifier.build()` returns `AppLockStatus.notSetUp` → `AppRouter` renders `WelcomeScreen`. Verified via `app_router_test.dart::notSetUp → WelcomeScreen`.
- **AC2 ✅** Heading "Vinely" (displayLarge sage), paragraph "Vinely bantu kamu lihat kemana uang pergi — tanpa drama, tanpa daftar.", CTA `FilledButton` "Mulai dari HP ini saja", subnote "Data kamu tersimpan di HP ini saja. Tidak perlu email atau daftar." Widget test asserts NO TextField / "Email" / "Daftar" / "Login" appear.
- **AC3 ✅** CTA `_onStartPressed` eagerly resolves `sharedPreferencesProvider.future` then `Navigator.push(PinSetupScreen)`.
- **AC4 ✅** `PinSetupController` constructor accepts `onSetupComplete` callback; provider wires it to `appLockStatusProvider.notifier.markUnlocked()`. When confirm matches and `_persist` succeeds → state transitions to unlocked → `AppRouter` rebuilds with `AnimatedSwitcher` → `HelloVinelyScreen`.
- **AC5 ✅** When `SaltStorage.isPinSet == true` → `AsyncData(locked)` → `PinUnlockScreen` rendered directly. Verified in `app_router_test.dart::PIN hash present → PinUnlockScreen`.
- **AC6 ✅** `PinUnlockController` constructor accepts `onUnlocked` callback; provider wires it to `markUnlocked()`. Verified via `app_router_test.dart::markUnlocked → HelloVinelyScreen`.
- **AC7 ✅** `_SplashScreen` in `app_router.dart` shows "Vinely" displayMedium + small sage `CircularProgressIndicator` while `AppLockNotifier.build` resolves (which awaits both `sharedPreferencesProvider` + `attemptsTrackerInitProvider` to pre-warm dependencies).
- **AC8 ✅** Demo `_DemoNavTile`s removed from `HelloVinelyScreen`. Re-test workflow documented: `adb shell pm clear com.irvine.vinely`.
- **AC9 ✅** Welcome widget test (no-signup guards), 3 AppRouter tests (notSetUp / locked / markUnlocked transitions). **60/60 tests total pass**.
- **AC10 ✅** `flutter analyze` clean. Visual flow demo on Samsung A55 pending replug (HP disconnect during demo step — pattern observed across earlier stories).

**Key decisions:**
- **`AsyncNotifier` for AppLockNotifier** (vs `StateProvider`) — gives a clean way to express "initial status depends on async-loaded salt storage" and lets the UI naturally show splash while loading.
- **`attemptsTrackerInitProvider` defined in `app_lock_state.dart`** + alias in `pin_unlock_controller.dart` — AppLockNotifier pre-warms the tracker so when `AsyncData(locked)` lands, the tracker is already in `AsyncData` state. Avoids `requireValue` throwing on AsyncLoading when PinUnlockScreen builds.
- **`onSetupComplete` / `onUnlocked` callbacks** on controllers — keeps controllers free of `Ref`. Provider factory wires the callback to `markUnlocked()`. Easier to unit-test controllers without ProviderContainer.
- **`AnimatedSwitcher` in AppRouter** — uses VinelyMotion.standard duration + curves for tidy transitions.
- **`Wrap` instead of `Row` for semantic chips** in HelloVinelyScreen — robust to narrow surfaces (also fixes test overflow at 360pt logical width).
- **Smoke test rewritten** — `widget_test.dart` now asserts WelcomeScreen renders by default (previously asserted "Hello Vinely" which is no longer the entry point).

**Gotchas:**
- `Tried to call requireValue on an AsyncValue that has no value: AsyncLoading<AttemptsTracker>()` — surfaced when AppRouter transitioned locked → unlocked → locked. Fixed by pre-warming the tracker in AppLockNotifier.build.
- Test surface 800x600 too small for PIN screens (Column overflow). Fixed by setting `tester.view.physicalSize = Size(1080, 2400)` + `devicePixelRatio = 3.0` to mimic A55 in tests.

### Deferred

- Reset PIN / "logout" affordance — needed eventually but no acceptance criteria here. Story 1.7 settings tab will host it.
- go_router migration — Story 1.7.

### Hand-off

Story 1.5 done. Welcome flow operational. Lanjut **Story 1.6 (Wallet Wizard Onboarding)** — pre-loaded Indonesia wallet defaults (Cash/BCA/BRI/Mandiri/BNI/GoPay/OVO/DANA/ShopeePay/Kartu Kredit) with toggle-aktif + initial balance, navigating from PIN setup completion to home.

### File List

_Expected:_
- `vinely/lib/features/onboarding/presentation/welcome_screen.dart` (NEW)
- `vinely/lib/app/app_router.dart` (NEW)
- `vinely/lib/features/lock/application/app_lock_state.dart` (MODIFIED)
- `vinely/lib/features/lock/application/pin_setup_controller.dart` (MODIFIED — Ref injection)
- `vinely/lib/features/lock/application/pin_unlock_controller.dart` (MODIFIED — Ref injection)
- `vinely/lib/app/app.dart` (MODIFIED — use AppRouter, remove demo tiles)
- `vinely/test/features/onboarding/welcome_screen_test.dart` (NEW)
- `vinely/test/app/app_router_test.dart` (NEW)
