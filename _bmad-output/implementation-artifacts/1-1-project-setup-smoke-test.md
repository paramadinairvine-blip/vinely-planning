# Story 1.1: Project Setup & Smoke Test

Status: in-progress

<!-- Foundation story untuk Vinely. Semua story berikutnya build di atasnya. -->

## Story

As a **solo developer (Irvine)**,
I want **Flutter project ter-initialize dengan curated dependencies dan smoke test 'Hello Vinely' running**,
so that **fondasi teknis siap dipakai semua sprint berikutnya tanpa rework**.

## Acceptance Criteria

1. **AC1 — Project bootstrap successful:** `flutter create vinely --org com.irvine --platforms android --description "Vinely - personal finance tracker"` menghasilkan project di folder `vinely/` tanpa error
2. **AC2 — Dependencies resolved:** `flutter pub get` resolve semua 14 curated dependencies (Architecture Step 3) tanpa version conflict
3. **AC3 — Code generation works:** `dart run build_runner build --delete-conflicting-outputs` sukses tanpa error
4. **AC4 — App runs di emulator:** `flutter run` di Android emulator (API 24+) menampilkan splash + screen "Hello Vinely" dengan Material 3 default
5. **AC5 — App runs di device fisik:** Sama seperti AC4 tapi di Android device fisik (Irvine's daily driver)
6. **AC6 — No runtime errors:** Console output saat `flutter run` clean — no warning/error/exception
7. **AC7 — Smoke test passes:** `flutter test` pass dengan minimal 1 test (default counter test boleh, atau custom hello-vinely test)
8. **AC8 — Lint clean:** `flutter analyze` returns no warnings, no errors
9. **AC9 — Repository initialized:** Git repo di-initialize dengan `.gitignore` proper (Flutter standard) dan first commit "chore: initial project setup"
10. **AC10 — README minimal exists:** `README.md` di root dengan setup instructions (≤30 menit per NFR-MAI-1)

## Tasks / Subtasks

- [ ] **Task 1: Bootstrap Flutter project** (AC: 1)
  - [ ] Run `flutter create vinely --org com.irvine --platforms android --description "Vinely - personal finance tracker"` di parent directory project
  - [ ] Verify struktur folder default Flutter (lib/, android/, test/, pubspec.yaml)
  - [ ] Verify Android build.gradle target API 24+ (Android 7.0)
  - [ ] Hapus default boilerplate yang tidak relevan (counter app)

- [ ] **Task 2: Add curated dependencies** (AC: 2)
  - [ ] Add state management: `flutter_riverpod`, `riverpod_annotation`, `--dev riverpod_generator riverpod_lint custom_lint`
  - [ ] Add routing: `go_router`
  - [ ] Add database: `drift`, `sqlite3_flutter_libs`, `sqlcipher_flutter_libs`, `path_provider`, `path`, `--dev drift_dev build_runner`
  - [ ] Add OCR & camera: `google_mlkit_text_recognition`, `image_picker`, `camera`
  - [ ] Add UI utilities: `google_fonts`, `flutter_animate`
  - [ ] Add system integration: `permission_handler`, `local_auth`, `flutter_local_notifications`
  - [ ] Add data utilities: `intl`, `csv`, `archive`
  - [ ] Add dev tooling: `--dev flutter_lints`, `--dev mockito`
  - [ ] Run `flutter pub get` dan verify no conflict
  - [ ] Verify `pubspec.lock` tergenerate dan commit-able

- [ ] **Task 3: Configure code generation** (AC: 3)
  - [ ] Setup `build_runner.yaml` di root (kalau perlu untuk fine-tuning)
  - [ ] Run `dart run build_runner build --delete-conflicting-outputs`
  - [ ] Verify tidak ada error generation (saat ini belum ada `@riverpod` atau Drift schema, jadi minimal output)

- [ ] **Task 4: Setup folder structure** (AC: 4-5)
  - [ ] Create folder structure per Architecture Step 6:
    - `lib/app/` (root MaterialApp, routing, theme placeholders)
    - `lib/features/` (placeholder for feature folders)
    - `lib/shared/` (placeholder)
    - `lib/data/` (placeholder)
    - `lib/core/` (placeholder for pure Dart utilities)
    - `lib/platform/` (placeholder for Android-specific)
  - [ ] Add barrel file `lib/app/app.dart` dengan minimal `MaterialApp` ("Hello Vinely")
  - [ ] Update `lib/main.dart` untuk import `app.dart` dan run `runApp(const VinelyApp())`

- [ ] **Task 5: Configure Material 3 default** (AC: 4-5)
  - [ ] `MaterialApp` dengan `theme: ThemeData(useMaterial3: true, colorSchemeSeed: Colors.green)` (placeholder hijau, full theme di Story 1.2)
  - [ ] `home: const HelloVinelyScreen()` dengan widget sederhana berisi "Hello Vinely" centered
  - [ ] Verify ProviderScope wrapper untuk Riverpod

- [ ] **Task 6: Verify run di emulator + device** (AC: 4-5)
  - [ ] `flutter run` di Android emulator (Pixel 6 API 33+)
  - [ ] Verify app start tanpa crash, "Hello Vinely" tampil
  - [ ] Connect Android device fisik via USB
  - [ ] `flutter run` di device fisik
  - [ ] Verify app start tanpa crash di device fisik

- [ ] **Task 7: Console & lint validation** (AC: 6, 8)
  - [ ] Monitor console output saat `flutter run` — must be clean
  - [ ] Run `flutter analyze` — fix any warnings sampai zero
  - [ ] Setup `analysis_options.yaml` dengan flutter_lints enable

- [ ] **Task 8: Smoke test** (AC: 7)
  - [ ] Modify default `test/widget_test.dart` jadi smoke test untuk Vinely
  - [ ] Test: pumpWidget VinelyApp, verify "Hello Vinely" text exists
  - [ ] Run `flutter test` — verify pass

- [ ] **Task 9: Git initialization** (AC: 9)
  - [ ] `git init` di folder vinely/
  - [ ] Verify `.gitignore` berisi: `build/`, `.dart_tool/`, `*.lock` (kecuali pubspec.lock yang harus committed), `.flutter-plugins`, dll. (Flutter standard)
  - [ ] First commit: `git add . && git commit -m "chore: initial project setup"`
  - [ ] Optional: setup remote ke GitHub kalau Irvine punya repo target

- [ ] **Task 10: README minimal** (AC: 10)
  - [ ] Create `README.md` di root dengan sections:
    - Project Title: Vinely
    - Description (1 paragraf dari product brief)
    - Prerequisites (Flutter SDK, Android SDK, JDK)
    - Setup steps (target ≤30 menit per NFR-MAI-1)
    - Run instructions (`flutter run`)
    - Test instructions (`flutter test`)
    - Build instructions (`flutter build apk --release`)
  - [ ] Verify setup steps reproducible by following README from clean machine

## Dev Notes

### Architecture Compliance

Story ini implement **AR-STARTER-1** (Architecture Decision 3 — custom hand-roll dari `flutter create`, BUKAN very_good_cli atau Mason brick).

**Rationale dari Architecture:**
- Tech stack Vinely (Riverpod + Drift + ML Kit) tidak fit dengan starter mainstream (mostly Bloc-based)
- Solo dev value: paham setiap baris code, mudah debug
- Sesuai philosophy minimal-dependency (NFR-MAI-5)
- Setup awal "extra effort" terbayar dengan transparansi codebase

### Tech Stack & Versions

**Versi exact akan diverifikasi via pub.dev saat sprint mulai.** Jangan pin version di story ini — biarkan `flutter pub upgrade` resolve compatible versions. Update dependencies bila ada major upgrade.

### Folder Structure Reference

Sesuai Architecture Step 6 — feature-first vertical slices:

```
lib/
├── main.dart                # Entry point
├── app/                     # Root app, routing, theme (this story sets up scaffold)
│   ├── app.dart            # VinelyApp MaterialApp (this story creates)
│   ├── router.dart         # placeholder (Story 1.7 implements)
│   └── theme/              # placeholder (Story 1.2 implements)
├── features/                # placeholder (vertical slices ditambah per epic)
├── shared/                  # placeholder
├── data/                    # placeholder
├── core/                    # placeholder (pure Dart, no Flutter imports)
└── platform/                # placeholder (Android-specific wrappers)
```

**Folder rule yang harus dijaga:**
- `lib/core/` MUST have zero Flutter dependencies (pure Dart untuk testability)
- `lib/features/<name>/` is encapsulated (no cross-feature internal access)
- `lib/shared/` hanya untuk yang dipakai ≥2 features

### Curated Package Justification

Tiap package punya alasan eksplisit (NFR-MAI-5):

| Package | Justification |
|---------|---------------|
| `flutter_riverpod` + generator | Explicit, testable, scaling-friendly untuk solo dev (Architecture Decision 8) |
| `go_router` | Type-safe routing dengan ShellRoute support (Architecture Decision 9) |
| `drift` + `sqlcipher_flutter_libs` | Encrypted SQLite type-safe (Architecture Decisions 1, 6) |
| `google_mlkit_text_recognition` | On-device OCR free Android-supported (NFR-PER-10) |
| `image_picker` + `camera` | Standard Flutter packages untuk foto struk |
| `google_fonts` | Plus Jakarta Sans dynamic load (UX Step 8) |
| `flutter_animate` | Composable animations untuk reflection card P2 |
| `permission_handler` | Just-in-time permission flow |
| `local_auth` | Biometric/PIN (FR3) |
| `flutter_local_notifications` | Local-only notif, no FCM dependency MVP |
| `intl` | Indonesia locale & date format |
| `csv` | FR38 export |
| `archive` | Encrypted backup compression |
| `mockito` (dev) | Testing infrastructure |

**Total: 14 packages.** No analytics/ads SDKs di MVP. Crash reporting (Sentry) opsional, dievaluasi sebelum first release.

### Smoke Test Pattern

Minimal smoke test di `test/widget_test.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:vinely/main.dart';

void main() {
  testWidgets('Hello Vinely renders', (WidgetTester tester) async {
    await tester.pumpWidget(const ProviderScope(child: VinelyApp()));
    expect(find.text('Hello Vinely'), findsOneWidget);
  });
}
```

### Project Context Reference

File `_bmad-output/project-context.md` punya AI rules yang berlaku saat coding. Highlight relevan untuk story ini:

- **NEVER** pakai `print()` atau `debugPrint()` — pakai `Logger` wrapper (akan dibuat di Story 1.2 atau 1.3)
- **ALWAYS** ikuti naming: `snake_case` untuk DB, `camelCase` untuk Dart, `_prefix` untuk private
- **ALWAYS** pakai `Theme.of(context)` untuk warna/spacing — JANGAN hardcode
- **No-signup, local-first** philosophy — tidak ada signup flow di app

### Testing Standards

Dari Architecture Decision 14 + NFR-MAI-2:
- Smoke test wajib pass sebelum commit
- Coverage target ≥70% untuk parser/kategorisasi/budget (akan terbangun di story-story berikutnya)
- Test mirror lib/ structure (`test/widget_test.dart`, `test/<feature>/`, dll.)
- Use ProviderContainer untuk Riverpod tests
- In-memory database untuk Drift tests (Story 1.3)

### Critical: Dependencies yang BELUM ditambah di story ini

- Encryption-related setup (SQLCipher key derivation) — **Story 1.3**
- Theme tokens detail (sage/terracotta palette) — **Story 1.2**
- Routing config (go_router setup dengan ShellRoute) — **Story 1.7**
- Lock screen logic — **Story 1.4 + 1.7**

Story 1.1 hanya **bootstrap & smoke test**. Jangan over-engineer di story ini — itu untuk story berikutnya.

### Project Structure Notes

**Alignment with unified project structure:**
- ✅ Folder structure sesuai Architecture Step 6
- ✅ Package list sesuai Architecture Decision 3 (14 packages)
- ✅ Min Android API 24 sesuai NFR-COM-1
- ✅ Material 3 enabled (`useMaterial3: true`)

**No conflicts detected.**

### References

- [PRD - Functional Requirements](../planning-artifacts/prd.md#functional-requirements) — FR1-5 onboarding cluster
- [Architecture - Starter Template](../planning-artifacts/architecture.md#starter-template-evaluation) — Decision 3
- [Architecture - Folder Structure](../planning-artifacts/architecture.md#project-structure-boundaries) — Step 6 complete tree
- [Architecture - Curated Dependencies](../planning-artifacts/architecture.md#curated-package-list) — 14-package justification
- [UX Spec - Visual Foundation](../planning-artifacts/ux-design-specification.md#visual-design-foundation) — placeholder; theme detail di Story 1.2
- [Project Context - Tech Stack](../project-context.md#technology-stack) — full stack reference
- [Epics - Story 1.1](../planning-artifacts/epics.md#story-11-project-setup-smoke-test) — original AC source

### Definition of Done (Solo Dev Adapted)

Sebelum marking story ini "done":
- [ ] Semua 10 ACs verified
- [ ] `flutter analyze` clean
- [ ] `flutter test` pass
- [ ] Manual smoke test di emulator + device fisik
- [ ] Git first commit dengan message convention
- [ ] README setup instructions reproducible
- [ ] Update `sprint-status.yaml`: `1-1-project-setup-smoke-test: done`, `epic-1: in-progress`

## Dev Agent Record

### Agent Model Used

_To be filled by dev agent saat eksekusi (e.g., Claude Sonnet 4.6, Cursor Composer, dll.)_

### Debug Log References

_To be filled saat ada notable debug events_

### Completion Notes List

_To be filled saat eksekusi — dokumentasi keputusan, gotchas, learning_

### File List

_To be filled — list semua file yang created/modified saat implement story ini. Expected:_

- `vinely/pubspec.yaml` (NEW)
- `vinely/pubspec.lock` (NEW, generated)
- `vinely/lib/main.dart` (NEW)
- `vinely/lib/app/app.dart` (NEW)
- `vinely/lib/app/router.dart` (NEW, placeholder)
- `vinely/lib/app/theme/` (NEW, empty placeholder folders)
- `vinely/lib/features/` (NEW, empty placeholder folder)
- `vinely/lib/shared/` (NEW, empty placeholder folder)
- `vinely/lib/data/` (NEW, empty placeholder folder)
- `vinely/lib/core/` (NEW, empty placeholder folder)
- `vinely/lib/platform/` (NEW, empty placeholder folder)
- `vinely/test/widget_test.dart` (MODIFIED dari default)
- `vinely/analysis_options.yaml` (NEW or MODIFIED)
- `vinely/build_runner.yaml` (NEW, optional)
- `vinely/.gitignore` (NEW, Flutter standard)
- `vinely/README.md` (NEW)
- `vinely/android/app/build.gradle` (MODIFIED — set min API 24)
- `vinely/android/app/src/main/AndroidManifest.xml` (MODIFIED — set app name "Vinely")
