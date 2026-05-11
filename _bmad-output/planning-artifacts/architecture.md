---
stepsCompleted: ['step-01-init', 'step-02-context', 'step-03-starter', 'step-04-decisions', 'step-05-patterns', 'step-06-structure', 'step-07-validation', 'step-08-complete']
workflowComplete: true
lastStep: 8
status: 'complete'
completedAt: '2026-05-10'
inputDocuments:
  - _bmad-output/planning-artifacts/prd.md
  - _bmad-output/planning-artifacts/ux-design-specification.md
  - _bmad-output/planning-artifacts/product-brief.md
  - _bmad-output/brainstorming/brainstorming-session-2026-05-10-1104.md
workflowType: 'architecture'
project_name: 'Vinely'
user_name: 'Irvine'
date: '2026-05-10'
---

# Architecture Decision Document — Vinely

**Project codename:** Money_Manager
**App name:** Vinely
**Author:** Irvine
**Date:** 2026-05-10
**Type:** Personal-first project (Android-only MVP, Flutter recommended)

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

#### Functional Requirements (Architectural View)

**Capability cluster MVP (35 FRs):**

| Cluster | FRs | Architectural Implications |
|---------|-----|----------------------------|
| **Onboarding** | FR1-5 | No-signup → no auth layer di MVP; wallet wizard → seed data dengan default Indonesia |
| **Transaction Capture** | FR6-13 | Multi-modal pipeline (text NL parser + image OCR + lump-sum); confirm-before-save pattern; suggestion engine berdasarkan history |
| **Wallet Management** | FR17-20 | Multi-wallet abstraction; transfer-vs-expense distinction (anti double-counting); credit card sebagai liability dengan limit |
| **Categorization** | FR22-25 | Categories sebagai aggregate (default + custom); tags lintas-kategori; per-wallet default category |
| **Dashboard** | FR26-30 | Aggregation real-time (net worth, monthly total, top categories, balance forecast); drill-down navigation |
| **Reporting** | FR32-34 | Period-based aggregation (bulanan default); compare-to-previous; filter & drill-down |
| **Data Management** | FR37-40, FR42 | Encrypted local storage (mandatory); CSV export; user-controlled backup; delete-my-data; no third-party data leakage |
| **Notifications** | FR43-44, FR46-47 | Local notification scheduler; quiet hours; granular per-type toggle |

**Phase 2 cluster (12 FRs):**
- Voice input (FR14)
- Notification Listener Android (FR15) → background service architecture
- SMS reader (FR16) → broadcast receiver architecture
- Duplicate detection (FR21) → matching algorithm by wallet + amount + time window
- Forecast (FR31), AI insights (FR35), Goal tracker (FR36) → analytical layer
- Cloud sync (FR41) → repository abstraction wajib + conflict resolution
- Budget alert (FR45) → threshold monitoring layer

**Phase 3 cluster (3 FRs):**
- Sharing & multi-user (FR48-50) → backend dengan auth, real-time sync, role-based access

#### Non-Functional Requirements (Architecturally Critical)

**Performance (driving low-latency layer choices):**
- Cold start <2s → minimal initialization, lazy load
- Capture <5s text / <10s OCR → on-device OCR (no network), parser optimized
- Dashboard <1s untuk 1000+ transaksi → indexed queries, prepared aggregates
- Local DB query <100ms → SQLite indexes pada (date, wallet_id, category_id)

**Security & Privacy (driving data layer):**
- AES-256 encrypted at-rest → SQLCipher atau equivalent
- TLS 1.3 untuk Phase 2 sync → certificate pinning
- No PII analytics → custom event abstraction yang scrub data
- Permission just-in-time → permission manager dengan rationale flow

**Reliability (driving data integrity):**
- Crash-free ≥99% → Sentry/native crash reporting (PII-scrubbed)
- No data loss → write-through pattern, journaled writes
- Recovery from corruption → auto-restore dari backup terakhir
- Phase 2 sync conflict → last-write-wins dengan logical timestamp

**Scalability (driving data design):**
- 10K+ transaksi tanpa degradation → indexes, query optimization, paging
- Phase 3 5+ concurrent users di shared wallet → operational transformation atau CRDT
- Backend cost ≤Rp 5K/user/bulan saat 100 sharers → stateless backend, horizontal scaling

**Maintainability (driving code organization):**
- Solo dev setup ≤30 menit → README + clear dependency list
- Test coverage ≥70% (capture parser, kategorisasi, budget) → testable architecture (DI, pure functions)
- ADR untuk decisions → docs/adr/ folder
- Dependency minimal → curated package list

**Accessibility (driving UI architecture):**
- WCAG 2.1 AA → semantic widgets wajib
- TalkBack screen reader → semantic labels per interactive
- Font scale 200% support → no hardcoded sizes
- Color blindness aware → multi-modal signaling (icon + color + sign)

#### UX Architectural Implications

Dari UX spec:
- **5 Signature components** custom-built atas Material primitives
- **22 Material components** dipakai dengan custom theming
- **Bottom navigation 3 tabs** + persistent FAB
- **Bottom sheet preferred** untuk modal context (state management for sheets)
- **Animasi 250-400ms** dengan reduced-motion fallback
- **Light/Dark mode** dari MVP (theme switching infrastructure)
- **Material You dynamic color** Phase 2 (palette generator from wallpaper)

### Scale & Complexity

**MVP scale assessment: MEDIUM-LOW**
- Essentially CRUD app dengan smart input parsing dan local DB
- No backend di MVP → mengurangi complexity besar
- Single platform (Android) → no platform abstraction needed
- Solo user (Irvine) → no multi-tenancy concerns

**Phase 2 scale: MEDIUM**
- + Cloud sync → repository pattern critical
- + Notification listener → background service lifecycle
- + AI insights → analytical query layer
- + Web companion → adapt UI untuk larger viewport

**Phase 3 scale: MEDIUM-HIGH**
- + Multi-user sharing → backend auth + real-time
- + Joint wallets → conflict resolution + permission model
- + Investment tracking → external data sources

**Primary technical domain:** Mobile-first personal finance Android (Flutter)

**Estimated architectural components (MVP):** 12-15
- Capture (NL parser, OCR pipeline, confirm flow)
- Wallet management
- Transaction repository
- Category & tag management
- Aggregation engine (dashboard, laporan)
- Local storage layer (encrypted SQLite)
- Backup service (Google Drive)
- Notification service
- Theme & A11y infrastructure
- Navigation
- State management (Riverpod)
- Settings & preferences
- Crash reporting
- Test infrastructure

### Technical Constraints & Dependencies

**Hard constraints:**
- **Platform:** Android API 24+ only (MVP & Phase 2)
- **Solo developer effort budget:** target 8-12 minggu part-time MVP
- **Operational cost MVP:** <Rp 100K/bulan (drives "no backend" decision)
- **Privacy-first:** local-first MVP, opt-in cloud Phase 2
- **No banking integration:** no Open Banking standard di Indonesia (MVP scope)

**Soft constraints (rekomendasi PRD/UX):**
- Tech stack default: Flutter + Drift (SQLite+SQLCipher) + Google ML Kit
- State management: Riverpod (atau alternatif yang explicit & testable)
- Maintenance philosophy: minimal dependencies, well-documented decisions

**External dependencies (potential):**
- Google ML Kit (on-device OCR) — free, primary
- Google Drive API (backup, opt-in) — user-controlled
- Sentry (crash reporting, PII-scrubbed) — opsional
- Phase 2: Supabase / Firebase / custom (cloud sync) — TBD

### Cross-Cutting Concerns

Identifikasi concerns yang **menyentuh banyak komponen** dan harus dirancang dari awal:

1. **Encryption Layer** — Touches: storage, backup, sync (P2). Decision: encrypt at-rest by default; key management via Android Keystore.

2. **Local-First Repository Pattern** — Touches: every data access. Decision: abstraksi repository sehingga Phase 2 sync bisa di-plug tanpa rewrite.

3. **Smart Parsing Pipeline** — Touches: capture, OCR, suggestion engine, auto-categorization (P2). Decision: parser sebagai service layer terpisah, testable, replaceable.

4. **Multi-Wallet Abstraction** — Touches: transactions, transfers, balance, dashboard, reporting. Decision: Wallet sebagai aggregate root; transfer sebagai dual-entry transaction (anti double-counting).

5. **Aggregation Engine** — Touches: dashboard, reporting, insights (P2). Decision: pre-computed aggregates dengan invalidation, atau real-time queries dengan indexes (TBD di Step 4).

6. **Privacy-by-Design** — Touches: analytics, crash reporting, third-party SDKs. Decision: PII-scrubbing layer wajib; SDK whitelist; per-feature consent.

7. **Theming & A11y** — Touches: every UI surface. Decision: theme tokens via Theme.of(context) saja; semantic widgets wajib; reduced-motion respected.

8. **Permission Management** — Touches: camera (OCR), notification listener (P2), SMS reader (P2). Decision: just-in-time permission flow dengan rationale; graceful degradation.

9. **Background Tasks (Phase 2)** — Touches: notification listener, SMS reader, sync, backup. Decision: WorkManager untuk Android (opsional) atau service-based (untuk listener).

10. **Error Handling Strategy** — Touches: every operation. Decision: Result<T, Error> pattern atau exception-based (TBD); user-facing errors via SnackBar dengan tone supportive.

### Architectural Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| **Sync (P2) introduces conflicts** | Repository abstraction sejak MVP supaya plug-in mudah |
| **OCR akurasi rendah untuk struk Indonesia** | On-device ML Kit primary, Cloud Vision fallback opt-in |
| **Encrypted SQLite slow untuk 10K+ rows** | Index pada (date, wallet_id, category_id); query benchmark di sprint 1 |
| **Solo dev burnout dari over-engineering** | Architecture sederhana, MVP-focused; defer Phase 2+ patterns |
| **Tech stack lock-in (Flutter learning curve)** | Prototype 1 fitur (capture flow) di awal sebelum commit penuh |
| **Maintenance debt dari banyak dependency** | Curated package list dengan justifikasi tertulis (NFR-MAI-5) |
| **Migration database saat schema berubah** | Drift migrations dari awal; jangan skip migration writing |

## Starter Template Evaluation

### Primary Technology Domain

Mobile App — Flutter Android (single platform MVP, dengan tech default Flutter + Drift + Google ML Kit + Riverpod sesuai rekomendasi PRD/UX).

### Starter Options Considered

| Starter | Pros | Cons | Verdict |
|---------|------|------|---------|
| **`flutter create` (vanilla)** | Zero opinion, fast setup | Harus setup manual semua | Acceptable, baseline |
| **Very Good CLI** | Production-ready scaffolding | Pakai Bloc (clash dengan Riverpod prefer); bloat | Skip |
| **Mason Bricks** | Composable, regen | Quality bervariasi; setup awal kompleks | Future option, bukan MVP |
| **Custom Hand-Roll dari vanilla** | Full control, Riverpod-friendly, minimal bloat | Manual setup folder & testing | **Selected** |

### Selected Starter: Custom Hand-Roll dari `flutter create`

**Rationale for Selection:**
- Tech stack Vinely (Riverpod + Drift + ML Kit) tidak fit dengan starter mainstream (mostly Bloc-based)
- Solo dev value: paham setiap baris code, mudah debug saat issue
- Sesuai philosophy minimal-dependency (NFR-MAI-5)
- Setup awal "extra effort" terbayar dengan transparansi codebase
- CI/CD bisa di-add bertahap saat dibutuhkan, bukan upfront

**Initialization Command:**

```bash
# Step 1: Buat project Flutter
flutter create vinely \
  --org com.irvine \
  --platforms android \
  --description "Vinely - personal finance tracker"

cd vinely

# Step 2: Add core dependencies (state management, routing, DB)
flutter pub add flutter_riverpod
flutter pub add riverpod_annotation
flutter pub add --dev riverpod_generator riverpod_lint custom_lint
flutter pub add go_router
flutter pub add drift
flutter pub add sqlite3_flutter_libs
flutter pub add sqlcipher_flutter_libs
flutter pub add path_provider
flutter pub add path
flutter pub add --dev drift_dev build_runner

# Step 3: Add OCR & camera (capture)
flutter pub add google_mlkit_text_recognition
flutter pub add image_picker
flutter pub add camera

# Step 4: Add UI utilities
flutter pub add google_fonts
flutter pub add flutter_animate

# Step 5: Add system integration (permissions, biometric, notifications)
flutter pub add permission_handler
flutter pub add local_auth
flutter pub add flutter_local_notifications

# Step 6: Add backup & data utilities
flutter pub add intl  # Indonesia locale & date formatting
flutter pub add csv  # CSV export
flutter pub add archive  # Backup compression

# Step 7: Add dev tooling
flutter pub add --dev flutter_lints
flutter pub add --dev mockito
flutter pub add --dev build_runner

# Step 8: Generate code (Drift schemas, Riverpod providers)
dart run build_runner build --delete-conflicting-outputs
```

**Note:** Versi exact tiap package akan diverifikasi via `pub.dev` saat sprint 1 mulai. Project initialization adalah **first implementation story** sebelum fitur apapun.

### Architectural Decisions Provided by Vanilla Starter + Choices

**Language & Runtime:**
- Dart (latest stable, di-pin via `flutter --version`)
- Flutter SDK (latest stable channel)
- Min Android SDK: 24 (Android 7.0)
- Target SDK: latest stable (refresh tiap rilis Android)

**Styling Solution:**
- Flutter Material 3 (`useMaterial3: true`)
- Custom theme tokens via `ThemeData` extension (Step 8 Visual Foundation di UX spec)
- Google Fonts via `google_fonts` package (Plus Jakarta Sans)

**Build Tooling:**
- Flutter built-in build system (Gradle untuk Android)
- `build_runner` untuk codegen (Drift schemas, Riverpod providers)
- ProGuard/R8 untuk release build minification (default Android)

**Testing Framework:**
- `flutter_test` (built-in widget & unit tests)
- `mockito` untuk mocking dependencies
- Integration test optional Phase 2 via `integration_test` package

**Code Organization:**
- Custom folder structure (akan dirancang di Step 6 — Structure)
- Feature-first architecture (`lib/features/<feature_name>/`)
- Layered: data, domain, presentation per feature

**Development Experience:**
- Hot reload via Flutter
- Riverpod DevTools (debugging providers)
- Drift inspector (debugging DB queries)
- Android Studio atau VS Code dengan Flutter extension
- GitHub Actions CI sederhana (build + test) — set up Phase 2

### Curated Package List

Each justified per minimal-dependency philosophy (NFR-MAI-5):

| Package | Purpose | Justification |
|---------|---------|---------------|
| `flutter_riverpod` | State management | Explicit, testable, scaling-friendly untuk solo dev |
| `riverpod_annotation` + generator | Type-safe Riverpod codegen | Reduces boilerplate, type-safe |
| `go_router` | Declarative routing | Type-safe, deep link support |
| `drift` + `sqlcipher_flutter_libs` | Encrypted SQLite | Type-safe SQL dengan encryption (NFR-SEC-1) |
| `google_mlkit_text_recognition` | On-device OCR | Free, offline, Android-supported (NFR-PER-10) |
| `image_picker` + `camera` | Foto struk | Standard Flutter packages |
| `google_fonts` | Custom typography | Plus Jakarta Sans dynamically loaded |
| `flutter_animate` | Animation utilities | Composable animations untuk reflection card P2 |
| `permission_handler` | Runtime permissions | Just-in-time permission flow |
| `local_auth` | Biometric / PIN | App lock (FR3) |
| `flutter_local_notifications` | Daily reminder | Local-only, no FCM dependency MVP |
| `intl` | I18n & date format | Indonesia locale support |
| `csv` | CSV export | FR38 |
| `archive` | Backup compression | Encrypted backup ke Google Drive |

**No analytics/ads SDKs di MVP.** Crash reporting (Sentry) opsional, dievaluasi sebelum first release.

### First Implementation Story

Karena starter custom hand-roll, **first story** adalah:

> "Project Setup — Inisialisasi Flutter project dengan dependency curated, theme tokens basic, dan smoke test 'Hello Vinely' running di Android emulator + device fisik."

Acceptance criteria:
- `flutter run` works di emulator dan device
- All dependencies di pubspec ter-resolved tanpa conflict
- `build_runner` generate sukses
- Material 3 theme dengan sage primary terlihat
- Smoke test `flutter test` pass

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**
1. Data model & schema design (transaction, wallet, category, tag)
2. Aggregation strategy (pre-computed vs on-the-fly)
3. Repository abstraction depth (Phase 2 sync prep)
4. Error handling pattern (Result<T,E> vs exceptions)
5. Time zone & date storage strategy

**Important Decisions (Shape Architecture):**
6. Migration strategy
7. Backup format
8. Logging strategy
9. Phase 2 sync provider preference (decided directionally now)
10. CI/CD strategy

**Deferred Decisions (Post-MVP):**
- Specific sync conflict resolution algorithm
- Cloud provider final choice (Supabase vs Firebase vs custom)
- iOS port architecture details
- Web companion architecture details

### Data Architecture

#### Decision 1: Schema Design Philosophy

**Decision:** Traditional relational CRUD with normalized schema.

**Rationale:**
- Vinely's domain (transactions, wallets, categories) maps cleanly to relational model
- Event sourcing introduces complexity yang tidak proporsional untuk personal finance
- Drift menyediakan type-safe ORM, query builder, dan migrations matang
- Easier to query (dashboard aggregations) vs event store

**Schema (MVP):**

```sql
-- Wallets (cash, banks, e-wallets, credit cards)
CREATE TABLE wallets (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    type TEXT NOT NULL,  -- 'cash', 'bank', 'ewallet', 'credit_card'
    icon TEXT,
    color INTEGER,
    initial_balance INTEGER NOT NULL,  -- cents/satuan terkecil
    credit_limit INTEGER,  -- nullable, hanya credit_card
    is_active INTEGER NOT NULL DEFAULT 1,
    sort_order INTEGER NOT NULL DEFAULT 0,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL
);

-- Categories (default + custom)
CREATE TABLE categories (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    icon TEXT,
    color INTEGER,
    parent_id INTEGER,  -- nullable, untuk subcategory (P2)
    is_default INTEGER NOT NULL DEFAULT 0,
    is_active INTEGER NOT NULL DEFAULT 1,
    sort_order INTEGER NOT NULL DEFAULT 0,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL
);

-- Tags (cross-category labels)
CREATE TABLE tags (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE,
    color INTEGER,
    created_at INTEGER NOT NULL
);

-- Transactions (core entity)
CREATE TABLE transactions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    type TEXT NOT NULL,  -- 'expense', 'income', 'transfer'
    amount INTEGER NOT NULL,  -- cents
    currency TEXT NOT NULL DEFAULT 'IDR',
    wallet_id INTEGER NOT NULL,
    category_id INTEGER,  -- nullable for transfers
    counterpart_wallet_id INTEGER,  -- nullable, hanya transfer
    merchant TEXT,
    note TEXT,
    occurred_at INTEGER NOT NULL,  -- unix ms, UTC
    timezone TEXT NOT NULL DEFAULT 'Asia/Jakarta',
    source TEXT NOT NULL DEFAULT 'manual',  -- 'manual', 'ocr', 'lump_sum', 'voice', 'auto_detect'
    receipt_path TEXT,  -- path to encrypted local file
    is_uncategorized INTEGER NOT NULL DEFAULT 0,  -- "tidak tercatat" status
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    FOREIGN KEY (wallet_id) REFERENCES wallets(id),
    FOREIGN KEY (category_id) REFERENCES categories(id),
    FOREIGN KEY (counterpart_wallet_id) REFERENCES wallets(id)
);

-- Many-to-many: transactions to tags
CREATE TABLE transaction_tags (
    transaction_id INTEGER NOT NULL,
    tag_id INTEGER NOT NULL,
    PRIMARY KEY (transaction_id, tag_id),
    FOREIGN KEY (transaction_id) REFERENCES transactions(id) ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
);

-- Settings (preferences key-value)
CREATE TABLE settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at INTEGER NOT NULL
);

-- Indexes (NFR-PER-7 query <100ms)
CREATE INDEX idx_tx_occurred_at ON transactions(occurred_at DESC);
CREATE INDEX idx_tx_wallet ON transactions(wallet_id, occurred_at DESC);
CREATE INDEX idx_tx_category ON transactions(category_id, occurred_at DESC);
CREATE INDEX idx_tx_type ON transactions(type, occurred_at DESC);
```

**Storage Notes:**
- Amount disimpan sebagai integer (cents/satuan terkecil) — hindari floating point precision issue
- Timestamps disimpan UTC unix ms — convert ke timezone user saat display
- Currency 'IDR' default, tapi field tersedia untuk multi-currency Phase 2
- `is_uncategorized` flag untuk Backfill journey (status valid, bukan error)

#### Decision 2: Aggregation Strategy

**Decision:** Real-time queries with indexes (NOT pre-computed aggregates).

**Rationale:**
- MVP target ≤10K transaksi (NFR-SCA-1) — query cepat dengan indexes proper
- Pre-computed aggregates introduce invalidation complexity (cache stale)
- Drift + SQLite indexes mampu deliver <100ms untuk aggregation umum
- Phase 2 bila volume ≥50K transaksi, bisa migrate ke aggregate tables

**Implementation:**
- Dashboard aggregations (net worth, monthly total, top kategori) = SQL queries dengan indexes
- Cache di Riverpod provider (auto-invalidate saat transaction CRUD)
- Use `StreamBuilder` / `ref.watch` untuk reactive updates

**Performance benchmark plan (Sprint 1):**
- Insert 10,000 dummy transaksi
- Query "monthly total" — target <100ms
- Query "top 5 kategori bulan ini" — target <100ms
- Query "net worth" — target <50ms

#### Decision 3: Migration Strategy

**Decision:** Drift's built-in migration system, version-controlled.

**Convention:**
- Setiap schema change = increment `schemaVersion` + tambah migration step
- Migration files di `lib/data/migrations/migration_v{n}.dart`
- Backward-compatible: never remove columns, deprecate dulu
- Test migration dengan Drift's testing utilities sebelum release

#### Decision 4: Backup Format

**Decision:** Encrypted SQL dump compressed dengan gzip, ke Google Drive user.

**Rationale:**
- SQL dump format = portable, human-inspectable saat decrypted
- Gzip compression mengurangi ukuran file
- Encryption AES-256-GCM dengan key derived dari user PIN/biometric (NFR-SEC-5)
- Google Drive App Folder = sandboxed, hanya app Vinely yang akses

**Backup file structure:**
- `vinely_backup_YYYYMMDD_HHmmss.vbk` (encrypted gzipped SQL dump + metadata)
- Metadata: schema version, app version, transaction count, backup timestamp

### Authentication & Security (MVP)

#### Decision 5: Local Auth Strategy

**Decision:** PIN (6-digit) primary + Biometric optional fallback.

**Rationale:**
- PIN setup wajib di onboarding (FR3) — fallback bila biometric gagal/hardware tidak support
- Biometric (`local_auth`) optional toggle — UX lebih cepat
- PIN disimpan sebagai bcrypt hash di Settings table (bukan plaintext)
- Biometric tidak menyimpan apapun di app — pakai Android Keystore untuk encryption key release

**Lock behavior:**
- Auto-lock setelah 5 menit idle (configurable)
- Lock saat app ke background (configurable)
- Force lock setelah failed PIN attempts (3x → 30s cooldown)

#### Decision 6: Encryption Key Management

**Decision:** Database encryption key derived dari user PIN, disimpan di Android Keystore.

**Rationale:**
- Database key TIDAK tersimpan plaintext anywhere
- PBKDF2 dari user PIN + salt → produces SQLCipher key
- Salt disimpan di SharedPreferences (low-sensitivity)
- Saat user buka app: PIN entered → derive key → unlock SQLCipher

**Trade-off:**
- Bila user lupa PIN, data unrecoverable kecuali ada backup
- Compensate dengan strong backup flow (auto + manual export)
- User edukasi via empty state copy "PIN penting, tidak bisa direset tanpa kehilangan data"

### API & Communication Patterns

#### Decision 7: MVP — No API (Local-Only)

**Decision:** MVP tidak punya API/backend. Semua data di local SQLite.

**Rationale:**
- NFR-PER-10: 100% functional offline
- Operational cost <Rp 100K/bulan (tanpa server)
- Privacy-first: data tidak meninggalkan device kecuali user opt-in backup

**Phase 2 API Strategy (Tentative — diputuskan saat Phase 2):**
- **Likely choice: Supabase** (open-source, self-hostable, PostgreSQL+RLS, Realtime)
- Alternatif: Firebase (vendor lock-in concern), custom Express+Postgres (overhead)
- API design: REST + Supabase Realtime untuk live sync
- Auth: Magic link email atau passwordless

### Frontend Architecture

#### Decision 8: State Management Pattern

**Decision:** Riverpod 3 dengan code generation (`@riverpod` annotation).

**Provider hierarchy:**
- **Repository providers:** singleton, di-init di app start
- **Service providers:** singleton (CaptureService, AggregationService, dll.)
- **State providers (StateNotifierProvider equivalent):** untuk mutable state
- **Future/Stream providers:** untuk async data
- **Family providers:** untuk parameterized data

**Convention:**
- File structure: `<feature>/providers/<provider_name>.dart`
- `.g.dart` generated otomatis via build_runner
- Providers di-test dengan ProviderContainer di test

#### Decision 9: Routing Structure

**Decision:** `go_router` dengan nested routes untuk bottom navigation.

**Top-level routes:**

```dart
final router = GoRouter(
  initialLocation: '/home',
  redirect: lockScreenGuard,
  routes: [
    ShellRoute(
      builder: (context, state, child) => MainScaffold(child),
      routes: [
        GoRoute(path: '/home', builder: ...),
        GoRoute(path: '/laporan', builder: ...),
        GoRoute(path: '/settings', builder: ...),
      ],
    ),
    GoRoute(path: '/lock', builder: ...),
    GoRoute(path: '/onboarding', builder: ...),
    GoRoute(path: '/wallet/:id', builder: ...),
    GoRoute(path: '/transaction/:id', builder: ...),
  ],
);
```

#### Decision 10: Bottom Sheet State Management

**Decision:** Sheet state managed via Riverpod scoped provider, dismiss via Navigator.

**Rationale:**
- Capture confirm sheet butuh state (parsed transaction, edit mode, validation)
- Riverpod auto-dispose saat sheet closed → no memory leak
- Navigator pop untuk dismiss = standard Flutter pattern

### Infrastructure & Deployment

#### Decision 11: CI/CD Strategy

**Decision:** GitHub Actions sederhana — build + test only di MVP. Deploy manual.

**MVP CI workflow:**
- On push to main: run `flutter analyze`, `flutter test`, build debug APK
- Artifact: debug APK untuk Irvine test
- Phase 2: tambah build release APK + auto-upload ke Play Store internal testing

#### Decision 12: Distribution Strategy

**Decision:** Play Store internal testing track (MVP) → Play Store production (saat siap share).

**Phase 1 (Personal):** Internal testing, hanya Irvine sebagai tester
**Phase 2 (Sharing):** Closed testing, 5-10 sharers via email invite
**Phase 3 (Public):** Production listing dengan store description, screenshot, dll.

#### Decision 13: Crash Reporting

**Decision:** Defer ke Phase 2. MVP tanpa crash reporting otomatis.

**Phase 2 plan:** Sentry dengan `before_send` callback untuk PII scrub.

### Cross-Cutting Decisions

#### Decision 14: Error Handling Pattern

**Decision:** `Result<T, AppError>` sealed class untuk operasi yang bisa fail predictably; Exception untuk programmer error.

**Convention:**

```dart
sealed class Result<T> {
  const Result();
}

class Success<T> extends Result<T> {
  final T value;
  const Success(this.value);
}

class Failure<T> extends Result<T> {
  final AppError error;
  const Failure(this.error);
}

sealed class AppError {
  String get userMessage; // tone-protected (no-guilt!)
}

class ParseError extends AppError { ... }
class ValidationError extends AppError { ... }
class StorageError extends AppError { ... }
class OcrError extends AppError { ... }
```

#### Decision 15: Time Zone & Date Storage

**Decision:** Store UTC unix ms + user's IANA timezone string. Display in user's timezone.

**Rationale:**
- UTC storage = canonical, unambiguous
- IANA timezone string (e.g., 'Asia/Jakarta') stored per transaction → bila user travel, transaction tetap correct
- Display via `intl` package dengan locale 'id_ID'

**Default timezone:**
- Indonesia user mostly 'Asia/Jakarta' (WIB)
- Auto-detect dari device, override-able di Settings

#### Decision 16: Logging Strategy

**Decision:** Conditional logging dengan kill switch di production. Use `dart:developer` log.

**Convention:**

```dart
import 'dart:developer' as dev;

class Logger {
  static void debug(String message, {String? feature}) {
    if (kReleaseMode) return;
    dev.log(message, name: feature ?? 'vinely');
  }

  static void error(String message, {Object? error, StackTrace? stack, String? feature}) {
    dev.log(message, name: feature ?? 'vinely', error: error, stackTrace: stack);
    // Phase 2: send to Sentry (PII-scrubbed)
  }
}
```

### Decision Impact Analysis

**Implementation Sequence:**
1. Project setup + theme tokens (Sprint 1)
2. Database schema + migrations (Sprint 1)
3. Wallet management (Sprint 1)
4. Capture flow — text NL parser (Sprint 2)
5. Capture flow — OCR pipeline (Sprint 2)
6. Dashboard aggregations (Sprint 3)
7. Reporting bulanan (Sprint 3)
8. Backfill flow (Sprint 4)
9. Polish + edge cases (Sprint 4)
10. Backup to Google Drive (Sprint 4)

**Cross-Component Dependencies:**
- Database schema → ALL data layers
- Theme tokens → ALL UI components
- Repository pattern → ALL features (foundational for Phase 2 sync)
- Result<T> error handling → ALL services
- Riverpod providers → ALL state-aware features

## Implementation Patterns & Consistency Rules

### Pattern Categories Defined

**Critical Conflict Points:** 8 area utama dimana AI agents bisa membuat keputusan berbeda — di-resolve eksplisit di section ini.

### Naming Patterns

#### Database Naming (Drift / SQLite)

| Element | Convention | Example |
|---------|-----------|---------|
| Table names | `snake_case`, plural | `transactions`, `wallet_balances`, `transaction_tags` |
| Column names | `snake_case` | `wallet_id`, `occurred_at`, `is_uncategorized` |
| Primary key | `id` (autoincrement integer) | `id INTEGER PRIMARY KEY AUTOINCREMENT` |
| Foreign key | `<entity>_id` | `wallet_id`, `category_id` |
| Timestamps | `<verb>_at` (unix ms UTC) | `created_at`, `updated_at`, `occurred_at` |
| Boolean | `is_<adj>` (INTEGER 0/1) | `is_active`, `is_uncategorized` |
| Index | `idx_<table>_<columns>` | `idx_tx_occurred_at`, `idx_tx_wallet` |
| Junction table | `<entity1>_<entity2>` | `transaction_tags` |

#### Dart Code Naming (sesuai Effective Dart + project specific)

| Element | Convention | Example |
|---------|-----------|---------|
| Library/file | `lower_snake_case.dart` | `wallet_repository.dart`, `capture_screen.dart` |
| Class | `UpperCamelCase` | `WalletRepository`, `CaptureScreen`, `Transaction` |
| Mixin | `UpperCamelCase` ending `Mixin` | `LoggerMixin` |
| Enum | `UpperCamelCase`, values `lowerCamelCase` | `enum TransactionType { expense, income, transfer }` |
| Function/method | `lowerCamelCase` (verb-first) | `saveTransaction()`, `parseAmount()`, `getNetWorth()` |
| Variable/field | `lowerCamelCase` (noun) | `walletId`, `currentBalance`, `selectedCategory` |
| Constant | `lowerCamelCase` (with `const`) | `const maxPinAttempts = 3;` |
| Private member | `_lowerCamelCase` (underscore prefix) | `_database`, `_validatePin()` |
| Generic type | Single uppercase letter or descriptive | `Result<T>`, `Either<L, R>` |

#### Riverpod Provider Naming

| Element | Convention | Example |
|---------|-----------|---------|
| Provider function | `lowerCamelCase` | `walletsProvider`, `monthlyTotalProvider` |
| Notifier class | `UpperCamelCase` ending `Notifier` | `CaptureFormNotifier`, `WalletListNotifier` |
| Provider file | `<feature>_providers.dart` atau split per provider | `wallet_providers.dart` |
| Family parameter | descriptive name | `transactionByIdProvider(int id)` |

#### File Naming Convention

| Type | Pattern | Example |
|------|---------|---------|
| Screen | `<feature>_screen.dart` | `home_screen.dart`, `capture_screen.dart` |
| Widget (page-level) | `<feature>_<role>.dart` | `home_dashboard.dart`, `wallet_card.dart` |
| Provider | `<feature>_providers.dart` | `wallet_providers.dart` |
| Repository | `<entity>_repository.dart` | `transaction_repository.dart` |
| Service | `<role>_service.dart` | `capture_service.dart`, `ocr_service.dart` |
| Model | `<entity>.dart` (singular) | `transaction.dart`, `wallet.dart` |
| DAO (Drift) | `<entity>_dao.dart` | `transaction_dao.dart` |
| Test | mirror src + `_test.dart` | `wallet_repository_test.dart` |

### Structure Patterns

#### Feature-First Organization

Folder organization mengikuti **vertical slices** — tiap feature own data, domain, dan presentation. Detail folder structure ada di section "Project Structure" (Step 6).

#### Folder Rules

1. **Feature folders are vertical slices** — own data, domain, presentation. Avoid splitting one feature lintas folder lain.
2. **`shared/` for reusable widgets** — only put here bila dipakai minimal 2 features.
3. **`data/` for cross-feature infrastructure** — database setup, encryption, backup yang touch many features.
4. **`core/` should have zero Flutter dependencies** — pure Dart, untuk testability max.
5. **`platform/` for Android-specific integration** — permission handlers, native wrappers.
6. **Each feature has a barrel file** (`<feature>.dart`) yang export public API.
7. **Tests mirror lib/ structure** — easy navigation.

#### Layered Architecture per Feature

Each feature follows simplified clean architecture:

```
features/<name>/
├── data/                  # Implementation details
│   ├── repositories/      # Concrete repository implementations
│   ├── sources/           # Local DB sources (DAOs)
│   └── models/            # Data transfer objects
├── domain/                # Pure Dart, no Flutter
│   ├── entities/          # Domain entities (Transaction, Wallet)
│   ├── value_objects/     # Money, Period, Percentage
│   ├── repositories/      # Repository abstract interfaces
│   └── use_cases/         # Use cases (jika logic kompleks)
└── presentation/          # Flutter UI
    ├── screens/           # Full screens (1 file per route)
    ├── widgets/           # Feature-specific widgets
    └── providers/         # Riverpod providers
```

**Important:** **Use cases optional.** Untuk feature simple (CRUD), repository → notifier sudah cukup. Tambah use case hanya bila ada logic non-trivial yang reusable.

### Format Patterns

#### Date & Time Format

- **Storage:** unix ms (integer) UTC + IANA timezone string
- **Display (Indonesia):** `intl` dengan locale `'id_ID'`
  - Date: `dd MMM yyyy` → "10 Mei 2026"
  - DateTime: `dd MMM yyyy, HH:mm` → "10 Mei 2026, 14:30"
  - Relative: `intl` relativeTime → "2 menit lalu", "kemarin"
- **NEVER store as ISO string** — sulit query range, timezone ambiguity.

#### Money Format

- **Storage:** integer (cents/satuan terkecil), currency string ('IDR' default)
- **Display:** custom Indonesia formatter
  - `Rp 25.000` (dot thousand separator, no decimal untuk IDR)
  - `Rp 1,2 juta` untuk shortened (>= 1M)
  - `Rp 25rb` / `Rp 1,5jt` untuk casual display
- **Money value object:**

```dart
class Money {
  final int amountCents;
  final String currencyCode;
  String formatted({bool casual = false}); // smart formatter
}
```

#### JSON Field Naming (Phase 2 Sync API)

- **Server side (Phase 2):** `snake_case` (PostgreSQL convention)
- **Client side (Dart):** `camelCase` (Dart convention)
- **Conversion:** via Drift's serialization OR manual `fromJson`/`toJson`
- **Convention saat manual:** explicit map, jangan trust auto-conversion

#### Boolean Storage

- **In SQLite:** INTEGER 0 (false) / 1 (true)
- **In Dart:** `bool` proper
- **Drift converts otomatis** via `IntColumn` to `BoolColumn` mapping

### Communication Patterns

#### Event Naming (Riverpod Notifier Methods / Internal Events)

- **Mutations on Notifier:** verb-first method, past tense untuk events
  - `void addTransaction(Transaction tx)` — mutation
  - `void onTransactionAdded(Transaction tx)` — listener callback
- **Stream events from repository:** `<Subject><Verb-past>Event` class
  - `WalletCreatedEvent`, `TransactionDeletedEvent`
- **NO global event bus di MVP** — pakai Riverpod listener pattern

#### State Management Patterns (Riverpod)

**State update pattern:**
- **Always immutable** — pakai `copyWith` atau `freezed` (preferred)
- **AsyncValue untuk async data** — `AsyncValue<List<Transaction>>` bukan tuple loading/error
- **State separation:** UI state (form fields) vs domain state (transactions list) — beda provider

**Provider scoping:**
- **App-level:** Repository, Service, Database (autoDispose: false)
- **Screen-level:** ViewModel/Notifier (autoDispose: true)
- **Sheet-level:** Capture form state (autoDispose: true)

**Convention saat refactor:**
- Extract logic dari Notifier ke service bila reusable
- Avoid putting business logic di widget — selalu di Notifier atau service

### Process Patterns

#### Error Handling

**Three-tier strategy:**

1. **Predictable failures (parsing, validation, OCR low confidence) → Result<T, AppError>**

```dart
Future<Result<Transaction>> parseCapture(String input) async {
  // returns Success(transaction) or Failure(ParseError)
}
```

2. **Programmer errors (null, type mismatch) → throw exception**

```dart
if (walletId == null) throw ArgumentError('walletId required');
```

3. **Infrastructure failures (DB I/O, network) → Result<T, AppError>**

```dart
Future<Result<void>> saveTransaction(Transaction tx) async {
  try {
    await _dao.insert(tx);
    return Success(null);
  } catch (e, st) {
    Logger.error('Save failed', error: e, stack: st, feature: 'transaction');
    return Failure(StorageError(/* ... */));
  }
}
```

**User-facing error:**
- AppError punya `userMessage` property — TONE-PROTECTED (no-guilt!)
- UI menampilkan via SnackBar (untuk recoverable) atau Dialog (untuk critical)
- NEVER show stack trace ke user

#### Loading State Patterns

**Convention:**
- **Optimistic UI di mana mungkin** — assume save success, rollback on fail
- **Skeleton placeholders** untuk first load (bukan spinner di tengah)
- **Inline progress** untuk long operations (OCR, bulk import)
- **Pull-to-refresh** via Material `RefreshIndicator`

**State naming:**
- `AsyncValue<T>` punya `loading`, `data`, `error` — tidak perlu manual flag
- Avoid manual `bool isLoading` — gunakan AsyncValue atau wrap result

#### Validation Timing

- **Real-time:** hanya format obvious (numeric, length max)
- **On-blur:** untuk field-level validation (email format, dll.)
- **On-submit:** untuk completeness check
- **NEVER show error sebelum user finish typing**

#### Logging Convention

```dart
// Good
Logger.debug('Capture parsed', feature: 'capture');
Logger.error('OCR failed', error: e, stack: st, feature: 'ocr');

// Bad
print('Capture parsed');                  // production leak
debugPrint('Save failed: ${tx.amount}');  // PII leak (amount)
```

**Levels:**
- `debug` — development only, scrub di release
- `info` — important state changes (rare)
- `warning` — recoverable issues
- `error` — failures yang affect user

### Enforcement Guidelines

**All AI Agents (and human) MUST:**

1. **Follow snake_case for DB, camelCase for Dart code** — no mixing
2. **Place feature code di `lib/features/<name>/`** — never split lintas folder lain
3. **Pure Dart di `lib/core/`** — no Flutter imports
4. **Money & DateTime via value objects** — never raw int/string for these
5. **Async via AsyncValue** — never custom loading/error tuple
6. **Errors via Result<T, AppError>** untuk predictable, throw untuk programmer error
7. **PII never di logs** — gunakan Logger, never `print()` atau `debugPrint()`
8. **Test mirror lib/ structure** — easy to find
9. **Theme tokens via Theme.of(context)** — never hardcoded color/size/spacing
10. **Semantic widgets untuk a11y** — wrap interactive widgets dengan `Semantics()` bila label tidak obvious

### Pattern Examples

#### Good Examples

```dart
// Good: snake_case DB, camelCase Dart, immutable state, Result error handling
class TransactionRepository {
  Future<Result<Transaction>> save(Transaction tx) async {
    try {
      final id = await _dao.insert(_toRow(tx));
      return Success(tx.copyWith(id: id));
    } catch (e, st) {
      Logger.error('Save failed', error: e, stack: st, feature: 'transaction');
      return Failure(StorageError.writeFailed(e.toString()));
    }
  }
}

// Good: Riverpod with AsyncValue
@riverpod
class WalletList extends _$WalletList {
  @override
  Future<List<Wallet>> build() async {
    return ref.read(walletRepositoryProvider).getAll();
  }

  Future<void> addWallet(Wallet wallet) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() async {
      await ref.read(walletRepositoryProvider).save(wallet);
      return ref.read(walletRepositoryProvider).getAll();
    });
  }
}

// Good: Theme tokens, semantic widgets
Widget build(BuildContext context) {
  final theme = Theme.of(context);
  return Semantics(
    label: 'Total kekayaan bersih',
    child: Container(
      padding: EdgeInsets.all(VinelyTokens.spacing.lg),
      color: theme.colorScheme.primaryContainer,
      child: Text('Rp 12.350.000', style: theme.textTheme.displayLarge),
    ),
  );
}
```

#### Anti-Patterns (Hindari)

```dart
// Bad: PII in logs
debugPrint('Saved transaction Rp ${tx.amount}'); // amount = PII!

// Bad: hardcoded colors/sizes
Container(color: Color(0xFF5F7A61), padding: EdgeInsets.all(16));
// Use: Theme.of(context).colorScheme.primary, VinelyTokens.spacing.lg

// Bad: bool flags instead of AsyncValue
class WalletState {
  bool isLoading;
  String? errorMessage;
  List<Wallet> wallets;
} // Use AsyncValue<List<Wallet>> instead

// Bad: throw for predictable failure
Future<Transaction> parseCapture(String input) async {
  if (!isValid(input)) throw ParseError(); // returns Result<T> instead
}

// Bad: mixing snake_case and camelCase
final user_id = wallet.walletId; // pick one!

// Bad: feature code di folder shared
// lib/shared/widgets/capture_textbox.dart // Capture is feature-specific!
// Move to: lib/features/capture/presentation/widgets/

// Bad: business logic di widget
Widget build(BuildContext context) {
  final total = transactions.fold(0, (sum, tx) => sum + tx.amount); // logic in widget
  // Move to provider: ref.watch(monthlyTotalProvider)
}
```

### Pattern Enforcement

**Verification:**
- Code review oleh Irvine sendiri (saat refactor)
- Lint rules di `analysis_options.yaml`:
  - `flutter_lints` (default)
  - `riverpod_lint` (Riverpod-specific)
  - Custom rules: prefer_relative_imports, avoid_print

**Pattern violations:**
- Document di `docs/violations.md` dengan tanggal dan reason
- Refactor saat sprint berikutnya bila violation tidak justified
- Update pattern doc bila ada keputusan baru yang valid

**Pattern updates:**
- Bila pattern perlu diubah → update file ini, commit dengan rationale
- ADR (Architecture Decision Record) untuk perubahan signifikan di `docs/adr/`

## Project Structure & Boundaries

### Complete Project Directory Structure

```
vinely/
├── README.md                               # Setup, build, test instructions
├── pubspec.yaml                            # Flutter dependencies
├── pubspec.lock                            # Generated, committed
├── analysis_options.yaml                   # Lint rules
├── .gitignore
├── .metadata
├── build_runner.yaml                       # Code generation config
│
├── android/                                # Android-specific
│   ├── app/
│   │   ├── build.gradle
│   │   ├── proguard-rules.pro
│   │   └── src/main/
│   │       ├── AndroidManifest.xml
│   │       └── kotlin/com/irvine/vinely/MainActivity.kt
│   ├── build.gradle
│   ├── settings.gradle
│   └── gradle.properties
│
├── lib/
│   ├── main.dart                           # App entry point
│   │
│   ├── app/                                # App-level: routing, theme
│   │   ├── app.dart
│   │   ├── router.dart
│   │   ├── locale.dart
│   │   └── theme/
│   │       ├── theme.dart
│   │       ├── color_scheme.dart
│   │       ├── text_theme.dart
│   │       ├── motion_scheme.dart
│   │       └── theme_extensions.dart
│   │
│   ├── features/                           # Vertical slices
│   │   ├── onboarding/                     # FR1-5
│   │   ├── capture/                        # FR6-13
│   │   ├── wallet/                         # FR17-20
│   │   ├── transaction/                    # CRUD foundation
│   │   ├── category/                       # FR22-25
│   │   ├── dashboard/                      # FR26-30
│   │   ├── reporting/                      # FR32-34
│   │   ├── backup/                         # FR38-40
│   │   ├── notifications/                  # FR43-47
│   │   ├── settings/
│   │   └── lock/
│   │
│   ├── shared/                             # Reusable widgets
│   │   ├── widgets/
│   │   ├── extensions/
│   │   └── shared.dart
│   │
│   ├── data/                               # Cross-feature infrastructure
│   │   ├── database/
│   │   │   ├── database.dart
│   │   │   ├── tables/
│   │   │   ├── daos/
│   │   │   ├── migrations/
│   │   │   └── seeds/
│   │   ├── encryption/
│   │   └── data_module.dart
│   │
│   ├── core/                               # Pure Dart, no Flutter imports
│   │   ├── result.dart
│   │   ├── errors/
│   │   ├── logger.dart
│   │   ├── constants.dart
│   │   ├── value_objects/
│   │   └── time/
│   │
│   └── platform/                           # Android platform integration
│       ├── permissions.dart
│       ├── camera_picker.dart
│       ├── biometric.dart
│       └── notifications.dart
│
├── assets/
│   ├── icons/                              # Wallet brand icons (BCA, GoPay, OVO, dll.)
│   └── illustrations/                      # Empty state line art
│
├── test/                                   # Mirror lib/ structure
│   ├── features/
│   ├── shared/
│   ├── data/
│   ├── core/
│   └── helpers/                            # Test fixtures, mocks
│
├── docs/
│   ├── adr/                                # Architecture Decision Records
│   ├── violations.md
│   └── setup.md
│
└── .github/
    └── workflows/
        └── ci.yml
```

(Detail lengkap per feature folder ada di companion notes Sprint 1.)

### Architectural Boundaries

#### Layer Boundaries

```
+----------------------------------------------------------+
| Presentation Layer (Flutter Widgets, Riverpod Providers) |
|  - Screens, Widgets, Providers                           |
|  - Imports: domain/, shared/, core/                      |
+----------------------------------------------------------+
                          |  uses
                          v
+----------------------------------------------------------+
| Domain Layer (Pure Dart)                                 |
|  - Entities, Value Objects, Repository interfaces        |
|  - Imports: core/ ONLY                                   |
+----------------------------------------------------------+
                          |  implemented by
                          v
+----------------------------------------------------------+
| Data Layer (Concrete implementations)                    |
|  - Repository impls, DAOs, External services             |
|  - Imports: domain/, core/, data/database/               |
+----------------------------------------------------------+
                          |  uses
                          v
+----------------------------------------------------------+
| Infrastructure (Drift DB, Encryption, Platform wrappers) |
|  - Database, Encryption, Permissions                     |
|  - Imports: core/                                        |
+----------------------------------------------------------+
```

**Boundary rules:**
- **Presentation imports Domain** — use case to entity
- **Domain imports Data** — INVERTED dependency, FORBIDDEN
- **Data imports Domain** — impl to interface
- **Core imports nothing project-specific**
- **Platform imports Core only**

#### Feature Boundaries

- Tiap feature **encapsulated** — tidak access internal feature lain
- Cross-feature communication via **shared repository providers**
- Tidak ada **feature-to-feature direct call** kecuali via shared repository

#### Data Boundaries

- Database **single instance** (Drift database) di-share lintas features
- Per-feature DAO untuk encapsulate query patterns
- Repository wrap DAO untuk **business logic** dan **error handling**

### Requirements to Structure Mapping

| Capability (FR cluster) | Folder | Key Files |
|------------------------|--------|-----------|
| **Onboarding (FR1-5)** | `lib/features/onboarding/` | welcome_screen, wallet_wizard_screen, pin_setup_screen |
| **Capture (FR6-13)** | `lib/features/capture/` | nl_parser, ocr_pipeline, capture_textbox, capture_confirm_sheet |
| **Wallets (FR17-20)** | `lib/features/wallet/` | wallet_repository, wallet_card, transfer_screen |
| **Categories (FR22-25)** | `lib/features/category/` | category_repository, category_chip, default_categories_seed |
| **Dashboard (FR26-30)** | `lib/features/dashboard/` | aggregation_service, net_worth_hero, home_screen |
| **Reporting (FR32-34)** | `lib/features/reporting/` | report_service, reflection_card, period_selector |
| **Data Mgmt (FR37-40, FR42)** | `lib/features/backup/` + `lib/data/database/` + `lib/data/encryption/` | csv_exporter, encrypted_backup, database |
| **Notifications (FR43-44, FR46-47)** | `lib/features/notifications/` | notification_scheduler, quiet_hours |

**Cross-cutting concerns:**

| Concern | Location |
|---------|----------|
| **Theme tokens** | `lib/app/theme/` |
| **Routing** | `lib/app/router.dart` |
| **Encryption** | `lib/data/encryption/` |
| **Database** | `lib/data/database/` |
| **Error handling** | `lib/core/result.dart` + `lib/core/errors/` |
| **Logging** | `lib/core/logger.dart` |
| **Money/Date utilities** | `lib/core/value_objects/` + `lib/core/time/` |
| **Permissions** | `lib/platform/permissions.dart` |

### Integration Points

#### Internal Communication

- **UI to Notifier:** widget calls notifier method, watches AsyncValue
- **Notifier to Repository:** notifier calls repository, handles Result
- **Repository to DAO:** repository converts entity to/from database row
- **DAO to Drift:** generated SQL via type-safe builder

#### External Integrations (MVP)

| Integration | Purpose | Location |
|-------------|---------|----------|
| **Google ML Kit** | OCR struk | `lib/features/capture/data/ocr_pipeline.dart` |
| **camera + image_picker** | Foto capture | `lib/platform/camera_picker.dart` |
| **local_auth** | Biometric | `lib/platform/biometric.dart` |
| **flutter_local_notifications** | Reminders | `lib/platform/notifications.dart` |
| **permission_handler** | Runtime perms | `lib/platform/permissions.dart` |
| **Google Drive (Phase 2-ready)** | Backup | `lib/features/backup/data/google_drive_client.dart` |

#### Critical Data Flows

**Capture flow:**

```
User input (text)
  -> CaptureTextbox widget
  -> CaptureFormNotifier (provider)
  -> NLParser.parse(input)
  -> Result<ParsedTransaction>
  -> Show confirm sheet OR error
  -> User confirms
  -> TransactionRepository.save(tx)
  -> TransactionDAO.insert(row) [Drift]
  -> SQLite (encrypted)
  -> Notifier emits success
  -> Dashboard provider invalidates -> UI updates
```

**Dashboard flow:**

```
User opens Home
  -> HomeScreen widget
  -> ref.watch(dashboardSummaryProvider)
  -> AggregationService.computeSummary()
  -> Multiple SQL queries (net worth, monthly total, top kategori)
  -> Returns DashboardSummary
  -> Widget builds UI dengan data
```

### File Organization Patterns

- **Configuration files:** root level (pubspec.yaml, analysis_options.yaml, build_runner.yaml, .github/workflows/)
- **Source organization:** Feature-first at top level, layered (data/domain/presentation) within feature
- **Test organization:** Mirror lib/ structure di test/
- **Asset organization:** `assets/icons/` untuk wallet brands, `assets/illustrations/` untuk empty states

### Development Workflow Integration

- `flutter run` — debug mode dengan hot reload
- `flutter build apk --release` — production APK
- `dart run build_runner build` — code generation (Drift, Riverpod)
- `flutter test` — run all tests
- `flutter test --coverage` — generate coverage report
- Target: ≥70% coverage untuk capture parser, kategorisasi, budget calculation

## Architecture Validation Results

### Coherence Validation

#### Decision Compatibility

Semua technology choices terbukti compatible:

| Technology | Compatibility Check |
|------------|---------------------|
| **Flutter + Dart** | Foundation, full ecosystem support |
| **Riverpod + Material 3** | Native Flutter, no conflict |
| **Drift + SQLCipher** | Drift supports SQLCipher via `sqlcipher_flutter_libs` |
| **Google ML Kit + camera** | Both Google-published packages, work together |
| **go_router + Riverpod** | go_router supports Riverpod state-aware redirects |
| **flutter_local_notifications** | No conflicts dengan permission_handler |
| **local_auth + permission_handler** | Both standard Flutter, used in tandem |

**Status:** No technology conflicts detected.

#### Pattern Consistency

| Aspect | Verification |
|--------|--------------|
| Naming (DB vs Dart) | snake_case (DB) + camelCase (Dart) — consistent across all examples |
| Folder structure | Feature-first + layered — matches all 11 features |
| Error handling | Result<T, AppError> consistent (predictable) + exception (programmer) |
| State management | AsyncValue everywhere, no manual loading flags |
| Theme tokens | Theme.of(context) + VinelyTokens — no hardcoded colors |

**Status:** Patterns coherent across all sections.

#### Structure Alignment

| Layer | Aligns With |
|-------|-------------|
| `lib/core/` (pure Dart) | NFR-MAI-2 testability requirement |
| `lib/features/` (vertical slices) | FR clusters mapped 1:1 to features |
| `lib/data/database/` | Drift Decision 1 schema, Decision 2 indexes |
| `lib/platform/` | Encapsulates Android-specific (NFR-COM-1 API 24+) |
| `lib/shared/components/` | 5 signature components dari UX spec |

**Status:** Structure supports all decisions and patterns.

### Requirements Coverage Validation

#### Functional Requirements Coverage

| FR Cluster | Folder | Coverage |
|-----------|--------|----------|
| **Onboarding (FR1-5)** | `lib/features/onboarding/` | All 5 FRs mapped to screens |
| **Capture (FR6-13)** | `lib/features/capture/` | All 8 FRs (text NL, photo OCR, bulk OCR, lump-sum, edit/delete, suggestions) |
| **Phase 2 Capture (FR14-16)** | `lib/features/capture/` (P2 stubs) | Voice + Notif + SMS marked Phase 2 |
| **Wallet Mgmt (FR17-20)** | `lib/features/wallet/` | All 4 FRs mapped (saldo view, CRUD, transfer, credit limit) |
| **Categorization (FR22-25)** | `lib/features/category/` | All 4 FRs mapped (default + custom + tag + per-wallet default) |
| **Dashboard (FR26-30)** | `lib/features/dashboard/` | All 5 FRs mapped (net worth, breakdown wallet, monthly total, top 5 kategori, sisa-sampai-gajian) |
| **Reporting (FR32-34)** | `lib/features/reporting/` | All 3 FRs (auto monthly report, drill-down, filter) |
| **Data Mgmt (FR37-40, FR42)** | `lib/features/backup/` + `lib/data/encryption/` | All 5 FRs (encrypted local, CSV export, Google Drive backup, delete-my-data, no third-party leakage) |
| **Notifications (FR43-44, FR46-47)** | `lib/features/notifications/` | All 4 FRs mapped (daily reminder, weekly summary, quiet hours, granular toggle) |
| **Phase 2 Sync (FR41)** | Repository abstraction in place | Ready untuk plug-in cloud sync di Phase 2 |
| **Phase 2 Insights (FR21, FR31, FR35-36, FR45)** | Stubs di feature folders | Marked clearly Phase 2 |
| **Phase 3 Sharing (FR48-50)** | Out of scope MVP | Architectural seam ada di Repository pattern |

**Coverage MVP:** 35/35 FRs — 100%
**Coverage Phase 2-prep:** Architectural seams ready, no rework needed
**Coverage Phase 3-prep:** Repository abstraction memungkinkan multi-user later

#### Non-Functional Requirements Coverage

| NFR | Architectural Solution |
|-----|----------------------|
| **NFR-PER-1** Cold start <2s | Minimal init, lazy load providers |
| **NFR-PER-2** Warm start <500ms | Riverpod's lazy provider eval |
| **NFR-PER-3-5** Capture <5-15s | On-device OCR (no network), parser optimized |
| **NFR-PER-6** Dashboard <1s/1000+ tx | Indexed queries (idx_tx_*), Riverpod caching |
| **NFR-PER-7** DB query <100ms | SQLite indexes, prepared statements |
| **NFR-PER-10** 100% offline | Local-first architecture, no API in MVP |
| **NFR-SEC-1** AES-256 at-rest | SQLCipher dengan key dari PIN+PBKDF2 |
| **NFR-SEC-3** PIN/Biometric | Decision 5 + lock feature |
| **NFR-SEC-6** No SDK access tx data | Curated package list, no analytics SDK |
| **NFR-PRI-1-6** Privacy stance | Decision 6 key mgmt + just-in-time permissions + no PII analytics |
| **NFR-REL-1-2** Crash-free + no data loss | Result<T,E> pattern + write-through DB |
| **NFR-REL-5** Auto backup weekly | backup feature dengan scheduler |
| **NFR-SCA-1** 10K+ transaksi | Indexed schema (Decision 1) + benchmark plan Sprint 1 |
| **NFR-SCA-3** Phase 2 backend ready | Repository abstraction sejak MVP |
| **NFR-ACC-1-6** WCAG 2.1 AA | Material 3 default + semantic widgets pattern |
| **NFR-COM-1** Android 24+ | Decision 11 distribution |
| **NFR-MAI-1** Setup ≤30 min | README detailed, curated dependency list |
| **NFR-MAI-2** Coverage ≥70% (parser, kategorisasi, budget) | Test mirror structure, helpers dir |
| **NFR-MAI-4** ADR | `docs/adr/` folder dengan template |
| **NFR-MAI-5** Justified deps | 14 packages each justified di Step 3 |
| **NFR-INT-1-3** Provider abstraction | OCR/Sync/Notif parser modular dari awal |

**Coverage NFR:** Comprehensive — all 8 NFR categories addressed.

### Implementation Readiness Validation

| Aspect | Status |
|--------|--------|
| 16 critical decisions documented dengan rationale | OK |
| Tech stack fully specified (Flutter, Riverpod, Drift, ML Kit) | OK |
| Integration patterns defined (repository, provider hierarchy) | OK |
| Performance considerations addressed (indexes, on-device, offline) | OK |
| Versions deferred ke pub.dev verification (acceptable for solo dev pre-coding) | Note |
| Pattern coverage (naming, structure, format, communication, process) | Comprehensive |
| Examples (good + anti-pattern) provided | Concrete |
| Enforcement (lint, ADR, code review) defined | Clear |
| Complete directory tree dengan file specifics | Complete |
| Component boundaries dan layer rules | Documented |
| Integration points dan data flows | Mapped |
| Requirements to structure mapping | Complete |
| External integrations location | Specified |

### Gap Analysis Results

#### Critical Gaps

**None identified.** Architecture cukup komplit untuk mulai Sprint 1.

#### Important Gaps (Non-blocking)

1. **Sentry crash reporting deferred ke Phase 2** — saat ini tanpa crash reporting otomatis. Mitigation: Irvine sebagai solo user bisa report manual; implementasi Sentry saat Phase 2 sebelum opening ke sharers.

2. **Specific aggregation SQL queries belum tertulis** — schema sudah ada tapi query SQL spesifik (e.g., "monthly total by category dengan date range") akan ditulis saat Sprint 3 (Reporting). Acceptable karena query simple dan Drift query builder type-safe.

3. **AnalyticsService stub absent** — bila Phase 2 sharing, Vinely mungkin perlu PII-scrubbed analytics. Tidak block MVP. Add saat Phase 2.

4. **Phase 2 sync conflict resolution detail** — saat ini "last-write-wins dengan logical timestamp" sebagai placeholder. Akan didetailkan saat Phase 2 architecture review.

5. **ADR template belum ditulis** — folder `docs/adr/` ada di structure, tapi template ADR (`0000-template.md`) perlu dibuat saat Sprint 1.

#### Nice-to-Have Gaps (Optional)

- Storybook-style component preview screen untuk dev (Flutter `widgetbook` package)
- E2E test setup dengan `integration_test` package (Phase 2 sebelum public release)
- Pre-commit hooks untuk auto-lint
- Performance profiling harness untuk benchmark NFR-PER-* di CI
- Material You dynamic color experiment di Phase 2

### Validation Issues Addressed

**No critical issues** ditemukan yang perlu resolusi sebelum mulai coding.

**Minor improvements made selama drafting:**
- Tambah `transaction` sebagai feature folder (cross-feature CRUD foundation)
- Eksplisit catat `lib/core/` pure Dart constraint
- Tambah seed data folder (`lib/data/database/seeds/`) untuk default categories & wallets

### Architecture Completeness Checklist

**Requirements Analysis**

- [x] Project context thoroughly analyzed
- [x] Scale and complexity assessed (MEDIUM-LOW MVP, MEDIUM Phase 2)
- [x] Technical constraints identified (Android-only, solo dev, <Rp 100K op cost)
- [x] Cross-cutting concerns mapped (10 concerns)

**Architectural Decisions**

- [x] Critical decisions documented (16 decisions dengan rationale)
- [x] Technology stack fully specified (Flutter + Riverpod + Drift + ML Kit + go_router)
- [x] Integration patterns defined (repository, provider hierarchy, layer boundaries)
- [x] Performance considerations addressed (indexes, on-device OCR, offline-first, lazy load)

**Implementation Patterns**

- [x] Naming conventions established (DB snake_case, Dart camelCase, file convention)
- [x] Structure patterns defined (feature-first + layered, boundary rules)
- [x] Communication patterns specified (Riverpod hierarchy, event naming, no global event bus)
- [x] Process patterns documented (Result<T,E>, AsyncValue, Logger, validation timing)

**Project Structure**

- [x] Complete directory structure defined (full tree dengan all subfolders)
- [x] Component boundaries established (4 layers + feature encapsulation rules)
- [x] Integration points mapped (UI to Notifier to Repo to DAO to Drift, external integrations table)
- [x] Requirements to structure mapping complete (8 FR clusters + cross-cutting concerns)

### Architecture Readiness Assessment

**Overall Status:** **READY FOR IMPLEMENTATION**

All 16 checklist items checked. No critical gaps. Important gaps documented dengan mitigation plans (deferred ke Phase 2 atau ditulis saat sprint terkait).

**Confidence Level:** **HIGH**

Justified by:
- Tech stack proven dan well-supported
- Requirements 100% mapped ke arsitektur
- Patterns konsisten dan testable
- Structure detail enough untuk dev mulai Sprint 1
- Solo dev considerations terjaga (minimal dependency, manageable scope)

**Key Strengths:**

1. **Local-first dengan repository abstraction** — Phase 2 sync bisa di-plug tanpa rewrite massive
2. **Privacy-by-design** — encryption, no PII analytics, just-in-time permissions sejak MVP
3. **Vertical slice features** — easy untuk solo dev navigate dan test per feature
4. **Tone-protected error handling** — AppError.userMessage memastikan no-guilt UX
5. **Proven tech stack** — Flutter + Riverpod + Drift = mature, well-documented
6. **Test-friendly architecture** — pure Dart core + DI via Riverpod = testable in-memory

**Areas for Future Enhancement:**

1. **Phase 2 sync architecture** — detailed conflict resolution algorithm (CRDT-ish vs LWW)
2. **Cloud provider final choice** — Supabase vs Firebase vs custom
3. **Phase 3 multi-user backend** — auth strategy, real-time sync, role-based access
4. **iOS port** (bila pernah dilakukan) — handle platform gap
5. **Web companion** — Flutter Web vs separate Next.js trade-off
6. **AI insights** — local rule-based vs cloud LLM (Phase 2)

### Implementation Handoff

**AI Agent Guidelines:**

Untuk Irvine (atau AI agent yang membantu coding seperti Claude/Cursor/Copilot):

1. **Follow architectural decisions exactly** as documented in this file
2. **Use implementation patterns consistently** — Result<T,E>, AsyncValue, Theme.of()
3. **Respect layer boundaries** — domain pure Dart, presentation imports domain (not data direct)
4. **Place feature code di `lib/features/<name>/`** — never split lintas folder
5. **PII never di logs** — gunakan Logger wrapper
6. **Tone-protected microcopy** — AppError.userMessage harus no-guilt
7. **Refer ADR untuk decisions yang berubah** — `docs/adr/`

**First Implementation Priority — Sprint 1:**

Story #1: **"Project Setup"** (dari Step 3 — Starter)

```bash
flutter create vinely \
  --org com.irvine \
  --platforms android \
  --description "Vinely - personal finance tracker"
```

Story #2: **"Theme & Token Setup"** — implement `lib/app/theme/` dengan sage primary, terracotta secondary, Plus Jakarta Sans.

Story #3: **"Database Schema & Migration"** — implement Drift schema dengan tables dari Decision 1, setup encryption dengan SQLCipher.

Story #4: **"Wallet Management Foundation"** — Wallet entity, repository, DAO, basic CRUD via Riverpod, wallet list screen.

(Sprints 2-5 ada di "Decision Impact Analysis" Step 4.)
