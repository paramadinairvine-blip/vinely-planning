---
project_name: 'Vinely'
project_codename: 'Money_Manager'
user_name: 'Irvine'
date: '2026-05-10'
sections_completed: ['discovery', 'tech_stack', 'mandatory_rules', 'naming', 'organization', 'patterns', 'tone', 'security', 'testing', 'workflow', 'indonesia', 'anti_patterns', 'complete']
status: 'complete'
optimized_for_llm: true
input_documents:
  - _bmad-output/planning-artifacts/prd.md
  - _bmad-output/planning-artifacts/ux-design-specification.md
  - _bmad-output/planning-artifacts/architecture.md
  - _bmad-output/planning-artifacts/product-brief.md
---

# Project Context for AI Agents — Vinely

**Project codename:** Money_Manager
**App name:** Vinely
**Author:** Irvine (solo developer)
**Type:** Personal-first finance tracker, Android-only MVP

This file is **persistent context** untuk AI agent (Claude, Cursor, Copilot, dll.) yang membantu coding Vinely. Fokus: rules yang **tidak obvious** dari dokumentasi Flutter biasa.

---

## Technology Stack

**Core:**
- Flutter (latest stable channel) + Dart (latest stable)
- Material 3 (`useMaterial3: true`)
- Min Android: API 24 (Android 7.0)
- Target Android: latest stable

**State & Routing:**
- `flutter_riverpod` + `riverpod_annotation` + `riverpod_generator` + `riverpod_lint`
- `go_router` (declarative routing dengan ShellRoute untuk bottom nav)

**Database & Persistence:**
- `drift` + `drift_dev` + `sqlite3_flutter_libs` + `sqlcipher_flutter_libs`
- Database encrypted dengan AES-256 via SQLCipher
- Encryption key derived dari user PIN via PBKDF2

**OCR & Camera:**
- `google_mlkit_text_recognition` (on-device, free, primary)
- `image_picker` + `camera`

**System Integration:**
- `permission_handler` (just-in-time permissions)
- `local_auth` (biometric + PIN fallback)
- `flutter_local_notifications` (no FCM di MVP)

**UI & I18n:**
- `google_fonts` (Plus Jakarta Sans loaded dynamically)
- `flutter_animate` (composable animations)
- `intl` (locale `id_ID`, currency, dates)

**Data Utilities:**
- `csv` (FR38 export)
- `archive` (encrypted backup compression)

**Dev Tools:**
- `build_runner` (codegen Drift + Riverpod)
- `flutter_lints` + `riverpod_lint`
- `mockito` (testing)

**Versions:** verify via `pub.dev` saat coding mulai. JANGAN pin version di doc ini — biarkan `flutter pub upgrade` resolve compatible versions.

---

## Mandatory Rules — Always / Never

### ALWAYS

1. **ALWAYS** pakai `Theme.of(context)` untuk warna, tipografi, spacing — TIDAK PERNAH hardcode `Color(0xFF...)`, `EdgeInsets.all(16)`, atau `TextStyle(fontSize: 14)`.
2. **ALWAYS** akses spacing via `VinelyTokens.spacing.lg` (custom theme extension).
3. **ALWAYS** wrap interactive widget dengan `Semantics(label: ...)` bila label tidak obvious dari child.
4. **ALWAYS** pakai `AsyncValue<T>` (Riverpod) untuk async state — JANGAN buat manual `bool isLoading; String? errorMessage;`.
5. **ALWAYS** return `Result<T, AppError>` untuk operasi yang bisa fail predictably (parse, validate, OCR, storage I/O).
6. **ALWAYS** simpan amount sebagai `int` (cents/satuan terkecil) — JANGAN double/float.
7. **ALWAYS** simpan timestamp sebagai `int` unix ms UTC + IANA timezone string — JANGAN ISO string.
8. **ALWAYS** pakai `Logger` wrapper untuk logging — JANGAN `print()` atau `debugPrint()`.
9. **ALWAYS** baca FRs dari PRD (`prd.md`) sebelum implement feature baru — pastikan sesuai scope.
10. **ALWAYS** ikuti naming: `snake_case` untuk DB, `camelCase` untuk Dart, `_prefix` untuk private.

### NEVER

1. **NEVER** pakai `print()` atau `debugPrint()` untuk apapun — pakai `Logger`.
2. **NEVER** simpan PII (nominal, wallet name, merchant) di crash logs atau analytics events.
3. **NEVER** kirim data finansial ke pihak ketiga tanpa consent eksplisit user.
4. **NEVER** hardcode color/size/spacing di luar theme tokens.
5. **NEVER** pakai red color untuk expense biasa atau over-budget alert — gunakan neutral tone (charcoal) atau soft amber. Red hanya untuk error critical sistem.
6. **NEVER** tampilkan microcopy guilt-trip ("Wah, boros!", "Anda gagal!") — selalu informational/supportive.
7. **NEVER** pakai exclamation mark di success message ("Sukses!", "Berhasil!").
8. **NEVER** request multiple permissions all-at-once di onboarding — pakai just-in-time pattern.
9. **NEVER** put business logic di Widget — pindahkan ke Notifier atau service.
10. **NEVER** import dari `data/` di domain layer — domain HARUS pure Dart, no Flutter, no infrastructure.
11. **NEVER** force user signup/login di MVP — local-first, no auth server.
12. **NEVER** `throw` untuk predictable failure — return `Failure(AppError)`.

---

## Naming Conventions

### Dart Code

```dart
// Files: lower_snake_case.dart
wallet_repository.dart, capture_screen.dart, money.dart

// Classes: UpperCamelCase
class WalletRepository {}
class CaptureScreen extends ConsumerWidget {}

// Functions/methods: lowerCamelCase, verb-first
void saveTransaction(Transaction tx) {}
Money parseAmount(String input) {}

// Variables: lowerCamelCase, noun
final walletId = 1;
final selectedCategory = Category.makanMinum;

// Private: _underscorePrefix
int _validatePin(String input) => ...;

// Constants: lowerCamelCase + const
const maxPinAttempts = 3;
```

### Database (SQLite via Drift)

```sql
-- Tables: snake_case, plural
transactions, wallets, transaction_tags

-- Columns: snake_case
wallet_id, occurred_at, is_uncategorized

-- Foreign keys: <entity>_id
wallet_id REFERENCES wallets(id)

-- Booleans: is_<adj> as INTEGER 0/1
is_active, is_uncategorized

-- Timestamps: <verb>_at as unix ms UTC
created_at, updated_at, occurred_at

-- Indexes: idx_<table>_<columns>
idx_tx_occurred_at, idx_tx_wallet_date
```

### Riverpod Providers

```dart
// Provider function: lowerCamelCase
@riverpod
Future<List<Wallet>> walletList(WalletListRef ref) => ...;

// Notifier: UpperCamelCase + Notifier suffix
@riverpod
class CaptureFormNotifier extends _$CaptureFormNotifier {}

// File: <feature>_providers.dart
wallet_providers.dart, dashboard_providers.dart
```

### File Patterns by Type

| Type | Pattern |
|------|---------|
| Screen | `<feature>_screen.dart` |
| Widget (page-level) | `<feature>_<role>.dart` (e.g., `home_dashboard.dart`) |
| Provider | `<feature>_providers.dart` |
| Repository | `<entity>_repository.dart` |
| Service | `<role>_service.dart` |
| Model/Entity | `<entity>.dart` (singular) |
| DAO | `<entity>_dao.dart` |
| Test | mirror src + `_test.dart` |

---

## File Organization

**Feature-first vertical slices** dengan layered architecture per feature:

```
lib/
├── main.dart
├── app/                    # Routing, theme, root widgets (NO business logic)
│   ├── app.dart
│   ├── router.dart
│   └── theme/
├── features/               # Vertical slices, feature-encapsulated
│   ├── onboarding/
│   ├── capture/
│   ├── wallet/
│   ├── transaction/
│   ├── category/
│   ├── dashboard/
│   ├── reporting/
│   ├── backup/
│   ├── notifications/
│   ├── settings/
│   └── lock/
│       ├── data/           # Concrete impl, DAOs, external sources
│       ├── domain/         # Pure Dart: entities, value objects, abstract repos
│       └── presentation/   # Flutter: screens, widgets, providers
├── shared/                 # Reusable across at least 2 features
│   ├── widgets/
│   ├── components/         # Signature components (capture_textbox, dll.)
│   └── extensions/
├── data/                   # Cross-feature infrastructure
│   ├── database/           # Drift database, tables, DAOs, migrations
│   └── encryption/         # SQLCipher key mgmt
├── core/                   # PURE DART - zero Flutter imports
│   ├── result.dart         # Result<T, AppError> sealed class
│   ├── errors/             # AppError hierarchy
│   ├── logger.dart
│   ├── value_objects/      # Money, Period, Percentage
│   └── time/               # Timezone & date utilities
└── platform/               # Android-specific wrappers
    ├── permissions.dart
    ├── biometric.dart
    └── notifications.dart

test/                       # Mirror lib/ structure
├── features/, shared/, data/, core/
└── helpers/                # Test fixtures, mocks
```

### Folder Rules

- **`lib/core/` MUST have zero Flutter dependencies** — pure Dart untuk testability.
- **`lib/features/<name>/` is encapsulated** — fitur lain TIDAK akses internal feature langsung; communicate via shared repository providers.
- **`lib/shared/`** hanya untuk widget yang dipakai minimal 2 features.
- **Test mirror lib/ structure** — easy navigation.
- **Each feature has barrel file** (`<feature>.dart`) yang export public API.

---

## Patterns & Idioms

### Result<T, AppError> Pattern

```dart
// In lib/core/result.dart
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

// Usage in repository
Future<Result<Transaction>> save(Transaction tx) async {
  try {
    final saved = await _dao.insert(_toRow(tx));
    return Success(saved);
  } catch (e, st) {
    Logger.error('Save failed', error: e, stack: st, feature: 'transaction');
    return Failure(StorageError.writeFailed(e.toString()));
  }
}

// Usage at call site
final result = await ref.read(walletRepositoryProvider).save(wallet);
switch (result) {
  case Success(value: final wallet):
    // happy path
  case Failure(error: final error):
    showSnackBar(error.userMessage); // tone-protected!
}
```

### AsyncValue Pattern (Riverpod)

```dart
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

// Widget usage
final wallets = ref.watch(walletListProvider);
return wallets.when(
  data: (list) => ListView(...),
  loading: () => SkeletonLoader(),
  error: (e, _) => ErrorView(e.toString()),
);
```

### Money Value Object

```dart
// lib/core/value_objects/money.dart - pure Dart, no Flutter
class Money {
  final int amountCents;
  final String currencyCode;

  const Money(this.amountCents, [this.currencyCode = 'IDR']);

  factory Money.idr(int rupiah) => Money(rupiah, 'IDR');

  String formatted({bool casual = false}) {
    if (casual) {
      // 25.000 -> "25rb", 1.500.000 -> "1,5jt"
      // ...
    }
    // 25000 -> "Rp 25.000"
    return 'Rp ${_formatThousand(amountCents)}';
  }

  Money operator +(Money other) {
    assert(currencyCode == other.currencyCode);
    return Money(amountCents + other.amountCents, currencyCode);
  }
}
```

### DateTime Storage

```dart
// Storage: int unix ms UTC + IANA timezone string
final tx = Transaction(
  occurredAt: DateTime.now().millisecondsSinceEpoch,
  timezone: 'Asia/Jakarta',
  // ...
);

// Display: convert ke timezone user via intl
final display = DateFormat('dd MMM yyyy, HH:mm', 'id_ID')
    .format(DateTime.fromMillisecondsSinceEpoch(tx.occurredAt));
// Output: "10 Mei 2026, 14:30"
```

### Logger

```dart
// lib/core/logger.dart
import 'dart:developer' as dev;
import 'package:flutter/foundation.dart';

class Logger {
  static void debug(String message, {String? feature}) {
    if (kReleaseMode) return; // strip di production
    dev.log(message, name: feature ?? 'vinely');
  }

  static void error(String message, {Object? error, StackTrace? stack, String? feature}) {
    dev.log(message, name: feature ?? 'vinely', error: error, stackTrace: stack);
    // Phase 2: also send ke Sentry (PII-scrubbed)
  }
}

// USAGE - never print() or debugPrint()
Logger.debug('Capture parsed', feature: 'capture');
Logger.error('OCR failed', error: e, stack: st, feature: 'ocr');
```

---

## Tone & Microcopy Rules

Vinely's UX philosophy: **calm, sadar, no-guilt, Indonesia hangat.**

### ALWAYS in Microcopy

- Pakai bahasa Indonesia natural (seperti chat sama teman dekat)
- Pakai "kamu" atau no pronoun (jangan "Anda" formal, jangan "lu" gaul)
- Pendek > panjang (1 baris cukup, 2 baris max)
- Informasional ("Kategori X naik 32%") bukan menggurui ("Anda harus...")
- Supportive saat user gagal/lupa ("Mau bantu rekonsiliasi?" bukan "Anda lupa!")

### NEVER in Microcopy

- Exclamation marks untuk celebration ("Sukses!", "Berhasil!")
- Red color untuk overspending alert
- "Please"/"silakan" berlebihan (terasa formal kaku)
- Metaphor lebay ("Mari mulai petualangan finansial!")
- Guilt-trip ("Wah, boros banget!", "Hati-hati!")
- Generic English/translation kaku ("Welcome back!")
- Konfetti atau gimmick celebration setelah save transaksi

### Microcopy Examples

| Konteks | Gunakan | Hindari |
|---------|---------|---------|
| Save success | "Tersimpan." | "Sukses!" |
| Empty home | "Mulai catat hari ini." | "No transactions yet" |
| Welcome | "Halo, Irvine." | "Welcome back!" |
| Error save | "Gagal simpan. Coba lagi?" | "ERROR: failed!" |
| Budget warning | "Kategori Makan sudah 80%." | "WARNING: BUDGET!" |
| Confirm delete | "Hapus transaksi?" | "Are you sure you want to permanently delete?" |
| Loading OCR | "Lagi proses struk..." | "Loading..." |
| Gap detection | "Ada 5 hari belum tercatat. Mau bantu rekonsiliasi?" | "You missed 5 days!" |
| Streak putus | "Mulai lagi dari hari ini." | "You lost your streak!" |

---

## Security & Privacy Rules

1. **Database HARUS encrypted** dengan SQLCipher AES-256 dari awal — JANGAN tunda.
2. **Encryption key derived dari PIN via PBKDF2** — JANGAN simpan plaintext anywhere.
3. **PII-free analytics** — events boleh ada (`transaction_added`), tapi **tanpa konten** (no amount, no wallet name, no merchant).
4. **Crash logs di-scrub** dari nominal/wallet/merchant sebelum dikirim ke Sentry.
5. **Permissions just-in-time** — minta saat fitur dipakai, bukan all-at-once di onboarding.
6. **Backup ke Google Drive user-owned** — encrypted sebelum upload, no centralized server.
7. **NO third-party SDK akses transaction data** — whitelist hanya crash reporting (PII-scrubbed).
8. **Privacy Policy** harus eksplisit: data milik user, no jual, no AI training tanpa consent.

---

## Testing Rules

### Coverage Targets

- **Capture parser** (NL parsing): minimal 80% coverage (critical correctness)
- **Kategorisasi logic**: minimal 80%
- **Money calculations** (aggregation, budget): minimal 80%
- **Other** (UI widgets, repositories): minimal 50% baseline

### Test Patterns

```dart
// Test mirror lib/ structure
// lib/features/capture/data/nl_parser.dart
// test/features/capture/data/nl_parser_test.dart

// Use ProviderContainer untuk Riverpod tests
test('walletList emits saved wallet after add', () async {
  final container = ProviderContainer(
    overrides: [
      walletRepositoryProvider.overrideWithValue(MockWalletRepository()),
    ],
  );
  // ...
});

// In-memory database untuk Drift tests
test('TransactionDao inserts and retrieves', () async {
  final db = await openTestDatabase(); // helpers/test_database.dart
  // ...
  await db.close();
});
```

### Anti-Patterns Testing

- Test internal implementation — test public API instead
- Mock everything — prefer real in-memory DB untuk integration test
- `expect(actual, true)` — gunakan matcher specific (`isTrue`, `equals`, dll.)
- Test tanpa assertion — every test harus punya `expect()`

---

## Development Workflow Rules

### Code Generation (build_runner)

```bash
# One-shot
dart run build_runner build --delete-conflicting-outputs

# Watch mode (saat dev aktif)
dart run build_runner watch
```

- Generated `*.g.dart` files **DI-COMMIT** ke git (Flutter convention).
- Setelah edit `@riverpod` annotation atau Drift schema → run codegen.

### Linting

`analysis_options.yaml` enforce:
- `flutter_lints` (default Flutter)
- `riverpod_lint` (Riverpod-specific)
- Custom: `prefer_relative_imports`, `avoid_print`

Run before commit:
```bash
flutter analyze
```

### Git Workflow

- Branch naming: `feature/<short-desc>` atau `fix/<short-desc>` atau `chore/<task>`
- Commit message: imperative mood, 50 char max title, body untuk why bila perlu
- ADR untuk architectural decisions di `docs/adr/<NNNN>-<title>.md`

---

## Indonesia Context

### Locale & Currency

- Default locale: `id_ID`
- Default currency: `IDR`
- Date format: `dd MMM yyyy` (e.g., "10 Mei 2026")
- Currency format: `Rp 25.000` (dot thousand separator, no decimal untuk IDR)
- Casual format: `25rb`, `1,5jt` untuk casual context

### Default Wallets (Onboarding)

Pre-loaded di wallet wizard (FR2):
- Cash (tunai)
- BCA, BRI, Mandiri, BNI (top 4 banks Indonesia)
- GoPay, OVO, DANA, ShopeePay (top 4 e-wallets)
- Kartu Kredit (generic, user input bank)

### Default Categories

Pre-loaded (FR22):
- Makan & Minum
- Transportasi
- Belanja
- Tagihan (Rumah)
- Hiburan
- Kesehatan
- Pendidikan
- Keluarga
- Lainnya

### Indonesia-Specific Phase 2 Features

- Zakat tracker (kalkulator otomatis 2.5% dari nisab)
- Kondangan & amplop tracker
- THR planner (Jan-Mar untuk ART/asisten)
- Sensitivity slider untuk notif level

---

## Common Anti-Patterns to Avoid

```dart
// BAD: Hardcoded color/size
Container(color: Color(0xFF5F7A61), padding: EdgeInsets.all(16));
// GOOD: Theme tokens
Container(
  color: Theme.of(context).colorScheme.primary,
  padding: EdgeInsets.all(VinelyTokens.spacing.lg),
);

// BAD: Manual loading flag
class State { bool isLoading; List<X>? data; String? error; }
// GOOD: AsyncValue
AsyncValue<List<X>>

// BAD: Throw for predictable failure
Future<Transaction> parse(String input) async {
  if (!valid(input)) throw ParseError();
}
// GOOD: Result<T>
Future<Result<Transaction>> parse(String input) async {
  if (!valid(input)) return Failure(ParseError(...));
  return Success(transaction);
}

// BAD: PII in logs
debugPrint('Saved: ${tx.amount} at ${tx.wallet}');
// GOOD: Logger without PII
Logger.debug('Transaction saved', feature: 'transaction');

// BAD: print() anywhere
print('Hello');
// GOOD: Logger
Logger.debug('Hello');

// BAD: Business logic in widget
Widget build(context) {
  final total = txs.fold(0, (s, t) => s + t.amount);
  return Text('Total: $total');
}
// GOOD: Provider for derived state
final total = ref.watch(monthlyTotalProvider);
return Text('Total: ${total.formatted()}');

// BAD: Red for expense
Text('Rp -25.000', style: TextStyle(color: Colors.red));
// GOOD: Charcoal/neutral
Text('-Rp 25.000', style: theme.textTheme.bodyLarge);

// BAD: Exclamation success
showSnackBar('Sukses! Transaksi tersimpan!');
// GOOD: Subtle, calm
showSnackBar('Tersimpan.');

// BAD: All-at-once permissions
requestPermissions([camera, notification, sms]);
// GOOD: Just-in-time when feature triggered
onCameraButtonTap() async {
  if (!await hasCameraPermission()) {
    await showRationaleDialog();
    final granted = await requestCameraPermission();
    if (!granted) return showEmptyState();
  }
  openCamera();
}

// BAD: Domain depends on data
// in lib/features/wallet/domain/wallet.dart
import '../data/wallet_repository_impl.dart'; // FORBIDDEN!
// GOOD: Domain has abstract interface only
// in lib/features/wallet/domain/wallet_repository.dart
abstract class WalletRepository { ... }
```

---

## When in Doubt

1. **Check PRD** (`prd.md`) untuk capability scope
2. **Check UX spec** (`ux-design-specification.md`) untuk tone/visual decisions
3. **Check architecture** (`architecture.md`) untuk technical decisions
4. **Check ADR** (`docs/adr/`) untuk spesifik decisions
5. **Check this file** untuk implementation rules
6. **Refer 5 Design Principles**:
   1. Friksi-Nol Selalu Menang
   2. No Guilt, Ever
   3. Show, Don't Tell
   4. Indonesia by Default
   5. Quiet by Default, Loud When Needed

If bertentangan: **PRD/UX/Architecture > Project Context > General Best Practice**.

---

## Usage Guidelines

**For AI Agents (Claude, Cursor, Copilot, dll.):**
- Read this file **before** implementing any code
- Follow ALL rules exactly as documented
- When in doubt, prefer the more restrictive option (e.g., more privacy, less friction)
- Update this file via PR bila pattern baru muncul yang valid project-wide

**For Irvine (human maintainer):**
- Keep this file lean — focus pada agent needs, bukan tutorial Flutter
- Update saat tech stack berubah (e.g., upgrade Flutter major version)
- Review setelah Sprint major (Sprint 4-5 MVP done) untuk hapus rules yang sudah obvious
- Bila ada decision baru yang significant → tulis ADR di `docs/adr/` lalu rangkum di sini

**File reference precedence (saat conflict):**
1. PRD (`prd.md`) — capability scope authoritative
2. UX Spec (`ux-design-specification.md`) — tone/visual authoritative
3. Architecture (`architecture.md`) — technical decisions authoritative
4. ADR (`docs/adr/`) — specific decisions yang override umum
5. **This file** — implementation rules
6. General Flutter/Dart best practice

---

**Last updated:** 2026-05-10
**Status:** Complete — ready for AI agent consumption
