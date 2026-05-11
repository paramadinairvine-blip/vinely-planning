---
stepsCompleted: ['step-01-validate-prerequisites', 'step-02-design-epics', 'step-03-create-stories', 'step-04-final-validation']
workflowComplete: true
status: 'complete'
completedAt: '2026-05-10'
totalEpics: 12
mvpEpics: 8
totalStories: 41
mvpStories: 41
frCoverage: '50/50 (100%)'
inputDocuments:
  - _bmad-output/planning-artifacts/prd.md
  - _bmad-output/planning-artifacts/architecture.md
  - _bmad-output/planning-artifacts/ux-design-specification.md
  - _bmad-output/project-context.md
project_name: 'Vinely'
---

# Vinely - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for **Vinely** (project codename: Money_Manager), decomposing the requirements from the PRD, UX Design Specification, and Architecture into implementable stories.

**Context:**
- Personal-first finance tracker untuk Irvine, Android-only MVP
- Tech stack: Flutter + Riverpod + Drift (encrypted SQLite) + Google ML Kit
- 5 Design Principles: Friksi-Nol, No-Guilt, Show Don't Tell, Indonesia-Default, Quiet by Default
- Solo developer (Irvine), incremental delivery via 5-sprint MVP plan

## Requirements Inventory

### Functional Requirements

#### Cluster: Onboarding & Setup

- **FR1** [MVP]: User dapat memulai pakai aplikasi tanpa registrasi, login, atau email
- **FR2** [MVP]: User dapat menyiapkan wallet awal dari list default Indonesia (Cash, BCA, BRI, Mandiri, BNI, GoPay, OVO, DANA, ShopeePay, kartu kredit) lewat wallet wizard
- **FR3** [MVP]: User dapat mengaktifkan PIN atau biometric lock untuk membuka aplikasi
- **FR4** [MVP]: User dapat skip wallet wizard dan menambah wallet kapan saja kemudian
- **FR5** [MVP]: User dapat mengisi saldo awal tiap wallet saat onboarding

#### Cluster: Transaction Capture

- **FR6** [MVP]: User dapat menambah transaksi melalui input teks yang di-parse aplikasi (contoh: `kopi 25rb`)
- **FR7** [MVP]: User dapat menambah transaksi melalui foto struk yang otomatis diekstrak menjadi jumlah, tanggal, merchant, dan kategori
- **FR8** [MVP]: User dapat mengupload beberapa foto struk sekaligus untuk diproses bulk
- **FR9** [MVP]: User dapat menambah transaksi sebagai lump-sum entry (satu jumlah untuk gabungan banyak pembelian, dengan opsi manual split kategori)
- **FR10** [MVP]: User dapat melihat dan mengkonfirmasi/edit hasil parsing sebelum transaksi disimpan
- **FR11** [MVP]: Aplikasi dapat memunculkan suggestion kategori dan wallet berdasarkan pola transaksi sebelumnya
- **FR12** [MVP]: User dapat mengedit dan menghapus transaksi yang sudah tercatat
- **FR13** [MVP]: User dapat menambah catatan tekstual pada setiap transaksi (opsional)
- **FR14** [P2]: User dapat menambah transaksi melalui input voice
- **FR15** [P2]: Aplikasi dapat membaca notifikasi e-wallet (Android only, opt-in) dan menyarankan transaksi untuk dikonfirmasi user
- **FR16** [P2]: Aplikasi dapat membaca SMS bank (Android, opt-in) dan menyarankan transaksi untuk dikonfirmasi user

#### Cluster: Wallet Management

- **FR17** [MVP]: User dapat melihat saldo current setiap wallet
- **FR18** [MVP]: User dapat menambah, mengedit, dan menghapus wallet
- **FR19** [MVP]: User dapat melakukan transfer antar wallet yang tidak dihitung sebagai pengeluaran atau pemasukan
- **FR20** [MVP]: User dapat menandai wallet sebagai wallet liability (kartu kredit) dengan limit kredit yang ditrack terpisah dari saldo
- **FR21** [P2]: Aplikasi dapat mendeteksi potensi duplicate transaction dan menampilkan peringatan untuk user resolve

#### Cluster: Categorization

- **FR22** [MVP]: User dapat menggunakan kategori default Indonesia (Makan & Minum, Transportasi, Belanja, Tagihan, Hiburan, Kesehatan, Pendidikan, dll.)
- **FR23** [MVP]: User dapat membuat, mengedit, dan menghapus kategori custom
- **FR24** [MVP]: User dapat menambah tag bebas pada transaksi untuk grouping lintas kategori
- **FR25** [MVP]: User dapat menetapkan kategori default yang berbeda per wallet

#### Cluster: Dashboard & Net Worth

- **FR26** [MVP]: User dapat melihat total kekayaan bersih (sum aset minus sum liability) di home dashboard
- **FR27** [MVP]: User dapat melihat breakdown saldo per wallet
- **FR28** [MVP]: User dapat melihat total pengeluaran bulan berjalan
- **FR29** [MVP]: User dapat melihat top 5 kategori pengeluaran bulan berjalan
- **FR30** [MVP]: User dapat melihat estimasi sisa saldo yang bisa dipakai sampai income berikutnya
- **FR31** [P2]: User dapat melihat forecast saldo akhir bulan berdasarkan pola pengeluaran

#### Cluster: Reporting & Insight

- **FR32** [MVP]: Aplikasi dapat menggenerate laporan bulanan otomatis dengan total pemasukan, pengeluaran, sisa, top 5 kategori, dan perbandingan dengan bulan sebelumnya
- **FR33** [MVP]: User dapat drill-down dari kategori atau wallet ke daftar transaksi individual
- **FR34** [MVP]: User dapat memfilter transaksi by date range, wallet, kategori, atau tag
- **FR35** [P2]: User dapat melihat insight bulanan otomatis (pattern detection)
- **FR36** [P2]: User dapat menetapkan goal nabung dan melihat progress-nya

#### Cluster: Data Management & Privacy

- **FR37** [MVP]: Data transaksi disimpan di local storage device dengan enkripsi at-rest
- **FR38** [MVP, nice-to-have]: User dapat melakukan export data ke format CSV
- **FR39** [MVP, nice-to-have]: User dapat melakukan backup encrypted ke cloud storage milik user (Google Drive)
- **FR40** [MVP]: User dapat menghapus seluruh data aplikasi (delete-my-data, sesuai UU PDP)
- **FR41** [P2]: User dapat sync data antar device via cloud sync yang opt-in
- **FR42** [MVP]: Aplikasi tidak mengirim data finansial ke pihak ketiga tanpa consent eksplisit user

#### Cluster: Notifications & Reminders

- **FR43** [MVP]: User dapat menerima daily reminder untuk catat transaksi
- **FR44** [MVP]: User dapat menerima weekly summary notification
- **FR45** [P2]: User dapat menerima budget alert saat kategori mendekati atau melampaui budget
- **FR46** [MVP]: Aplikasi menghormati quiet hours (default 22:00-07:00) dan frequency cap
- **FR47** [MVP]: User dapat enable/disable seluruh notifikasi atau per-jenis

#### Cluster: Sharing & Multi-User (Phase 3)

- **FR48** [P3]: User dapat invite user lain untuk shared wallet
- **FR49** [P3]: Multiple users dapat melakukan transaksi pada shared wallet, dengan log siapa input apa
- **FR50** [P3]: User dapat memberi role-based permission per shared wallet

### NonFunctional Requirements

#### Performance

- **NFR-PER-1**: Cold start aplikasi <2 detik di Android mid-range
- **NFR-PER-2**: Warm start aplikasi <500ms
- **NFR-PER-3**: Capture transaksi via text NL: input → save end-to-end <5 detik
- **NFR-PER-4**: Capture transaksi via foto struk: foto → confirm screen <10 detik
- **NFR-PER-5**: Bulk OCR (5 foto): batch processing <30 detik total
- **NFR-PER-6**: Dashboard render <1 detik untuk dataset 1000+ transaksi
- **NFR-PER-7**: Local DB query response <100ms untuk operasi umum
- **NFR-PER-8**: Laporan bulanan generation <2 detik untuk 1 bulan data
- **NFR-PER-9**: Sync delay (Phase 2) <5 detik di kondisi 4G/WiFi normal
- **NFR-PER-10**: Offline-first — 100% MVP features functional tanpa network

#### Security

- **NFR-SEC-1**: Data finansial dienkripsi at-rest dengan AES-256 (SQLCipher)
- **NFR-SEC-2**: Data dalam transit (Phase 2 sync) menggunakan TLS 1.3
- **NFR-SEC-3**: Akses ke aplikasi dilindungi oleh PIN atau biometric authentication
- **NFR-SEC-4**: Aplikasi tidak menyimpan kredensial banking, kartu kredit number, atau CVV
- **NFR-SEC-5**: Backup ke Google Drive terenkripsi end-to-end sebelum upload
- **NFR-SEC-6**: Tidak ada SDK pihak ketiga yang memiliki akses ke transaction data
- **NFR-SEC-7**: Crash logs di-scrub dari nominal, wallet name, dan merchant
- **NFR-SEC-8**: Phase 2 cloud sync auth menggunakan refresh token rotation

#### Privacy

- **NFR-PRI-1**: Tidak ada data finansial dikirim ke pihak ketiga tanpa consent eksplisit
- **NFR-PRI-2**: Analytics events tidak mengandung PII atau financial data
- **NFR-PRI-3**: User dapat menghapus seluruh data lokal dan cloud dalam ≤24 jam
- **NFR-PRI-4**: Privacy policy eksplisit menyatakan kepemilikan data oleh user
- **NFR-PRI-5**: Permission sensitif dimintakan just-in-time, bukan all-at-once
- **NFR-PRI-6**: User dapat melihat audit log data yang dikirim ke cloud

#### Reliability

- **NFR-REL-1**: Crash-free session rate ≥99% MVP, target ≥99.5% Phase 2
- **NFR-REL-2**: Tidak ada data loss antara session — write-through pattern
- **NFR-REL-3**: Phase 2 sync menggunakan eventual consistency dengan retry mechanism
- **NFR-REL-4**: Conflict resolution sync bersifat deterministic (last-write-wins)
- **NFR-REL-5**: Backup ke Google Drive berjalan otomatis per minggu + ≥50 transaksi baru
- **NFR-REL-6**: Aplikasi dapat recovery dari corrupted local DB dengan auto-restore

#### Scalability

- **NFR-SCA-1**: Database lokal mendukung ≥10.000 transaksi tanpa degradasi
- **NFR-SCA-2**: Phase 3 shared wallet mendukung ≥5 concurrent users dengan ≤2 detik sync
- **NFR-SCA-3**: Cloud backend dapat scale dari 1 user ke 100 sharers tanpa re-architecture
- **NFR-SCA-4**: Cost operational ≤Rp 100K/bulan solo, ≤Rp 5K/user/bulan saat 100 sharers

#### Accessibility

- **NFR-ACC-1**: Touch target ≥48dp sesuai Material Design
- **NFR-ACC-2**: Text dapat diperbesar mengikuti system font scale Android sampai 200%
- **NFR-ACC-3**: Color contrast ratio minimal 4.5:1 untuk text normal (WCAG AA)
- **NFR-ACC-4**: Screen reader friendly — semantic labels per interactive elements (TalkBack)
- **NFR-ACC-5**: WCAG 2.1 AA compliance untuk web (Phase 2)
- **NFR-ACC-6**: Dukungan dark mode (system-driven default + manual override)

#### Compatibility

- **NFR-COM-1**: Android: API 24 (Android 7.0) minimum
- **NFR-COM-2**: Web (Phase 2): 2 versi terakhir Chrome, Edge, Firefox, Safari
- **NFR-COM-3**: Schema migration database lokal mendukung backward compatibility
- **NFR-COM-4**: Export/Import format CSV stabil antar versi

#### Maintainability

- **NFR-MAI-1**: Codebase dapat di-setup dari nol dalam ≤30 menit dengan README up-to-date
- **NFR-MAI-2**: Coverage unit test untuk capture parser, kategorisasi, budget calc ≥70%
- **NFR-MAI-3**: Build & deploy mobile ke test device <5 menit (CI/CD)
- **NFR-MAI-4**: Architectural decisions terdokumentasi sebagai ADR
- **NFR-MAI-5**: Dependency baru hanya ditambahkan setelah evaluasi tertulis

#### Integration (Phase 2+)

- **NFR-INT-1**: OCR provider abstracted (swap ML Kit ↔ Cloud Vision via config)
- **NFR-INT-2**: Cloud sync provider abstracted (swap Supabase/Firebase/custom)
- **NFR-INT-3**: Notification Listener parser modular per app (GoPay, OVO, DANA, dll.)

### Additional Requirements

Dari Architecture document — technical requirements yang impact epic & story creation:

**Starter Template:**
- **AR-STARTER-1**: Project di-initialize via `flutter create` (custom hand-roll, BUKAN very_good_cli atau Mason brick) — sesuai Decision 3 di Architecture. Story #1 adalah project setup dengan curated 14-package dependency list.

**Database & Encryption:**
- **AR-DB-1**: Drift database schema dengan 6 tables (wallets, categories, tags, transactions, transaction_tags, settings) + 4 indexes
- **AR-DB-2**: SQLCipher AES-256 encryption WAJIB dari migration v1, key derived dari user PIN via PBKDF2
- **AR-DB-3**: Migration system pakai Drift built-in, version-controlled, never remove columns

**State Management:**
- **AR-STATE-1**: Riverpod 3 dengan code generation (`@riverpod` annotation)
- **AR-STATE-2**: Provider hierarchy: Repository (singleton) → Service → Notifier (autoDispose)
- **AR-STATE-3**: AsyncValue untuk async data — bukan manual loading flag

**Routing:**
- **AR-ROUTE-1**: go_router dengan ShellRoute untuk bottom navigation 3 tabs (Home, Laporan, Settings)
- **AR-ROUTE-2**: Lock screen guard sebagai redirect

**Theme:**
- **AR-THEME-1**: Material 3 (`useMaterial3: true`) + custom theming aggressive
- **AR-THEME-2**: Color tokens: sage primary (#5F7A61), terracotta secondary (#C97B5B), warm cream surface
- **AR-THEME-3**: Plus Jakarta Sans typography via google_fonts
- **AR-THEME-4**: Light + Dark mode support dari MVP

**Architecture Layers:**
- **AR-ARCH-1**: Feature-first vertical slices: `lib/features/<name>/{data,domain,presentation}`
- **AR-ARCH-2**: Pure Dart core: `lib/core/` zero Flutter dependencies
- **AR-ARCH-3**: Cross-feature data layer: `lib/data/` (database, encryption)
- **AR-ARCH-4**: Platform integration: `lib/platform/` (permissions, biometric, notif)
- **AR-ARCH-5**: Result<T, AppError> pattern untuk predictable failures

**Distribution:**
- **AR-DIST-1**: Play Store internal testing track untuk MVP, no public listing yet
- **AR-DIST-2**: GitHub Actions CI sederhana — build + test, no auto-deploy MVP

### UX Design Requirements

Dari UX Design Specification — actionable design work items:

#### Theme & Visual Foundation

- **UX-DR1**: Setup VinelyTokens theme extension dengan spacing scale (xs/sm/md/lg/xl/2xl/3xl), shape tokens, motion tokens
- **UX-DR2**: Setup Material 3 ColorScheme (light + dark) dengan sage/terracotta/cream palette
- **UX-DR3**: Setup TextTheme dengan Plus Jakarta Sans 9-level type scale (Display Large/Medium, Headline, Title, Body Large/Medium, Label Large/Medium, Numeric Display)
- **UX-DR4**: Implement consistent shape tokens (cards 12dp, buttons 8dp, sheets 24dp top, dialogs 16dp)
- **UX-DR5**: Implement motion scheme dengan duration tokens (250-300ms standard, 350-400ms capture flow)

#### Signature Components (5)

- **UX-DR6**: Build **Capture Textbox** signature component — Material TextField + custom decoration + suggestion overlay + parser integration
- **UX-DR7**: Build **Wallet Card** signature component — Material Card + custom layout + variants (compact/full/picker)
- **UX-DR8**: Build **Net Worth Hero** signature component — custom Container + animated counter + states (default/updating/loading/empty)
- **UX-DR9**: Build **Reflection Card** signature component — Material Card + simple variant MVP, expressive variant Phase 2
- **UX-DR10**: Build **Empty State Welcome** signature component — multi-variant (home/category/wallet/search/after-delete)

#### Supporting Custom Components (10)

- **UX-DR11**: Build Capture Confirm Sheet (BottomSheet)
- **UX-DR12**: Build Category Chip dengan icon
- **UX-DR13**: Build Transaction List Item dengan icon, kategori, jumlah, wallet, time
- **UX-DR14**: Build Wallet Picker Sheet
- **UX-DR15**: Build Period Selector (TabBar custom-styled)
- **UX-DR16**: Build Numeric Input Field dengan currency formatter Indonesia
- **UX-DR17**: Build Backfill Banner ringan, dismissible

#### UX Patterns Implementation

- **UX-DR18**: Implement Button Hierarchy (Primary/Secondary/Tertiary/Icon/FAB/Destructive) dengan microcopy rules
- **UX-DR19**: Implement Feedback Patterns (Success/Info/Warning/Error/Critical) dengan tone-protected microcopy
- **UX-DR20**: Implement Form Patterns (inline form, validation timing, smart defaults)
- **UX-DR21**: Implement Navigation Patterns (BottomNav 3 tabs, FAB persistent, BottomSheet preferred)
- **UX-DR22**: Implement Loading State Patterns (skeleton, pull-to-refresh, optimistic UI)
- **UX-DR23**: Implement Permission Pattern (just-in-time + rationale screen)
- **UX-DR24**: Implement Confirmation Pattern (only destructive actions)

#### Microcopy Library (Indonesia Hangat Tone)

- **UX-DR25**: Implement microcopy library dengan tone rules (no exclamation, no guilt, no formal "Anda" berlebihan, pakai "kamu") — minimal 30 microcopy strings untuk MVP

#### Accessibility (WCAG 2.1 AA)

- **UX-DR26**: Implement semantic labels untuk semua interactive widgets (TalkBack support)
- **UX-DR27**: Implement focus indicators visible (untuk Phase 2 web)
- **UX-DR28**: Implement font scale support sampai 200% tanpa breaking layout
- **UX-DR29**: Implement reduced-motion support (`MediaQuery.disableAnimations` respect)
- **UX-DR30**: Implement color-blind aware signaling (sign + icon + warna, bukan warna saja)

#### Responsive Design

- **UX-DR31**: Mobile-first layout (compact <600dp) dengan single-column, bottom nav persistent
- **UX-DR32**: Graceful tablet adaptation (max-width 600dp di tengah untuk MVP)

### FR Coverage Map

#### MVP (Phase 1)

- FR1, FR2, FR3, FR4, FR5 → Epic 1 (Foundation & Onboarding)
- FR6, FR7, FR8, FR9, FR10, FR11, FR12, FR13 → Epic 2 (Daily Capture)
- FR17, FR18, FR19, FR20 → Epic 3 (Wallet & Transfer)
- FR22, FR23, FR24, FR25 → Epic 4 (Categories & Tags)
- FR26, FR27, FR28, FR29, FR30 → Epic 5 (Dashboard)
- FR32, FR33, FR34 → Epic 5 (Reporting bagian)
- FR8 (bulk context), FR9 (lump-sum context) → Epic 6 (Backfill — composing Epic 2 capabilities)
- FR37, FR38, FR39, FR40, FR42 → Epic 7 (Data & Privacy)
- FR43, FR44, FR46, FR47 → Epic 8 (Notifications)

#### Phase 2

- FR14, FR15, FR16, FR21 → Epic 9 (Auto-Detect)
- FR31, FR35, FR36, FR45 → Epic 10 (AI Insights)
- FR41 → Epic 11 (Cloud Sync)

#### Phase 3

- FR48, FR49, FR50 → Epic 12 (Sharing)

**Coverage check:** 50/50 FRs mapped.

## Epic List

### MVP (Phase 1) — 8 Epics

#### Epic 1: Foundation & Onboarding

**Goal:** User dapat install Vinely, setup wallet awal, dan amankan dengan PIN — fondasi siap untuk semua fitur lanjutan.

**FRs covered:** FR1, FR2, FR3, FR4, FR5

#### Epic 2: Daily Transaction Capture

**Goal:** User dapat mencatat transaksi keuangan se-mudah napas, melalui text natural language atau foto struk, dengan friksi paling rendah.

**FRs covered:** FR6, FR7, FR8, FR9, FR10, FR11, FR12, FR13

#### Epic 3: Wallet & Transfer Management

**Goal:** User dapat mengelola semua "tempat uang" mereka (cash, bank, e-wallet, kartu kredit) dan melakukan transfer tanpa kebingungan double-counting.

**FRs covered:** FR17, FR18, FR19, FR20

#### Epic 4: Categories & Tags

**Goal:** User dapat mengorganisir transaksi dengan kategori (default Indonesia + custom) dan tag bebas untuk grouping lintas kategori.

**FRs covered:** FR22, FR23, FR24, FR25

#### Epic 5: Dashboard & Monthly Reporting

**Goal:** User dapat menjawab 3 pertanyaan core dalam <30 detik membuka app, dan review pengeluaran bulanan dengan tone supportive.

**FRs covered:** FR26, FR27, FR28, FR29, FR30, FR32, FR33, FR34

#### Epic 6: Backfill & Gap Recovery

**Goal:** User yang lupa catat beberapa hari dapat rekonsiliasi tanpa drama, tanpa guilt — dengan opsi bulk OCR, lump-sum, atau "tidak tercatat" sebagai status valid.

**FRs covered:** FR8 (bulk context), FR9 (lump-sum context)

#### Epic 7: Data Backup, Export & Privacy Controls

**Goal:** User punya kontrol penuh atas data finansial — export, backup terenkripsi ke cloud milik user, atau hapus seluruh data sesuai UU PDP.

**FRs covered:** FR37, FR38, FR39, FR40, FR42

#### Epic 8: Notifications & Reminders

**Goal:** User mendapat nudges yang ringan dan supportive untuk konsistensi catat transaksi, tanpa terasa nag atau guilt-trip.

**FRs covered:** FR43, FR44, FR46, FR47

### Phase 2 — 3 Future Epics (Stub)

#### Epic 9: Auto-Detect & Voice Capture (Phase 2)

**Goal:** User dapat capture transaksi tanpa buka app — via auto-detect notif e-wallet/SMS bank, atau voice input saat tangan sibuk.

**FRs covered:** FR14, FR15, FR16, FR21

#### Epic 10: AI Insights, Goals & Indonesia Context (Phase 2)

**Goal:** User dapat insight bulanan otomatis (pattern detection), set goal nabung, forecast saldo, plus konteks Indonesia (zakat, kondangan, THR).

**FRs covered:** FR31, FR35, FR36, FR45

#### Epic 11: Cloud Sync & Web Companion (Phase 2)

**Goal:** User dapat sync data antar device dan akses laporan dari web browser.

**FRs covered:** FR41

### Phase 3 — Future

#### Epic 12: Sharing & Multi-User (Phase 3)

**Goal:** User dapat share wallet dengan keluarga/teman, multi-user collaboration dengan role-based permissions.

**FRs covered:** FR48, FR49, FR50

---

## Epic 1: Foundation & Onboarding

User dapat install Vinely, setup wallet awal, dan amankan dengan PIN — fondasi siap untuk semua fitur lanjutan.

### Story 1.1: Project Setup & Smoke Test

As a **solo developer (Irvine)**,
I want **Flutter project ter-initialize dengan curated dependencies dan smoke test 'Hello Vinely' running**,
So that **fondasi teknis siap dipakai semua sprint berikutnya**.

**Acceptance Criteria:**

**Given** development machine punya Flutter SDK terinstall
**When** saya run `flutter create vinely --org com.irvine --platforms android` dan add 14 curated dependencies dari Architecture Step 3
**Then** project di-bootstrap di folder `vinely/`
**And** `flutter pub get` resolve semua dependency tanpa conflict
**And** `dart run build_runner build --delete-conflicting-outputs` sukses generate code

**Given** project sudah di-setup
**When** saya run `flutter run` di Android emulator atau device fisik
**Then** app start dengan splash + screen "Hello Vinely" dengan Material 3 default
**And** tidak ada runtime error
**And** `flutter test` pass dengan minimal 1 smoke test

**Given** project sudah running
**When** saya run `flutter analyze`
**Then** no warnings, no errors

### Story 1.2: Theme Tokens & VinelyTokens Extension

As a **developer**,
I want **theme tokens lengkap (color, typography, spacing, shape, motion) tersedia via `Theme.of(context)` dan `VinelyTokens` extension**,
So that **semua komponen selanjutnya bisa reference theme tanpa hardcode**.

**Acceptance Criteria:**

**Given** theme system belum ada
**When** saya implement `lib/app/theme/` dengan ColorScheme, TextTheme, ShapeTheme, MotionScheme
**Then** ColorScheme light & dark punya: primary (sage `#5F7A61`), secondary (terracotta `#C97B5B`), surface (cream `#FAF7F2`), expense (charcoal `#3A3833`)
**And** TextTheme pakai Plus Jakarta Sans dengan 9-level type scale
**And** `VinelyTokens` extension expose spacing (xs/sm/md/lg/xl/2xl/3xl) dan motion duration tokens
**And** dark mode tokens punya kontras WCAG AA minimal 4.5:1

**Given** theme sudah implement
**When** sample widget pakai `Theme.of(context).colorScheme.primary` dan `VinelyTokens.spacing.lg`
**Then** widget render dengan warna sage dan padding 16dp (dalam light mode)
**And** dark mode toggle (sistem) ubah warna ke variant dark dengan smooth transition

### Story 1.3: Database Schema & Encryption

As a **developer**,
I want **Drift database dengan 6 tables, indexes, dan SQLCipher encryption initial schema (v1)**,
So that **data persistence siap secure dan dapat dipakai semua feature**.

**Acceptance Criteria:**

**Given** Drift dependencies ada di pubspec
**When** saya implement `lib/data/database/database.dart` dengan tables (wallets, categories, tags, transactions, transaction_tags, settings) dan migration v1
**Then** schema sesuai Architecture Decision 1 (snake_case, indexes pada tx columns)
**And** `dart run build_runner build` generate `database.g.dart` tanpa error
**And** unit test bisa open in-memory database dan verify schema reachable

**Given** SQLCipher dependencies installed (`sqlcipher_flutter_libs`)
**When** database dibuat dengan encryption key (test fixture key untuk sekarang)
**Then** database file di filesystem ter-encrypt (tidak readable raw)
**And** decryption dengan key yang sama mengembalikan data utuh
**And** decryption dengan key salah throw error

**Given** schema implemented
**When** unit test insert 100 dummy transactions dan query monthly total
**Then** query <100ms (sample benchmark NFR-PER-7)

### Story 1.4: PIN Setup & Encryption Key Derivation

As a **user**,
I want **set PIN 6-digit saat onboarding, dan PIN akan turunkan encryption key untuk database**,
So that **data finansial saya secure end-to-end**.

**Acceptance Criteria:**

**Given** app baru pertama install
**When** user buka app dan tap "Mulai dari HP ini saja"
**Then** wizard PIN setup muncul dengan input 6-digit
**And** copy supportive: "PIN penting, tidak bisa direset tanpa kehilangan data"

**Given** user input PIN 6-digit valid
**When** user konfirmasi PIN (confirm screen)
**Then** PIN di-hash bcrypt + disimpan di settings table
**And** salt di-generate random + disimpan di SharedPreferences
**And** encryption key di-derive via PBKDF2 dari PIN+salt
**And** database initialize dengan encryption key

**Given** user back ke app setelah lock
**When** input PIN benar
**Then** key derived ulang, database unlock, navigate ke home
**And** input PIN salah 3x trigger 30s cooldown

### Story 1.5: Welcome Screen & No-Signup Flow

As a **first-time user**,
I want **welcome screen yang menjelaskan Vinely singkat dan let me start tanpa registrasi**,
So that **friksi onboarding minimal dan saya langsung pakai**.

**Acceptance Criteria:**

**Given** app pertama kali dibuka (no PIN set yet)
**When** splash selesai
**Then** welcome screen muncul dengan 1 paragraf: "Vinely bantu kamu lihat kemana uang pergi"
**And** ada tombol satu CTA: "Mulai dari HP ini saja"
**And** TIDAK ada field email/registrasi/login

**Given** user tap "Mulai dari HP ini saja"
**When** action dipicu
**Then** navigate ke PIN setup (Story 1.4)
**And** state mark onboarding-started

### Story 1.6: Wallet Wizard Onboarding

As a **first-time user**,
I want **wallet wizard yang pre-load default Indonesia dan let me activate yang dipakai + isi saldo awal**,
So that **setup saya cepat dan sesuai realita Indonesia**.

**Acceptance Criteria:**

**Given** PIN setup selesai
**When** wizard muncul
**Then** list default wallet ditampilkan: Cash, BCA, BRI, Mandiri, BNI, GoPay, OVO, DANA, ShopeePay, Kartu Kredit
**And** tiap wallet ada toggle aktif + field "Saldo awal (opsional)"
**And** ada tombol "Skip — tambah nanti"

**Given** user toggle minimal 1 wallet aktif
**When** user tap "Lanjut"
**Then** wallet aktif disimpan ke wallets table
**And** saldo awal disimpan sebagai initial_balance
**And** navigate ke home screen

**Given** user tap "Skip"
**When** action dipicu
**Then** navigate ke home empty state ("Tambah wallet pertama untuk mulai")
**And** wallets table empty

**Given** total time dari install ke first home view
**When** user pakai default flow (no skip)
**Then** total elapsed <90 detik

### Story 1.7: Lock Screen & Bottom Navigation Shell

As a **user**,
I want **lock screen muncul saat app dibuka (jika lock aktif) dan setelah unlock home shell dengan bottom navigation 3 tabs (Home, Laporan, Settings)**,
So that **app shell siap untuk semua feature lanjutan**.

**Acceptance Criteria:**

**Given** PIN sudah ter-setup
**When** app re-opened (cold start) atau dari background >5 menit
**Then** lock screen muncul dengan PIN keypad
**And** option biometric (jika hardware support) sebagai shortcut

**Given** user unlock berhasil
**When** redirect terjadi
**Then** navigate ke home screen dengan bottom navigation visible
**And** 3 tabs: Home (icon home), Laporan (bar_chart), Settings (settings)
**And** active tab Home, primary color sage

**Given** user tap tab lain
**When** navigation dipicu
**Then** screen switch dengan animasi 300ms
**And** active state update

---

## Epic 2: Daily Transaction Capture

User dapat mencatat transaksi keuangan se-mudah napas, melalui text natural language atau foto struk, dengan friksi paling rendah.

### Story 2.1: Capture Textbox & Natural Language Parser

As a **user**,
I want **textbox di home untuk catat transaksi natural language (e.g., `kopi 25rb`) dengan parser yang akurat untuk format Indonesia**,
So that **saya catat transaksi dalam <10 detik tanpa ribet pilih dropdown**.

**Acceptance Criteria:**

**Given** home screen ditampilkan
**When** user tap textbox dengan placeholder "Catat transaksi..."
**Then** keyboard auto-popup, cursor active

**Given** user type `kopi 25rb`
**When** parser dipicu setelah 500ms idle
**Then** suggestion strip muncul: kategori "Makan & Minum", wallet "GoPay" (last-used)
**And** preview format: "Rp 25.000"

**Given** user type berbagai format angka
**When** parser parse
**Then** `25rb` jadi 25.000, `25k` jadi 25.000, `25.000` jadi 25.000, `25000` jadi 25.000, `1jt` jadi 1.000.000, `1,5jt` jadi 1.500.000

**Given** parser punya 100 test cases (Indonesia merchant + amount format)
**When** unit test dijalankan
**Then** akurasi parsing minimal 85%

### Story 2.2: Capture Confirm Sheet

As a **user**,
I want **confirm sheet yang tampil setelah parsing dengan field editable, sebelum save**,
So that **saya bisa review/koreksi sebelum data masuk DB**.

**Acceptance Criteria:**

**Given** user finish typing dan parser detect transaksi
**When** user tap centang atau press Enter
**Then** bottom sheet muncul dengan slide-up 300ms easeOut
**And** layout: jumlah (besar), kategori (editable), wallet (editable), tanggal (editable, default "Hari ini")

**Given** user tap field "Kategori"
**When** modal kecil terbuka
**Then** category picker tampil dengan default + custom kategori
**And** user pilih, modal close, field update

**Given** user tap "Simpan"
**When** action dipicu
**Then** transaksi disimpan ke DB
**And** snackbar muncul: "Tersimpan." dengan undo button (5 detik)
**And** sheet dismiss
**And** home refresh (saldo, feed, dashboard)

**Given** user swipe-down sheet atau tap luar
**When** sheet dismiss
**Then** input draft dipertahankan di textbox (tidak hilang)

### Story 2.3: Foto Struk OCR (Single Image)

As a **user**,
I want **foto struk yang AI ekstrak otomatis menjadi transaksi siap-konfirmasi**,
So that **saya catat transaksi besar (belanja, makan resto) tanpa ngetik**.

**Acceptance Criteria:**

**Given** user di capture screen
**When** user tap icon kamera
**Then** permission rationale screen muncul (kalau belum granted): "Vinely butuh akses kamera untuk foto struk. Foto diproses di HP, tidak dikirim ke mana pun."
**And** ada tombol "Lanjut" + "Skip"

**Given** permission granted
**When** user ambil foto atau pilih dari galeri
**Then** OCR processing inline (Google ML Kit on-device) dengan progress bar dan microcopy "Lagi proses struk..."

**Given** OCR selesai
**When** parsing struk dipicu
**Then** confirm sheet muncul dengan field pre-filled: jumlah (extract), tanggal (extract), merchant (extract), kategori (auto-suggest)
**And** user dapat edit field yang salah

**Given** OCR akurasi rendah (confidence <70%)
**When** field highlight low-confidence
**Then** user perhatikan warning halus + suggest manual edit

**Given** total waktu foto sampai confirm screen
**When** kondisi normal (mid-range Android)
**Then** elapsed <10 detik (NFR-PER-4)

### Story 2.4: Bulk OCR Processing

As a **user**,
I want **upload multiple foto struk sekaligus untuk batch processing**,
So that **efficient saat catat struk 1 minggu**.

**Acceptance Criteria:**

**Given** user di capture screen
**When** tap "Upload bulk dari galeri"
**Then** photo picker terbuka dengan multi-select enabled (max 10 untuk MVP)

**Given** user pilih 5 foto
**When** processing dipicu
**Then** progress bar tampil "Memproses 5 foto..." dengan persentase
**And** total elapsed <30 detik untuk 5 foto (NFR-PER-5)

**Given** OCR selesai untuk batch
**When** result ditampilkan
**Then** list draft transaksi tampil
**And** user swipe-confirm satu per satu (atau "Save All" tanpa edit)

**Given** salah satu OCR gagal
**When** error per foto
**Then** foto itu di-mark dengan icon warning, user bisa edit manual atau skip

### Story 2.5: Lump-Sum Entry

As a **user**,
I want **input lump-sum (1 jumlah untuk gabungan transaksi) dengan optional manual split kategori**,
So that **catat cash spending yang gak ter-track detail tetap fleksibel**.

**Acceptance Criteria:**

**Given** user di capture screen
**When** user pilih "Lump-sum" mode
**Then** form sederhana muncul: jumlah, deskripsi, tanggal range (default hari ini), wallet
**And** opsi "Split ke beberapa kategori"

**Given** user isi lump-sum + pilih split
**When** split modal muncul
**Then** user dapat assign persen atau jumlah ke beberapa kategori
**And** total split harus = jumlah (validasi)

**Given** user save tanpa split
**When** action dipicu
**Then** 1 transaksi tercatat dengan kategori "Lainnya" atau yang user pilih

### Story 2.6: Smart Suggestions Engine

As a **user**,
I want **app suggest kategori dan wallet berdasarkan pola transaksi sebelumnya**,
So that **friksi capture berkurang seiring pemakaian**.

**Acceptance Criteria:**

**Given** user sudah catat 10+ transaksi
**When** user type `kopi` di textbox
**Then** suggestion: kategori "Makan & Minum", wallet "GoPay" (paling sering untuk kopi)

**Given** jam 13:00 (siang)
**When** user type `nasi padang`
**Then** suggestion kategori "Makan & Minum" (sesuai jam)

**Given** merchant familiar
**When** user type `transfer ke ibu`
**Then** suggestion kategori "Keluarga", wallet last-used untuk income family

**Given** suggestion engine tidak yakin
**When** confidence rendah
**Then** field kategori/wallet kosong, user pilih manual (tidak ada sugar-coating)

### Story 2.7: Edit & Delete Transaction

As a **user**,
I want **edit dan hapus transaksi yang sudah tercatat**,
So that **kalau salah input bisa koreksi**.

**Acceptance Criteria:**

**Given** transaksi tercatat di feed home
**When** user tap transaksi item
**Then** transaction detail screen tampil dengan semua field editable

**Given** user edit jumlah/kategori/wallet
**When** tap "Simpan"
**Then** transaksi update di DB
**And** snackbar "Tersimpan."
**And** dashboard re-aggregate

**Given** user tap "Hapus" di detail screen
**When** confirmation dialog muncul
**Then** "Hapus transaksi?" dengan tombol "Hapus" (error tone) + "Batal"

**Given** user confirm delete
**When** action dipicu
**Then** transaksi dihapus dari DB
**And** snackbar "Dihapus. Batal?" dengan 5 detik undo window
**And** tap undo, restore transaksi

### Story 2.8: Transaction Notes

As a **user**,
I want **tambah catatan tekstual opsional pada transaksi**,
So that **bisa ingat konteks (e.g., "untuk klien X", "trip Bali")**.

**Acceptance Criteria:**

**Given** capture confirm sheet atau edit screen
**When** user tap "Tambah catatan" (collapsed by default)
**Then** field text expand
**And** max 200 karakter

**Given** user save dengan catatan
**When** transaksi tampil di feed
**Then** ada icon kecil indicator "ada catatan"
**And** detail screen tampilkan catatan utuh

---

## Epic 3: Wallet & Transfer Management

User dapat mengelola semua "tempat uang" mereka dan melakukan transfer tanpa kebingungan double-counting.

### Story 3.1: Wallet List & Detail View

As a **user**,
I want **lihat list semua wallet dengan saldo current**,
So that **gambaran semua uang saya jelas**.

**Acceptance Criteria:**

**Given** wallets sudah ada di DB
**When** user buka tab Settings → Wallet
**Then** list wallet ditampilkan dengan: icon brand, nama, saldo current, summary (e.g., "hari ini -28k")

**Given** user tap wallet
**When** wallet detail screen terbuka
**Then** tampil: saldo besar, list transaksi 30 hari terakhir di wallet itu, opsi edit/hapus

**Given** wallet adalah kartu kredit
**When** detail tampil
**Then** tampil: limit total, sisa limit, persentase terpakai (visual progress)

### Story 3.2: Add, Edit, Delete Wallet

As a **user**,
I want **tambah, edit, dan hapus wallet**,
So that **wallet list refleksikan realita keuangan saya**.

**Acceptance Criteria:**

**Given** user di wallet list
**When** tap "+" tambah wallet
**Then** form muncul: nama, type (cash/bank/ewallet/credit_card), icon, color, saldo awal, optional limit

**Given** user submit form valid
**When** save dipicu
**Then** wallet tersimpan, list refresh

**Given** user di wallet detail
**When** tap "Edit"
**Then** form pre-filled dengan data saat ini, semua field editable

**Given** user tap "Hapus wallet"
**When** confirmation dialog
**Then** "Hapus wallet ini? Transaksi yang terkait akan tetap ada." dengan tombol "Hapus" + "Batal"

**Given** wallet ada transaksi
**When** delete confirmed
**Then** wallet di-mark `is_active=0` (soft delete), transaksi tetap visible di feed dengan label "wallet dihapus"

### Story 3.3: Transfer Antar Wallet (Anti Double-Counting)

As a **user**,
I want **transfer antar wallet (e.g., tarik tunai BCA, top-up GoPay) tanpa dihitung sebagai expense**,
So that **saldo dan laporan akurat tanpa double-count**.

**Acceptance Criteria:**

**Given** user di home atau wallet detail
**When** tap "Transfer antar wallet"
**Then** form muncul: wallet asal, wallet tujuan, jumlah, tanggal, optional fee

**Given** user submit transfer
**When** save dipicu
**Then** dua transaksi tercipta dengan type='transfer': satu di wallet asal (negatif), satu di wallet tujuan (positif)
**And** kedua transaksi terhubung via `counterpart_wallet_id`
**And** saldo wallet asal turun, wallet tujuan naik
**And** transfer TIDAK muncul di laporan pengeluaran/pemasukan

**Given** transfer punya fee admin (e.g., transfer antar bank Rp 6.500)
**When** user input fee
**Then** fee tercatat sebagai expense terpisah dengan kategori "Tagihan" atau "Lainnya"

### Story 3.4: Wallet Picker Sheet

As a **user**,
I want **picker sheet untuk pilih wallet di context capture, transfer, dll.**,
So that **konsisten UX lintas screen**.

**Acceptance Criteria:**

**Given** capture confirm sheet atau transfer screen
**When** user tap wallet field
**Then** bottom sheet picker muncul dengan list wallet cards (compact picker variant)
**And** wallet aktif punya checkmark/highlight

**Given** user tap satu wallet
**When** action dipicu
**Then** sheet dismiss, field update dengan wallet pilihan

---

## Epic 4: Categories & Tags

User dapat mengorganisir transaksi dengan kategori dan tag.

### Story 4.1: Default Categories Seeded

As a **first-time user**,
I want **9 kategori default Indonesia tersedia setelah onboarding**,
So that **langsung bisa pakai tanpa setup kategori**.

**Acceptance Criteria:**

**Given** database migration v1 dijalankan
**When** seed initial dipicu
**Then** 9 kategori tersimpan: Makan & Minum, Transportasi, Belanja, Tagihan, Hiburan, Kesehatan, Pendidikan, Keluarga, Lainnya
**And** tiap kategori punya icon Material Symbols + warna default

**Given** user belum buat kategori custom
**When** category picker dibuka
**Then** 9 default tampil dengan urutan sort_order

### Story 4.2: Custom Category CRUD

As a **user**,
I want **buat, edit, hapus kategori custom**,
So that **bisa atur sesuai kebutuhan saya**.

**Acceptance Criteria:**

**Given** user di Settings → Kategori
**When** tap "+ Tambah kategori"
**Then** form muncul: nama, icon picker, color picker

**Given** user save
**When** validation pass
**Then** kategori tersimpan dengan `is_default=0`

**Given** user tap kategori custom
**When** detail muncul
**Then** option Edit + Hapus

**Given** kategori default
**When** user lihat detail
**Then** option Edit available, "Hapus" disabled (tidak bisa hapus default — restore-able)

**Given** user hapus kategori custom yang punya transaksi
**When** confirmation
**Then** transaksi terkait di-reassign ke "Lainnya" dengan disclosure di dialog

### Story 4.3: Tag Management

As a **user**,
I want **tambah tag bebas pada transaksi**,
So that **bisa grouping lintas kategori (e.g., "trip Bali" mencakup transport + makan + hiburan)**.

**Acceptance Criteria:**

**Given** user di capture confirm sheet atau transaction detail
**When** tap "Tambah tag"
**Then** input field dengan suggestion dari tag yang pernah dipakai

**Given** user type tag baru atau pilih existing
**When** Enter ditekan
**Then** tag attached to transaction (many-to-many via transaction_tags table)

**Given** user di Settings → Tags
**When** list tag tampil
**Then** semua tag dengan count transaksi terkait
**And** option rename/delete tag

### Story 4.4: Per-Wallet Default Category

As a **user**,
I want **set kategori default berbeda per wallet**,
So that **GoPay default ke Transportasi, Cash default ke Makan, dll. (sesuai kebiasaan)**.

**Acceptance Criteria:**

**Given** user edit wallet di Settings
**When** option "Kategori default" muncul
**Then** picker kategori dropdown
**And** save, wallet.default_category_id update

**Given** user capture transaksi dengan wallet GoPay (default Transportasi)
**When** parser tidak yakin kategori
**Then** suggest "Transportasi" (override generic suggest)

---

## Epic 5: Dashboard & Monthly Reporting

User dapat menjawab 3 pertanyaan core dalam <30 detik dan review pengeluaran bulanan.

### Story 5.1: Net Worth Hero Component

As a **user**,
I want **lihat total kekayaan bersih besar di top home**,
So that **dalam <2 detik glance saya tahu posisi finansial saya**.

**Acceptance Criteria:**

**Given** wallets ada dengan saldo
**When** home screen render
**Then** Net Worth Hero card di top dengan label "TOTAL KEKAYAAN BERSIH"
**And** angka besar (Display Large 36sp tabular)
**And** sub-label "Sisa sampai gajian: Rp X jt (~12 hari)"

**Given** user save transaksi baru
**When** save sukses
**Then** Net Worth Hero animate counter dari old ke new (300ms)

**Given** user belum ada transaksi
**When** home render (empty state)
**Then** Hero menampilkan "Rp 0" dengan copy invitation hangat

**Given** dataset 1000+ transaksi
**When** Net Worth dihitung
**Then** rendering <50ms (NFR benchmark)

### Story 5.2: Wallet Stack (Multi-Wallet Visualization)

As a **user**,
I want **lihat horizontal scroll wallet cards dengan saldo current**,
So that **breakdown per wallet jelas tanpa drill-down**.

**Acceptance Criteria:**

**Given** wallets aktif ada
**When** home screen render
**Then** wallet stack horizontal scroll di bawah Hero
**And** tiap card tampil compact (96x80dp): icon, nama, saldo, summary hari ini

**Given** wallet saldo rendah (<Rp 50k)
**When** card render
**Then** subtle amber accent (low_balance state) — BUKAN red

**Given** user tap wallet card
**When** navigation dipicu
**Then** drill-down ke wallet detail (Story 3.1)

### Story 5.3: Monthly Total & Top Categories

As a **user**,
I want **lihat total pengeluaran bulan ini + top 5 kategori dengan delta vs bulan lalu**,
So that **tahu kondisi spending pattern bulan berjalan**.

**Acceptance Criteria:**

**Given** ada transaksi bulan berjalan
**When** home render
**Then** Monthly Summary card di home menampilkan: total expense bulan ini, total income, sisa
**And** preview top 3 kategori dengan delta arrow (naik/turun) vs bulan lalu

**Given** user tap "Lihat semua"
**When** navigation dipicu
**Then** drill-down ke laporan bulanan full (Tab Laporan)

**Given** delta naik signifikan (>30%)
**When** rendering
**Then** delta indicator pakai informational tone (e.g., "+32% vs April") tanpa red atau guilt copy

### Story 5.4: Recent Transactions Feed

As a **user**,
I want **lihat 10 transaksi terbaru di home**,
So that **mudah review apa yang baru saya catat**.

**Acceptance Criteria:**

**Given** ada transaksi
**When** home render
**Then** feed transaksi (Transaction List Item) di bawah dashboard
**And** sort terbaru ke terlama
**And** limit 10, ada link "Lihat semua"

**Given** transaksi baru save
**When** home refresh
**Then** new entry slide-in dari atas dengan animasi 300ms

**Given** user tap item transaksi
**When** navigation dipicu
**Then** navigate ke transaction detail (Story 2.7)

### Story 5.5: Monthly Report Screen

As a **user**,
I want **monthly report screen dengan data lengkap dan compare vs bulan lalu**,
So that **bisa review akhir bulan untuk decision making**.

**Acceptance Criteria:**

**Given** user buka tab Laporan
**When** screen render (default month: bulan berjalan)
**Then** layout: Period Selector di top, Hero summary (total income/expense/sisa), Top 5 kategori dengan bar chart sederhana, Delta indicator

**Given** user swipe Period Selector
**When** pilih bulan lain
**Then** data refresh untuk periode itu

**Given** report bulanan
**When** generate
**Then** elapsed <2 detik (NFR-PER-8)

### Story 5.6: Drill-Down Kategori to Transactions

As a **user**,
I want **tap kategori di laporan untuk lihat semua transaksi di kategori itu**,
So that **bisa identifikasi spending pattern detail**.

**Acceptance Criteria:**

**Given** monthly report tampil
**When** user tap "Makan & Minum"
**Then** screen baru: list semua transaksi kategori itu di bulan terpilih
**And** total kategori di top
**And** sort by date descending

**Given** user di drill-down
**When** tap transaksi item
**Then** navigate ke transaction detail (Story 2.7)

### Story 5.7: Filter Transaksi (Date, Wallet, Category, Tag)

As a **user**,
I want **filter transaksi by date range, wallet, kategori, atau tag**,
So that **bisa cari pattern atau audit transaksi spesifik**.

**Acceptance Criteria:**

**Given** user di laporan atau drill-down
**When** tap "Filter"
**Then** filter bottom sheet muncul dengan options: date range picker, wallet multi-select, kategori multi-select, tag multi-select

**Given** user apply filter
**When** action dipicu
**Then** list refresh dengan filter aktif
**And** chip filter tampil di top dengan tombol "Clear"

---

## Epic 6: Backfill & Gap Recovery

User yang lupa catat dapat rekonsiliasi tanpa drama.

### Story 6.1: Gap Detection Logic

As a **user**,
I want **app detect saat saya lupa catat >2 hari**,
So that **diingatkan secara halus tanpa nag**.

**Acceptance Criteria:**

**Given** terakhir kali user catat 3+ hari yang lalu
**When** user buka app
**Then** AggregationService detect gap dan flag state

**Given** gap terdetect
**When** home render
**Then** Backfill Banner muncul di top home (cream/amber bg, BUKAN red)
**And** copy: "Ada [N] hari belum tercatat. Mau bantu rekonsiliasi?"

**Given** user dismiss banner
**When** action dipicu
**Then** banner hide tapi state preserve (banner muncul lagi besok kalau gap masih ada)

### Story 6.2: Backfill Flow Screen

As a **user**,
I want **3 pilihan backfill: bulk OCR struk, lump-sum, atau "tidak tercatat"**,
So that **fleksibel sesuai data yang saya punya**.

**Acceptance Criteria:**

**Given** user tap backfill banner
**When** screen muncul
**Then** 3 cards pilihan: "Foto struk bulk", "Lump-sum entry", "Tandai tidak tercatat"
**And** copy supportive: "Pilih cara yang paling mudah untuk kamu"

**Given** user pilih "Foto struk bulk"
**When** redirect
**Then** navigate ke bulk OCR flow (Story 2.4) dengan date range gap pre-filled

**Given** user pilih "Lump-sum"
**When** redirect
**Then** navigate ke lump-sum form (Story 2.5) dengan date range gap pre-filled

### Story 6.3: "Tidak Tercatat" Status

As a **user**,
I want **mark gap sebagai "tidak tercatat" tanpa rasa gagal**,
So that **gap closed, app tidak nag, dan saya tetap proceed**.

**Acceptance Criteria:**

**Given** user pilih "Tandai tidak tercatat"
**When** confirmation muncul
**Then** copy: "Hari [X] sampai [Y] akan ditandai tidak tercatat. Tetap bisa diisi nanti."
**And** tombol: "OK" + "Batal"

**Given** user confirm
**When** action dipicu
**Then** gap days di-mark di settings (untuk hindari banner muncul lagi)
**And** banner hide
**And** TIDAK ada copy guilt-trip

---

## Epic 7: Data Backup, Export & Privacy Controls

User punya kontrol penuh atas data finansial.

### Story 7.1: CSV Export

As a **user**,
I want **export semua transaksi ke CSV**,
So that **bisa audit, share dengan akuntan, atau analisis di Excel**.

**Acceptance Criteria:**

**Given** user di Settings → Backup
**When** tap "Export ke CSV"
**Then** date range picker muncul (default: semua data)

**Given** user pilih range dan confirm
**When** export dipicu
**Then** CSV file generated dengan kolom: date, type, amount, currency, category, wallet, merchant, note, tags
**And** save ke Downloads/ atau Share Sheet

**Given** dataset 5000+ transaksi
**When** export
**Then** elapsed <5 detik

### Story 7.2: Encrypted Backup ke Google Drive (Manual)

As a **user**,
I want **backup encrypted ke Google Drive personal saya secara manual**,
So that **bisa restore di device baru bila perlu**.

**Acceptance Criteria:**

**Given** user di Settings → Backup
**When** tap "Backup ke Google Drive"
**Then** Google Sign-In flow (request scope appData only — sandboxed App Folder)

**Given** user grant access
**When** backup dipicu
**Then** SQL dump dari DB, gzip compress, AES-256-GCM encrypt dengan key dari user PIN, upload ke Drive App Folder
**And** filename: `vinely_backup_YYYYMMDD_HHmmss.vbk`
**And** progress bar tampil

**Given** backup sukses
**When** snackbar muncul
**Then** "Backup tersimpan di Google Drive."
**And** last_backup_timestamp updated di settings

### Story 7.3: Auto Backup Scheduler

As a **user**,
I want **auto backup mingguan + setiap >50 transaksi baru**,
So that **data safe tanpa harus ingat manual backup**.

**Acceptance Criteria:**

**Given** user enable auto-backup di Settings
**When** trigger dipenuhi (mingguan atau >50 transaksi)
**Then** backup otomatis dijalankan di background (Android WorkManager atau setara)
**And** notif halus muncul: "Backup mingguan tersimpan."

**Given** auto-backup gagal (network, full storage Drive)
**When** error
**Then** retry exponential backoff
**And** persistent banner di home: "Backup gagal — tap untuk coba lagi"

### Story 7.4: Restore from Backup

As a **user**,
I want **restore dari backup kalau install di device baru atau reset**,
So that **data tidak hilang**.

**Acceptance Criteria:**

**Given** user fresh install di device baru
**When** onboarding selesai (PIN setup)
**Then** opsi muncul: "Restore dari Google Drive backup?"

**Given** user pilih restore
**When** Google Sign-In + pilih backup file
**Then** download, decrypt dengan PIN, restore SQL dump ke DB
**And** progress bar untuk download + decrypt + restore
**And** validation: pastikan backup file valid (signature check)

**Given** restore sukses
**When** completed
**Then** navigate ke home dengan semua data restored
**And** snackbar "Data tersinkronisasi."

### Story 7.5: Delete-My-Data (UU PDP Compliance)

As a **user**,
I want **hapus seluruh data aplikasi sekaligus**,
So that **memenuhi hak UU PDP dan bisa fresh start**.

**Acceptance Criteria:**

**Given** user di Settings → Privacy
**When** tap "Hapus semua data"
**Then** confirmation dialog dengan 2 step:
1. "Yakin hapus semua data Vinely di HP ini? Data akan permanen hilang."
2. "Type 'HAPUS' untuk konfirmasi" (anti-accidental)

**Given** user confirm + type HAPUS
**When** action dipicu
**Then** clear DB (delete database file)
**And** clear SharedPreferences
**And** clear backup file di Drive (jika user pilih opsi tambahan)
**And** navigate ke welcome screen (fresh state)
**And** elapsed <5 detik (NFR-PRI-3)

---

## Epic 8: Notifications & Reminders

User dapat nudges yang ringan dan supportive.

### Story 8.1: Daily Reminder (Configurable)

As a **user**,
I want **daily reminder configurable untuk catat transaksi**,
So that **konsisten tanpa terasa nag**.

**Acceptance Criteria:**

**Given** user setup PIN sukses (default reminder ON jam 21:00)
**When** notification scheduler init
**Then** notif schedule jam 21:00 daily

**Given** jam 21:00 tiba dan user belum ada transaksi hari ini
**When** notification trigger
**Then** notif muncul: "Belum catat hari ini, tap untuk lanjut."
**And** tap, buka app langsung ke capture screen

**Given** user buka Settings → Notifikasi
**When** opsi reminder
**Then** toggle on/off, picker jam, picker frequency (daily/3x/weekly)
**And** save, scheduler update

### Story 8.2: Weekly Summary Notification

As a **user**,
I want **notif weekly summary di Senin pagi**,
So that **mulai minggu dengan kesadaran spending minggu lalu**.

**Acceptance Criteria:**

**Given** user enable weekly summary di Settings
**When** Senin jam 08:00 tiba
**Then** notif muncul: "Pengeluaran minggu lalu: Rp X jt, top kategori Y."
**And** tap, buka laporan mingguan

**Given** user disable weekly summary
**When** Senin
**Then** notif tidak muncul

### Story 8.3: Quiet Hours & Frequency Cap

As a **user**,
I want **app hormati quiet hours (22:00-07:00) dan tidak spam notif**,
So that **notif feel respectful, bukan annoying**.

**Acceptance Criteria:**

**Given** quiet hours default 22:00-07:00
**When** trigger notif jatuh dalam window itu
**Then** notif di-defer ke setelah quiet hours selesai

**Given** sudah ada 2 notif dalam hari ini
**When** trigger ke-3 dalam hari yang sama
**Then** notif di-suppress (frequency cap maksimal 2/hari)
**And** Settings exception untuk emergency notif (e.g., backup gagal critical)

### Story 8.4: Notification Settings Screen

As a **user**,
I want **screen Settings → Notifikasi untuk granular control**,
So that **bisa enable/disable per jenis notif**.

**Acceptance Criteria:**

**Given** user di Settings
**When** tap "Notifikasi"
**Then** screen tampil dengan toggle per jenis: Daily reminder, Weekly summary, Quiet hours, Backup status

**Given** user toggle
**When** save
**Then** preferences tersimpan, scheduler update sesuai
