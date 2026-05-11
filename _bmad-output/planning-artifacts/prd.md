---
stepsCompleted: ['step-01-init', 'step-02-discovery', 'step-02b-vision', 'step-02c-executive-summary', 'step-03-success', 'step-04-journeys', 'step-05-domain', 'step-06-innovation-skipped', 'step-07-project-type', 'step-08-scoping', 'step-09-functional', 'step-10-nonfunctional', 'step-11-polish', 'step-12-complete']
workflowComplete: true
completedDate: '2026-05-10'
platformDecision: 'Android-only untuk MVP & Phase 2; iOS Phase 3 (opsional); Web Phase 2 (opsional)'
releaseMode: phased
inputDocuments:
  - _bmad-output/brainstorming/brainstorming-session-2026-05-10-1104.md
workflowType: 'prd'
documentCounts:
  briefCount: 0
  researchCount: 0
  brainstormingCount: 1
  projectDocsCount: 0
classification:
  projectType: 'mobile_app + web_app (companion sync)'
  domain: 'fintech (personal finance tracker)'
  complexity: 'medium'
  projectContext: 'greenfield'
---

# Product Requirements Document - Vinely

**Project codename:** Money_Manager
**App name:** Vinely
**Author:** Irvine
**Date:** 2026-05-10
**Type:** Personal-first project (primarily for Irvine; may share later)

## Executive Summary

**Vinely** adalah aplikasi pencatatan keuangan pribadi mobile-first dengan companion web, dibangun pertama untuk kebutuhan personal Irvine dan dirancang agar dapat di-share ke pengguna lain bila terbukti bermanfaat. Visi inti: membantu pengguna melihat dengan jelas kemana uangnya pergi, sehingga dapat membuat keputusan finansial yang lebih bijak — bukan sekedar pencatatan, melainkan kesadaran finansial yang tumbuh dari data.

Masalah yang dipecahkan adalah **buta finansial** — kondisi di mana saldo selalu pas-pasan tanpa pengguna sadar penyebabnya, total kekayaan/hutang tidak terlihat utuh, dan keputusan keuangan sering dibuat sambil menebak. Aplikasi sejenis (Money Lover, BukuKas, Finansialku, dll.) secara konseptual sudah menyentuh masalah ini, namun dalam praktiknya gagal mempertahankan konsistensi pengguna karena friksi pencatatan terlalu tinggi: terlalu banyak field, kategorisasi manual, alur input yang panjang. Tanpa konsistensi, tidak ada data; tanpa data, tidak ada kesadaran.

### What Makes This Special

Vinely berdiri di atas tiga pilar yang saling memperkuat:

1. **Friksi-Nol Capture** — Pencatatan harus se-mudah napas. Multi-modal input (text natural language `kopi 25rb`, foto struk via OCR, voice, auto-detect notifikasi e-wallet/SMS bank) menghilangkan alasan untuk tidak mencatat. Konsistensi adalah prasyarat kesadaran.

2. **Visibility yang Bermakna** — Bukan dashboard generik dengan angka. Vinely menceritakan aliran uang pengguna dalam visual yang menjawab pertanyaan: *kemana uangmu pergi minggu ini, bulan ini, tahun ini?* Total kekayaan bersih (aset minus hutang) terlihat utuh lintas wallet (cash, rekening bank, e-wallet, kartu kredit).

3. **Insight yang Mendewasakan** — Setiap akhir periode, app menyajikan refleksi kontekstual: *area mana yang naik signifikan, mana yang potential dipangkas, mana yang sehat.* Tujuannya bukan menghakimi, melainkan membekali pengguna dengan informasi untuk membuat keputusan dengan kepala dingin.

Diferensiasi tambahan adalah **konteks lokal Indonesia**: dukungan multi-wallet native (GoPay, OVO, DANA, ShopeePay, BCA, BRI, dll.), kategori dan reminder kontekstual (zakat, kondangan, THR), serta bahasa Indonesia sebagai default.

## Project Classification

| Aspek | Nilai |
|-------|-------|
| **Project Type** | Mobile app (primary, iOS + Android) + Web app (companion sync) |
| **Domain** | Fintech — Personal Finance Tracker (bukan payment processor) |
| **Complexity** | Medium |
| **Project Context** | Greenfield — bangun dari nol |
| **Sponsor & Primary User** | Irvine (personal-first); potensi share ke pengguna lain di fase 2 |

**Concerns kunci yang akan disorot di seluruh PRD:**
- Privasi & keamanan data (UU PDP Indonesia, enkripsi local-first, opsi self-hosted)
- Strategi platform (native vs cross-platform; offline-first sync)
- Compliance toko aplikasi (Google Play & App Store finance category guidelines)
- Konteks pengguna Indonesia sebagai default, bukan adaptasi dari produk Barat

## Success Criteria

### User Success (Irvine sebagai Primary User)

Sukses pengguna didefinisikan dari perubahan perilaku dan kesadaran finansial, bukan sekedar usage metrics. Vinely dianggap berhasil ketika:

1. **Konsistensi pencatatan** — Irvine mencatat ≥80% transaksi keuangan dalam 30 hari berturut-turut. Indikator: streak harian aktif, gap pencatatan <2 hari.

2. **Visibilitas finansial** — Irvine dapat menjawab tiga pertanyaan kapan saja dalam <30 detik membuka app:
   - "Berapa total kekayaan bersih saya sekarang?"
   - "Berapa total pengeluaran bulan ini, dan terbesar di kategori apa?"
   - "Berapa saldo yang masih bisa dipakai sampai gajian/income berikutnya?"

3. **Identifikasi bocor halus** — Setelah 3 bulan pakai, Irvine dapat mengidentifikasi minimal 2 area pengeluaran "bocor halus" yang sebelumnya tidak disadari (misal: langganan terlupa, jajan online, biaya transfer).

4. **Keputusan finansial yang lebih bijak** — Setelah 6 bulan pakai, Irvine telah membuat ≥1 keputusan finansial signifikan berdasarkan data Vinely: contohnya memotong langganan tidak terpakai, menambah alokasi tabungan, atau menunda pembelian impulsif setelah cek dashboard.

5. **Friksi pencatatan rendah** — Waktu rata-rata input transaksi: <10 detik untuk text manual, <15 detik untuk foto struk. Tidak ada langkah yang membuat Irvine merasa "males" mencatat.

### Business Success (Re-framed: Personal Sustainability + Optional Sharing)

Karena ini personal-first project, "business success" tidak diukur dalam revenue atau user growth, melainkan:

**Fase 1 (Personal — 0-12 bulan):**
- App tetap aktif dipakai Irvine setelah 3 bulan (banyak personal app gagal di fase ini)
- Total cost of ownership (hosting, API costs, dll.) <Rp 100rb/bulan saat solo use
- Iterasi fitur didorong oleh kebutuhan nyata, bukan asumsi

**Fase 2 (Sharing — opsional, 12+ bulan):**
- Bila Vinely matang, share ke 5-10 orang lingkaran terdekat
- Minimal 30% dari early sharers tetap pakai setelah 30 hari
- Feedback nyata dari sharers menjadi roadmap, bukan aspirasi

### Technical Success

1. **Performance** — Cold start app <2 detik di device mid-range (Android 8+), transaksi capture (text/foto) berhasil dalam <5 detik end-to-end.

2. **Reliability** — Tidak ada data loss antara sesi. Local-first storage: transaksi tersimpan permanen sebelum sync. Sync conflict diselesaikan secara deterministic (last-write-wins atau user-confirm).

3. **Privacy & Security** — Data finansial dienkripsi at-rest (AES-256). Tidak ada PII yang dikirim ke pihak ketiga tanpa kontrol pengguna. OCR struk dilakukan on-device bila memungkinkan (atau via API yang tidak menyimpan gambar).

4. **Cross-platform parity** — Saat web companion launch, fitur core (capture, dashboard, laporan) ada di mobile dan web dengan UX yang konsisten. Sync delay <5 detik di kondisi normal.

5. **Maintainability** — Codebase dapat di-pegang sendiri oleh Irvine sebagai solo developer. Dependency tidak berlebihan, dokumentasi setup ≤30 menit untuk re-spawn dari nol.

### Measurable Outcomes

| Metric | Target Fase 1 (3 bulan) | Target Fase 2 (12 bulan) |
|--------|-------------------------|--------------------------|
| Streak pencatatan Irvine | ≥30 hari | ≥180 hari kumulatif |
| Coverage transaksi (vs realita) | ≥80% | ≥95% |
| Waktu capture rata-rata | <15 detik | <10 detik |
| Akurasi kategorisasi otomatis | n/a (manual) | ≥90% setelah 1 bulan training |
| Crash-free session rate | ≥99% | ≥99.5% |
| Bocor halus terdeteksi | ≥2 area | berkelanjutan |

## Product Scope

### MVP — Minimum Viable Product (Phase 1: Personal Use)

**Goal:** Vinely bisa Irvine pakai sehari-hari di Android atau iOS (sesuai device utama Irvine), local-first, untuk solve 3 pain point utama.

**Scope:**
- **Capture transaksi (manual + OCR struk)** — text natural language parser (`kopi 25rb` → kategori auto-suggest), foto struk → AI extract
- **Multi-wallet management** — cash, ≥2 bank, ≥3 e-wallet (GoPay, OVO, DANA), kartu kredit
- **Transfer antar wallet** — anti double-counting (top-up, tarik tunai)
- **Dashboard kekayaan bersih** — total aset minus hutang, breakdown per wallet
- **Kategorisasi pengeluaran manual** — kategori default + custom
- **Laporan bulanan sederhana** — top 5 kategori, total pemasukan vs pengeluaran
- **Local-first storage** — data 100% di device, no required login
- **Single platform (mobile)** — pilih satu OS dulu untuk MVP

**Explicitly NOT in MVP:**
- Web companion (Phase 2)
- Auto-detect SMS bank/e-wallet (Phase 2)
- Voice input (Phase 2)
- AI insight otomatis (Phase 2)
- Goal tracker (Phase 2)
- Multi-user / sharing (Phase 3)

### Growth Features (Phase 2 — Post-MVP, jika Phase 1 sukses)

- Auto-detect notifikasi e-wallet & SMS bank → suggest transaksi
- Voice input
- Web companion + sync (cloud or self-hosted)
- AI insight bulanan ("bulan ini boros di kategori X, naik 40%")
- Goal tracker (nabung untuk X, progress bar)
- Konteks Indonesia: zakat tracker, kondangan/amplop, THR planner
- Forecast saldo akhir bulan
- Smart auto-categorization (ML belajar dari pola Irvine)

### Vision (Phase 3 — Sharing & Beyond)

- Sharing ke orang lain (multi-user account / family wallet)
- Joint wallet untuk pasangan/keluarga
- AI Financial Coach (chat 24/7, contextual advice)
- Investment tracking (saham, reksadana, crypto, emas)
- Open Banking integration (bila API ada di Indonesia)
- End-to-end encrypted sync untuk privacy-conscious users
- Lock screen widget, Apple/Google Pay listener
- Themes & personalization

## User Journeys

### Persona Utama (MVP): Irvine

**Profil:**
- Solo developer, late-20s, mobile-first daily user
- Multi-wallet: cash, BCA, GoPay, OVO, kartu kredit
- Pernah coba 2-3 app keuangan, semua gagal di tengah jalan karena friksi tinggi
- Domain knowledge: tinggi (paham architecture, paham UX best practices)
- Tantangan utama: konsistensi pencatatan dan kesadaran finansial

**Persona Phase 2+ (Sharing):** Lingkaran terdekat Irvine (5-10 orang) — non-developer, pengguna Android/iOS umum, butuh app yang "tinggal pakai".

---

### Journey 1 — "Hari Pertama Vinely" (First-Time Setup)

**Setting:** 21.30 malam, Irvine baru install build pertama Vinely di HP-nya.

**Opening Scene:** Hati Irvine skeptis: *"Gue paham best practice onboarding, tapi gimana hasil app gue sendiri?"* Pernah install 3 app keuangan lain — semua minta signup, isi 8 field, pilih currency, atur kategori dari nol. Pasti males di langkah ke-3.

**Rising Action:**
1. Splash → welcome screen 1 paragraf: *"Vinely bantu kamu lihat kemana uang pergi"*. Satu tombol: **"Mulai dari HP ini saja"** (no signup, no email).
2. Wallet wizard: default sudah ada Cash, BCA, GoPay, OVO. Tinggal toggle aktif + isi saldo awal. Bisa skip dan tambah nanti.
3. Total: 90 detik, app siap pakai.

**Climax:** Irvine catat transaksi pertama. Type di input bar: `kopi kenangan 23rb`. Vinely auto-parse: jumlah Rp 23.000, kategori "Makan & Minum", wallet "GoPay" (last-used). Tap konfirmasi. Selesai dalam 7 detik.

**Resolution:** Irvine puas. *"Ini bisa gue pakai harian."* Tutup HP, kembali kerja.

**Emotional arc:** Skeptis → Penasaran → Lega.

**Capabilities revealed:**
- No-signup, local-first onboarding
- Wallet wizard dengan default Indonesia (BCA, GoPay, OVO, Cash)
- Natural language input parser dengan unit suffix (k, rb, jt)
- Smart suggestions berdasarkan konteks (last-used wallet, jam → kategori)
- First capture <10 detik

---

### Journey 2 — "Bocor Halus Tertangkap" (Daily Capture, 3 Minggu Setelah Mulai)

**Setting:** Pukul 14.30, Irvine sedang rapat klien sambil sip kopi kenangan.

**Opening Scene:** Notifikasi GoPay masuk: *"Tap kopi kenangan -28.000"*. Sebelum Vinely, notifikasi ini akan diabaikan. Akhir bulan Irvine bingung: *"GoPay kok abis cepet?"*

**Rising Action:**
1. Selama jeda rapat, Irvine buka Vinely. Tab "Capture" sudah ada di home, satu tap.
2. Textbox dengan placeholder context-aware: *"makan siang?"* (jam 14, weekday).
3. Irvine type: `kopi 28k` → parse: 28.000, kategori Makan/Minum, wallet GoPay (terakhir dipakai untuk Makan/Minum siang).
4. Tap centang. 6 detik total. Kembali ke rapat.

**Climax:** Akhir bulan, Irvine buka tab "Laporan". Total kategori "Kopi" bulan ini: **Rp 412.000**. Dulu Irvine kira *"paling 200rb-an"*. Sadar: *"Wah, kopi doang 5% pengeluaran gue."*

**Resolution:** Bulan berikutnya, Irvine pertimbangkan beli alat seduh sendiri. Hemat ~Rp 250.000/bulan. **Vinely tidak menyuruh** — Vinely hanya menampilkan data, Irvine yang memutuskan.

**Emotional arc:** Tidak sadar → Tertangkap (eye-opener) → Empowered.

**Capabilities revealed:**
- Sub-10-second daily capture
- Context-aware suggestions (jam → kategori, weekday/weekend)
- Wallet last-used memory per kategori
- Monthly aggregation per kategori
- Drill-down kategori → daftar transaksi individual
- Tone: informasional bukan menggurui

---

### Journey 3 — "Tutup Bulan dengan Mata Terbuka" (Monthly Reflection, 3 Bulan In)

**Setting:** Tanggal 28, gajian baru masuk BCA. Irvine bersiap allocate.

**Opening Scene:** Tahun lalu, Irvine sering kebablasan transfer ke ShopeePay/GoPay tanpa plan, akhir bulan minus. Sekarang dia punya 3 bulan data Vinely sebagai cermin.

**Rising Action:**
1. Buka Vinely. Home menampilkan badge: *"Laporan Mei siap"*.
2. Tap → ringkasan visual: total income, total expense, sisa, top 5 kategori, delta vs bulan lalu (panah naik/turun).
3. Swipe ke "Breakdown per Wallet": GoPay habis Rp 1.200.000 (terbesar), mostly ojol & makan.

**Climax:** Insight bulan muncul (Phase 2 fitur, di MVP cukup data mentah): *"Kategori 'Makan Luar' naik 32% dari April. Pemicu: weekend kafe meningkat dari 2 jadi 5 kali."* Insight ini membuka mata — Irvine tidak sadar weekend habit-nya berubah.

**Resolution:** Irvine putuskan bulan depan: weekend kafe maksimal 2x, sisa uang ke tabungan dana darurat. Transfer dari BCA ke wallet "Dana Darurat" → Vinely catat sebagai **transfer antar wallet** (BUKAN pengeluaran), saldo BCA turun, Tabungan naik.

**Emotional arc:** Cemas (dulu suka kebablasan) → Sadar → Confident.

**Capabilities revealed:**
- Auto-generated monthly report (MVP: layout dasar; Phase 2: AI insight)
- Compare-to-previous-period (delta)
- Drill-down: kategori, wallet, harian
- Pattern detection (frekuensi event) — Phase 2
- **Transfer antar wallet ≠ expense** (anti double-counting)
- Goal/savings allocation tracking

---

### Journey 4 — "Backfill Tanpa Drama" (Edge Case: Lupa Catat 5 Hari)

**Setting:** Irvine baru pulang trip 5 hari ke luar kota. Banyak transaksi cash & e-wallet selama trip tidak tercatat. Sampai rumah lelah, mau tidur.

**Opening Scene:** Buka Vinely, feed transaksi terlihat kosong selama 5 hari. Aplikasi keuangan lain biasanya bikin ini terasa seperti "PR" atau gagal — banner merah, guilt trip. Vinely bukan begitu.

**Rising Action:**
1. Banner ringan (bukan red alert): *"Ada 5 hari belum tercatat. Mau bantu rekonsiliasi?"*
2. Irvine tap → 3 opsi:
   - **A) Foto struk** (Irvine ambil 8 foto dari galeri trip) → bulk OCR → daftar draft transaksi (tanggal, merchant, total, kategori auto-suggest) → swipe-confirm satu per satu
   - **B) Lump-sum entry** untuk yang tidak ada struk: *"Cash habis Rp 200.000 di bensin dan makan, 10 Mei"* → manual split kategori
   - **C) Skip — tandai sebagai "tidak tercatat"** (data tidak lengkap, app tetap terima)

**Climax:** Gap 5 hari tertutup dalam ~4 menit. Tidak ada drama, tidak ada rasa bersalah.

**Resolution:** Kepercayaan Irvine ke app naik: *"Vinely ngerti gue, gak menghakimi."*

**Emotional arc:** Cemas (gap di data) → Diberdayakan → Lega.

**Capabilities revealed:**
- Gap detection di feed transaksi
- Bulk photo OCR (≥5 foto sekaligus)
- Lump-sum entry dengan manual split kategori
- "Tidak tercatat" sebagai status valid (no guilt-trip)
- Tone supportive bukan judgmental

---

### Journey Requirements Summary

| Capability Area | Requirements yang Tersirat dari Journey |
|-----------------|------------------------------------------|
| **Onboarding** | No-signup, local-first, wallet wizard default Indonesia, <90 detik setup |
| **Capture** | Text natural language parser (k/rb/jt), foto struk OCR, bulk OCR, lump-sum entry, context-aware suggestions, last-used memory, <10 detik |
| **Wallet Management** | Multi-wallet native, transfer antar wallet (anti double-counting), saldo per wallet, kartu kredit |
| **Reporting** | Monthly auto-report, top 5 kategori, compare-to-previous, drill-down per kategori/wallet |
| **Dashboard** | Net worth view, sisa-saldo-sampai-gajian, breakdown per wallet |
| **Edge Cases** | Gap detection, backfill flows, "tidak tercatat" status, no-guilt UX |
| **Tone & UX** | Informational not preachy, supportive not judgmental, ringan dan personal |

**Phase 2+ requirements yang muncul:**
- Auto-detect notifikasi e-wallet/SMS bank → suggest transaksi (Journey 2 ekstensi)
- AI insight bulanan ("naik 32%, pemicunya X") (Journey 3 climax)
- Lock screen widget untuk capture super cepat (Journey 2 ekstensi)
- Multi-user / sharing (Phase 3 — belum di-journey-kan untuk MVP)

## Domain-Specific Requirements

### Compliance & Regulatory (Indonesia Context)

Vinely adalah **personal finance tracker, bukan payment processor**. Aplikasi tidak memindahkan uang sungguhan, tidak terhubung ke rekening untuk transaksi, dan tidak menyimpan kredensial banking. Konsekuensinya:

**Tidak berlaku:**
- Lisensi Bank Indonesia (BI) untuk PJP/PJSP
- KYC/AML compliance (tidak ada money flow)
- PCI DSS (tidak menyimpan kartu kredit/debit number)
- Open Banking compliance (tidak ada API banking integration di MVP)

**Tetap berlaku & wajib:**
1. **UU Perlindungan Data Pribadi (UU PDP No. 27/2022, efektif penuh Oktober 2024):**
   - Data finansial pengguna = data pribadi spesifik → perlindungan ekstra
   - Hak pengguna untuk akses, ubah, hapus data harus dipenuhi
   - Tidak ada transfer data ke pihak ketiga tanpa consent eksplisit
   - Data residency: pertimbangkan menyimpan data di server Indonesia bila Phase 2 cloud sync (atau pure local-first di MVP menghindari ini)

2. **Google Play Store — Financial Services Policy:**
   - Wajib privacy policy yang jelas
   - Wajib disclosure pengumpulan/penggunaan data finansial
   - Permission yang sensitif (READ_SMS, BIND_NOTIFICATION_LISTENER) butuh justifikasi tertulis
   - Larangan menampilkan ads di feature finansial sensitif

3. **Apple App Store — Finance Category:**
   - Sandbox lebih ketat (iOS tidak mengizinkan SMS auto-read sama sekali)
   - Wajib App Privacy label
   - Wajib App Tracking Transparency bila ada tracking

### Technical Constraints

1. **Encryption:**
   - **At-rest:** Database lokal dienkripsi dengan AES-256 (gunakan SQLCipher/Room dengan encryption, atau native encrypted storage iOS Keychain/Android Keystore)
   - **In-transit (Phase 2 sync):** TLS 1.3, certificate pinning untuk koneksi sync
   - **OCR pipeline:** Foto struk yang dikirim ke API eksternal harus lewat provider yang **tidak retain** (atau on-device dengan Tesseract/MLKit/CoreML)

2. **Authentication:**
   - MVP: PIN lokal atau biometric (Fingerprint/FaceID) untuk unlock app
   - Tidak ada login server-side di MVP (local-first)
   - Phase 2 (sync): auth + per-device approval, refresh token rotation

3. **Privacy:**
   - Tidak mengirim PII ke analytics tool (Firebase Analytics, Mixpanel, dll.) — gunakan event tanpa konten (e.g., `transaction_added` ✅, bukan `transaction_added_BCA_500000` ❌)
   - Crash logs harus di-scrub dari nominal/wallet name
   - Tidak ada SDK pihak ketiga yang punya akses ke transaction data
   - Privacy policy harus eksplisit menyatakan: data milik user, tidak diperjualbelikan

4. **Performance:**
   - Cold start <2 detik (target Android mid-range, e.g., RAM 4GB)
   - Capture flow <5 detik end-to-end (text) / <10 detik (foto OCR)
   - Dashboard render <1 detik untuk dataset 1000+ transaksi
   - Local DB query response <100ms untuk operasi umum

5. **Availability & Reliability:**
   - Local-first → app harus 100% functional offline
   - Sync (Phase 2) harus eventual consistency dengan resolution strategy yang jelas
   - Backup otomatis ke local storage cloud user (Google Drive/iCloud) — encrypted

### Integration Requirements

**MVP (Phase 1):**
- TIDAK ada integrasi banking/e-wallet API (tidak ada Open Banking standard di Indonesia per 2026)
- Camera + image picker (untuk OCR struk)
- Local file system (untuk export CSV/PDF)
- Native sharing (Share Sheet) untuk laporan ke WA/email

**Phase 2:**
- **Notification Listener (Android only):** Membaca notif dari aplikasi e-wallet (GoPay, OVO, DANA, ShopeePay) dan SMS bank → suggest transaksi. **iOS tidak izinkan** ini, jadi fitur ini Android-exclusive.
- **SMS Read (Android, deprecated for new apps):** Banyak bank Indonesia masih kirim mutasi via SMS. Akses SMS_READ permission dibatasi Google sejak 2019, butuh justifikasi & approval. **Alternatif:** parse forwarded SMS via share intent.
- **Cloud Sync provider:** Supabase (open source, self-hostable) atau Firebase (Google-hosted) atau custom backend. Pertimbangan UU PDP: prefer provider dengan opsi data residency Indonesia atau self-host.
- **OCR provider:** Google ML Kit (on-device, free, baik untuk teks Latin), atau Tesseract (offline), atau Cloud Vision API (akurasi tinggi tapi server-side).

**Phase 3:**
- Multi-user backend dengan auth proper (OAuth/Magic Link)
- End-to-end encryption untuk shared data
- Investment data sources (yfinance, IDX, dll.) — read-only

### Risk Mitigations

| Risiko | Mitigasi |
|--------|----------|
| **Data hilang** (device rusak/hilang) | Auto-backup terenkripsi ke Google Drive/iCloud; export manual ke CSV/PDF; Phase 2: cloud sync |
| **Privacy breach** lewat third-party SDK | Audit SDK list secara berkala; tidak pakai SDK yang akses transaction data; analytics PII-free |
| **OCR misread** (struk kabur, angka salah) | User selalu konfirmasi sebelum save; highlight field yang low-confidence; allow easy edit |
| **SMS/Notif false positive** (bukan transaksi keuangan tapi kedeteksi) | User selalu konfirmasi suggestion sebelum save; whitelist sender per wallet; allow user disable per app |
| **App Store rejection** (finance category strict) | Privacy policy detail; permission usage description jelas; submission early dengan reviewer support |
| **Compliance UU PDP** breach | Privacy by design: data minimization, local-first MVP, eksplisit consent untuk Phase 2 cloud, mekanisme delete-my-data |
| **Phantom transaction** (input ganda dari multiple sumber: notif + manual) | Deduplication logic: match by wallet + amount + ±30 menit window; flag potential dupes untuk user resolve |
| **Persona drift saat sharing** (Phase 3) — UI yang dirancang untuk Irvine mungkin tidak fit untuk awam | Sebelum sharing, jalani usability testing dengan 3-5 sharers; siapkan onboarding berbeda untuk casual user |

## Mobile App Specific Requirements

### Project-Type Overview

Vinely adalah aplikasi mobile-first dengan target Android dan iOS. MVP fokus pada satu platform (prioritas: Android — mengingat fleksibilitas untuk fitur Phase 2 seperti notification listener dan SMS auto-detect yang Android-exclusive). iOS port direncanakan setelah MVP teruji di Android, dengan fitur Phase 2 Android-only (notif/SMS auto-detect) menjadi feature gap yang diterima.

### Platform Requirements

**Cross-Platform Strategy: Flutter (Default Recommendation)**

| Pertimbangan | Alasan |
|--------------|--------|
| Solo developer | Single codebase = produktivitas tinggi |
| Multi-platform target | Mobile (Android+iOS) + Web (Phase 2) dari satu codebase |
| Performance | Mendekati native untuk app data-heavy seperti finance tracker |
| Ekosistem | Plugin matang untuk SQLite (sqflite/drift), encryption, OCR (google_mlkit), camera |
| Indonesia community | Komunitas Flutter Indonesia aktif |
| Fallback bila Flutter terlalu mahal | Native Android (Kotlin) lebih dulu, iOS belakangan |

**Minimum Platform Versions:**
- Android: API 24 (Android 7.0) — coverage ~95% pengguna aktif Indonesia per 2026
- iOS: 14.0 — coverage hampir 100% iPhone aktif

**Target Devices:**
- Mid-range Android (RAM 4GB, Snapdragon 600 series ke atas)
- iPhone SE (2nd gen) ke atas

### Device Permissions

| Permission | Tujuan | Phase | Justifikasi User-Facing |
|------------|--------|-------|-------------------------|
| `CAMERA` | OCR struk | MVP | "Untuk memfoto struk supaya transaksi tercatat otomatis" |
| `READ_EXTERNAL_STORAGE` / Photo Library | Upload foto struk dari galeri | MVP | "Untuk import struk dari galeri" |
| `USE_BIOMETRIC` | Unlock app dengan fingerprint/FaceID | MVP | "Untuk membuka aplikasi tanpa PIN" |
| `POST_NOTIFICATIONS` | Reminder & alert | MVP | "Untuk reminder catat transaksi & alert budget" |
| `BIND_NOTIFICATION_LISTENER_SERVICE` (Android) | Auto-detect notif e-wallet | Phase 2 | "Membaca notif GoPay/OVO/dll. untuk suggest transaksi" |
| `READ_SMS` (Android) | Auto-detect mutasi SMS bank | Phase 2 | "Membaca SMS bank untuk suggest transaksi" — butuh approval Google |

**Privacy guarantees yang dikomunikasikan:**
- Camera & Photo: foto struk diproses on-device (atau dikirim ke OCR provider tanpa retain)
- Notification: hanya event finansial yang relevan (wallet/bank app yang user pilih), tidak menyimpan content notif lain
- SMS: hanya parse SMS bank yang sender-nya whitelisted oleh user

### Offline Mode

**MVP wajib 100% functional offline:**
- Database lokal (SQLite via Drift atau sqflite, dengan SQLCipher encryption)
- Semua operasi capture/dashboard/laporan tidak butuh network
- OCR on-device (Google ML Kit) sebagai default; cloud OCR fallback hanya bila user opt-in dan online
- Tidak ada feature degradation saat offline

**Phase 2 sync behavior:**
- Sync optimistic — change applied lokal dulu, push ke cloud saat online
- Conflict resolution: last-write-wins per record, dengan log untuk user audit
- Indikator status sync: subtle badge (✓ synced / ⏳ pending / ⚠️ conflict)
- Tidak ada loading screen yang block user

### Push Notifications Strategy

**MVP:**
- **Daily reminder** (opsional, default ON jam 21:00): "Belum ada transaksi tercatat hari ini. Tap untuk catat."
- **Weekly summary** (opsional, Senin pagi): "Pengeluaran minggu lalu: Rp X juta, top kategori Y."

**Phase 2:**
- **Auto-detect confirmation:** Saat notif e-wallet terdeteksi → push notif ringan: "Transaksi di GoPay -28rb terdeteksi. Tap untuk konfirmasi & catat."
- **Budget alert:** "Kategori Makan sudah 80% dari batas bulan ini."
- **Sync conflict alert:** Hanya bila perlu resolve manual.

**Anti-pattern yang dihindari:**
- Tidak ada notif "guilt trip" — *"Kamu boros lagi minggu ini!"*
- Tidak ada notif promosi/upsell
- Frequency cap: maksimal 2 notif/hari di kondisi normal
- Quiet hours respected (default: 22:00-07:00)

### Store Compliance

(Detail di section "Domain-Specific Requirements". Ringkasan:)
- Privacy policy & data usage disclosure lengkap
- Permission justification screen sebelum minta sensitive permission
- App Privacy label iOS lengkap
- Data Safety form Google Play lengkap
- Tidak ada SDK pihak ketiga yang akses transaction data

### Implementation Considerations (Mobile)

1. **State management:** Riverpod (Flutter) atau Bloc — explicit, testable, scaling well untuk Phase 2 sync layer
2. **Local DB:** Drift (Flutter SQL with codegen) atau Isar — encrypted, fast, type-safe
3. **OCR:** Google ML Kit Text Recognition (on-device, free, support Latin script lengkap)
4. **Crash reporting:** Sentry (PII-scrubbed) atau native (Crashlytics dengan setUserId disabled)
5. **CI/CD:** GitHub Actions atau Codemagic untuk build automation, lebih murah untuk solo dev

---

## Web App Companion Specific Requirements (Phase 2)

### Project-Type Overview

Web companion bukan replikasi 100% mobile, melainkan complementary use case: review laporan dengan layar lebih besar, edit transaksi batch, dan keyboard-friendly entry. Tidak ada public-facing pages (no SEO/marketing pages — itu jadi project terpisah bila perlu).

### Browser Matrix

- Chrome/Edge: 2 versi terakhir
- Firefox: 2 versi terakhir
- Safari: 2 versi terakhir (mobile dan desktop)
- IE: tidak didukung

### Responsive Design

- Layout: Desktop-first (target laptop 13" ke atas), tetap usable di tablet
- Mobile web: redirect/banner saran download mobile app (native > responsive web untuk pencatatan harian)

### Performance Targets

- Time to Interactive: <3 detik di koneksi 4G
- Bundle size: <300KB initial (lazy load chart libraries, dll.)
- Local cache untuk offline-light support

### Real-time Sync

- WebSocket atau Supabase Realtime untuk live update saat mobile app input transaksi
- Bukan hard real-time — eventual consistency dengan latency <5 detik di kondisi normal

### Accessibility

- WCAG 2.1 AA minimal
- Keyboard navigation lengkap (tab order, shortcut keys untuk power user)
- Color contrast ratio ≥4.5:1
- Screen reader friendly (semantic HTML, aria-labels)
- Indikator visual untuk semua interactive elements

### Implementation Considerations (Web)

1. **Framework:** Flutter Web (kalau pakai Flutter untuk mobile) atau Next.js + React (kalau punya tim/diri yang lebih kuat di web)
2. **Same backend as mobile** untuk konsistensi
3. **Auth:** Magic link via email + persistent session (no password)
4. **Trade-off Flutter Web vs separate Next.js:** Flutter Web lebih konsisten dengan mobile UI tapi bundle besar; Next.js lebih web-native tapi harus duplikasi UI logic. **Rekomendasi default: Flutter Web** untuk meminimalkan complexity solo dev.

## Project Scoping & Phased Development

### MVP Strategy & Philosophy

**MVP Approach: Problem-Solving MVP (Personal-First)**

Vinely MVP bukan "feature MVP" (banyak fitur ringan) atau "platform MVP" (infrastruktur dulu), melainkan **problem-solving MVP**: setiap fitur harus berkontribusi langsung ke 3 pertanyaan yang harus dijawab dalam <30 detik membuka app:
1. Berapa total kekayaan bersih saya sekarang?
2. Berapa total pengeluaran bulan ini, terbesar di kategori apa?
3. Berapa saldo yang masih bisa dipakai sampai income berikutnya?

Bila sebuah fitur tidak berkontribusi ke salah satu dari tiga pertanyaan tersebut DAN tidak mempermudah pencatatan, fitur itu **bukan MVP**.

**Validation Path:** Single-user (Irvine) + 30 hari konsisten use → bila berhasil, baru investasi di Phase 2.

### Resource Requirements

- **Tim:** Solo developer (Irvine)
- **Skill yang dipakai:** Mobile dev (Flutter atau native), SQLite, OCR integration, basic UX design
- **Effort estimate (target, bukan komitmen keras):**
  - MVP: 8-12 minggu effort kalkulasi part-time (≈100-150 jam total)
  - Phase 2: 12-20 minggu setelah MVP stabil
  - Phase 3: TBD setelah validasi sharing
- **Budget operational MVP:** <Rp 100.000/bulan (tanpa cloud, ML Kit gratis, developer account = one-time payment)

### MVP Feature Set (Phase 1) — Recap dari Step 3

**Core User Journeys yang Supported di MVP:**
- Journey 1: First-Time Setup (no-signup, wallet wizard)
- Journey 2: Daily Capture (text natural language, foto OCR struk)
- Journey 3: Monthly Reflection (laporan bulanan dasar — *tanpa* AI insight Phase 2)
- Journey 4: Backfill Tanpa Drama (gap detection, bulk OCR, lump-sum entry)

**Must-Have Capabilities (8 core):**
1. Capture transaksi (text NL parser + foto OCR + bulk OCR)
2. Multi-wallet management (cash + ≥2 bank + ≥3 e-wallet + kartu kredit)
3. Transfer antar wallet (anti double-counting)
4. Dashboard kekayaan bersih (aset - hutang, breakdown)
5. Kategorisasi pengeluaran manual (default + custom)
6. Laporan bulanan dasar (top 5, total, vs bulan lalu)
7. Local-first storage (encrypted SQLite, no signup)
8. Single platform (Android prioritas)

**Nice-to-Have di MVP (boleh masuk bila waktu cukup, boleh tidak):**
- Backup ke Google Drive/iCloud (recommended sebelum launch ke sharers)
- Export CSV (untuk audit pribadi)
- Dark mode (low cost, high satisfaction)

### Post-MVP Features

**Phase 2 (Growth Features) — Setelah Phase 1 sukses (≥30 hari konsisten Irvine pakai):**
- Auto-detect notifikasi e-wallet & SMS bank → suggest transaksi (Android only)
- Voice input
- Web companion + cloud sync (opsional, opt-in)
- AI insight bulanan (pattern detection: "naik 32%, pemicu X")
- Goal tracker (nabung untuk X, progress)
- Konteks Indonesia: zakat tracker, kondangan/amplop, THR planner
- Forecast saldo akhir bulan
- Smart auto-categorization (ML belajar dari pola Irvine)

**Phase 3 (Expansion / Sharing & Beyond):**
- Sharing ke 5-10 orang lingkaran terdekat
- Multi-user account / family wallet
- Joint wallet pasangan/keluarga
- AI Financial Coach (chat 24/7)
- Investment tracking (saham, reksadana, crypto, emas)
- E2E encrypted sync untuk privacy-conscious users
- iOS port lengkap (kalau MVP awalnya Android)

### Risk Mitigation Strategy

#### Technical Risks

| Risiko | Mitigasi |
|--------|----------|
| **Flutter learning curve** (bila Irvine baru) atau **iOS port complexity** | Prototype 1 fitur core (capture flow) dalam 1 minggu sebelum commit penuh tech stack |
| **OCR akurasi rendah** untuk struk Indonesia (font, layout, tinta pudar) | User confirm sebelum save; benchmark ML Kit vs Cloud Vision di 20 sample struk Irvine sebelum putuskan |
| **Encrypted SQLite performance** untuk dataset >5000 transaksi | Index proper di kolom date, wallet_id, category_id; benchmark di awal MVP |
| **Sync conflict resolution** (Phase 2) jadi PR rumit | Tunda Phase 2 sync sampai Irvine merasa MVP stabil; pakai Supabase realtime yang handle CRDT-ish |

#### Market / Adoption Risks

| Risiko | Mitigasi / Validasi |
|--------|---------------------|
| **Irvine sendiri drop-off setelah 2 minggu** (klasik personal app) | Daily reminder default ON; tracking streak personal; eat your own dogfood paksa harian |
| **MVP terlalu generic, Irvine tetap pakai Notion/Excel** | Re-evaluasi setelah 30 hari: bila Irvine tidak konsisten, fundamental design problem; jangan langsung ke Phase 2 |
| **Saat sharing (Phase 3), pengguna casual confused** | Phase 3 onboarding khusus untuk awam; usability test dengan 3 sharers sebelum buka lebih lebar |

#### Resource Risks

| Risiko | Mitigasi / Contingency |
|--------|-----------------------|
| **Effort estimate meleset 2x lipat** (klasik solo dev) | Komit hanya Phase 1 dulu; Phase 2 di-evaluasi ulang setelah MVP shipped |
| **Burnout** | Set ritme tetap (e.g., 2-3 jam/hari atau weekend chunks); jangan kerja malam-malam tanpa istirahat |
| **Hilangnya konteks** karena delay panjang | Dokumentasi di-maintain (PRD ini, ADR untuk keputusan teknis, README setup) |
| **Solo dev = single point of failure** | Backup repo di 2 tempat (GitHub + Google Drive); sertakan setup doc untuk re-spawn cepat |

### Scoping Discipline Rules (Self-Imposed Rules untuk Irvine)

1. **No feature mid-MVP** — Bila ide baru muncul saat develop MVP, tulis di backlog Phase 2, jangan langsung implement.
2. **MVP done = MVP done** — Setelah 8 capability di atas berfungsi end-to-end, ship dulu. Polish dan tambah fitur nanti.
3. **Eat your own dogfood pertama** — Sebelum invest waktu di Phase 2, pastikan diri sendiri sudah pakai 30 hari berturut-turut.
4. **Re-evaluate dengan data nyata** — Setelah 30 hari, lihat data dan keputusan Irvine. Bila ternyata sebagian capability MVP tidak terpakai, drop dari Phase 2.

## Functional Requirements

Setiap requirement adalah capability yang testable dan implementation-agnostic. Phase tag: **[MVP]** = Phase 1, **[P2]** = Phase 2, **[P3]** = Phase 3.

### Onboarding & Setup

- **FR1** [MVP]: User dapat memulai pakai aplikasi tanpa registrasi, login, atau email.
- **FR2** [MVP]: User dapat menyiapkan wallet awal dari list default Indonesia (Cash, BCA, BRI, Mandiri, BNI, GoPay, OVO, DANA, ShopeePay, kartu kredit) lewat wallet wizard.
- **FR3** [MVP]: User dapat mengaktifkan PIN atau biometric lock untuk membuka aplikasi.
- **FR4** [MVP]: User dapat skip wallet wizard dan menambah wallet kapan saja kemudian.
- **FR5** [MVP]: User dapat mengisi saldo awal tiap wallet saat onboarding.

### Transaction Capture

- **FR6** [MVP]: User dapat menambah transaksi melalui input teks yang di-parse aplikasi (contoh: `kopi 25rb` → jumlah Rp 25.000, kategori Makan/Minum).
- **FR7** [MVP]: User dapat menambah transaksi melalui foto struk yang otomatis diekstrak menjadi jumlah, tanggal, merchant, dan kategori.
- **FR8** [MVP]: User dapat mengupload beberapa foto struk sekaligus untuk diproses bulk.
- **FR9** [MVP]: User dapat menambah transaksi sebagai lump-sum entry (satu jumlah untuk gabungan banyak pembelian, dengan opsi manual split kategori).
- **FR10** [MVP]: User dapat melihat dan mengkonfirmasi/edit hasil parsing sebelum transaksi disimpan.
- **FR11** [MVP]: Aplikasi dapat memunculkan suggestion kategori dan wallet berdasarkan pola transaksi sebelumnya (last-used, time-of-day, merchant).
- **FR12** [MVP]: User dapat mengedit dan menghapus transaksi yang sudah tercatat.
- **FR13** [MVP]: User dapat menambah catatan tekstual pada setiap transaksi (opsional).
- **FR14** [P2]: User dapat menambah transaksi melalui input voice.
- **FR15** [P2]: Aplikasi dapat membaca notifikasi e-wallet (Android only, opt-in) dan menyarankan transaksi untuk dikonfirmasi user.
- **FR16** [P2]: Aplikasi dapat membaca SMS bank (Android, opt-in) dan menyarankan transaksi untuk dikonfirmasi user.

### Wallet Management

- **FR17** [MVP]: User dapat melihat saldo current setiap wallet.
- **FR18** [MVP]: User dapat menambah, mengedit, dan menghapus wallet.
- **FR19** [MVP]: User dapat melakukan transfer antar wallet yang tidak dihitung sebagai pengeluaran atau pemasukan.
- **FR20** [MVP]: User dapat menandai wallet sebagai wallet liability (kartu kredit) dengan limit kredit yang ditrack terpisah dari saldo.
- **FR21** [P2]: Aplikasi dapat mendeteksi potensi duplicate transaction (sumber notif + manual entry) dan menampilkan peringatan untuk user resolve.

### Categorization

- **FR22** [MVP]: User dapat menggunakan kategori default Indonesia (Makan & Minum, Transportasi, Belanja, Tagihan, Hiburan, Kesehatan, Pendidikan, dll.).
- **FR23** [MVP]: User dapat membuat, mengedit, dan menghapus kategori custom.
- **FR24** [MVP]: User dapat menambah tag bebas pada transaksi untuk grouping lintas kategori.
- **FR25** [MVP]: User dapat menetapkan kategori default yang berbeda per wallet.

### Dashboard & Net Worth

- **FR26** [MVP]: User dapat melihat total kekayaan bersih (sum aset minus sum liability) di home dashboard.
- **FR27** [MVP]: User dapat melihat breakdown saldo per wallet.
- **FR28** [MVP]: User dapat melihat total pengeluaran bulan berjalan.
- **FR29** [MVP]: User dapat melihat top 5 kategori pengeluaran bulan berjalan.
- **FR30** [MVP]: User dapat melihat estimasi sisa saldo yang bisa dipakai sampai income berikutnya.
- **FR31** [P2]: User dapat melihat forecast saldo akhir bulan berdasarkan pola pengeluaran.

### Reporting & Insight

- **FR32** [MVP]: Aplikasi dapat menggenerate laporan bulanan otomatis dengan total pemasukan, pengeluaran, sisa, top 5 kategori, dan perbandingan dengan bulan sebelumnya.
- **FR33** [MVP]: User dapat drill-down dari kategori atau wallet ke daftar transaksi individual.
- **FR34** [MVP]: User dapat memfilter transaksi by date range, wallet, kategori, atau tag.
- **FR35** [P2]: User dapat melihat insight bulanan otomatis (pattern detection: kenaikan/penurunan kategori, frekuensi event, area bocor halus).
- **FR36** [P2]: User dapat menetapkan goal nabung (target jumlah, deadline) dan melihat progress-nya.

### Data Management & Privacy

- **FR37** [MVP]: Data transaksi disimpan di local storage device dengan enkripsi at-rest.
- **FR38** [MVP, nice-to-have]: User dapat melakukan export data ke format CSV.
- **FR39** [MVP, nice-to-have]: User dapat melakukan backup encrypted ke cloud storage milik user (Google Drive / iCloud).
- **FR40** [MVP]: User dapat menghapus seluruh data aplikasi (delete-my-data, sesuai UU PDP).
- **FR41** [P2]: User dapat sync data antar device (mobile-mobile, mobile-web) via cloud sync yang opt-in.
- **FR42** [MVP]: Aplikasi tidak mengirim data finansial ke pihak ketiga tanpa consent eksplisit user.

### Notifications & Reminders

- **FR43** [MVP]: User dapat menerima daily reminder untuk catat transaksi (configurable: jam, frekuensi, on/off).
- **FR44** [MVP]: User dapat menerima weekly summary notification (configurable).
- **FR45** [P2]: User dapat menerima budget alert saat kategori mendekati atau melampaui budget.
- **FR46** [MVP]: Aplikasi menghormati quiet hours (default 22:00-07:00) dan frequency cap.
- **FR47** [MVP]: User dapat enable/disable seluruh notifikasi atau per-jenis.

### Sharing & Multi-User (Phase 3)

- **FR48** [P3]: User dapat invite user lain untuk shared wallet (family/joint).
- **FR49** [P3]: Multiple users dapat melakukan transaksi pada shared wallet, dengan log siapa menginput apa.
- **FR50** [P3]: User dapat memberi role-based permission per shared wallet (read-only, contributor, admin).

## Non-Functional Requirements

> **Platform decision (confirmed):** Android-only untuk MVP & Phase 2. iOS port = Phase 3 (opsional, di-skip bila tidak diperlukan). Web companion = Phase 2 (opsional). Implikasi: bisa pakai fitur Android-exclusive (Notification Listener, SMS reader, lock-screen widget) tanpa worry parity.

### Performance

- **NFR-PER-1**: Cold start aplikasi <2 detik di Android mid-range (RAM 4GB, Snapdragon 600 series ke atas).
- **NFR-PER-2**: Warm start aplikasi <500ms.
- **NFR-PER-3**: Capture transaksi via text natural language: input → save end-to-end <5 detik termasuk parsing.
- **NFR-PER-4**: Capture transaksi via foto struk: foto → confirm screen <10 detik termasuk OCR processing.
- **NFR-PER-5**: Bulk OCR (5 foto): batch processing <30 detik total.
- **NFR-PER-6**: Dashboard render <1 detik untuk dataset 1000+ transaksi.
- **NFR-PER-7**: Local DB query response <100ms untuk operasi umum (insert, select dengan index).
- **NFR-PER-8**: Laporan bulanan generation <2 detik untuk 1 bulan data (~300 transaksi).
- **NFR-PER-9**: Sync delay (Phase 2) antara mobile-mobile atau mobile-web <5 detik di kondisi 4G/WiFi normal.
- **NFR-PER-10**: **Offline-first architecture** — 100% MVP features functional tanpa network. Phase 2 auto-detect notifikasi/SMS fully on-device (tidak kirim data ke cloud). Hanya 4 fitur online-only: cloud sync (P2), web companion (P2), sharing multi-user (P3), AI Coach (P3).

### Security

- **NFR-SEC-1**: Data finansial dienkripsi at-rest dengan AES-256 (gunakan SQLCipher atau setara).
- **NFR-SEC-2**: Data dalam transit (Phase 2 sync) menggunakan TLS 1.3 dengan certificate pinning.
- **NFR-SEC-3**: Akses ke aplikasi dilindungi oleh PIN atau biometric authentication.
- **NFR-SEC-4**: Aplikasi tidak menyimpan kredensial banking, kartu kredit number, atau CVV (out of scope — hanya track saldo dan limit).
- **NFR-SEC-5**: Backup yang dikirim ke cloud storage user (Google Drive) terenkripsi end-to-end sebelum upload.
- **NFR-SEC-6**: Tidak ada SDK pihak ketiga yang memiliki akses ke transaction data (whitelist hanya untuk crash reporting yang PII-scrubbed).
- **NFR-SEC-7**: Crash logs di-scrub dari nominal, wallet name, dan merchant sebelum dikirim.
- **NFR-SEC-8**: Phase 2 cloud sync auth menggunakan refresh token rotation dengan ekspirasi ≤30 hari.

### Privacy

- **NFR-PRI-1**: Tidak ada data finansial dikirim ke pihak ketiga tanpa consent eksplisit user (per fitur, granular).
- **NFR-PRI-2**: Analytics events tidak mengandung PII atau financial data — hanya event type tanpa konten (e.g., `transaction_added` tanpa nominal/wallet).
- **NFR-PRI-3**: User dapat menghapus seluruh data lokal dan cloud dalam ≤24 jam dari permintaan (compliance UU PDP).
- **NFR-PRI-4**: Privacy policy eksplisit menyatakan: data milik user, tidak diperjualbelikan, tidak digunakan untuk training AI tanpa consent.
- **NFR-PRI-5**: Permission sensitif (Camera, Photo, Notification, SMS) dimintakan just-in-time saat fitur dipakai, bukan all-at-once di onboarding.
- **NFR-PRI-6**: User dapat melihat audit log: data apa yang dikirim ke cloud, kapan, dan ke endpoint mana.

### Reliability

- **NFR-REL-1**: Crash-free session rate ≥99% di MVP, target ≥99.5% di Phase 2.
- **NFR-REL-2**: Tidak ada data loss antara session — transaksi tersimpan permanen di database lokal sebelum operasi network apapun (write-through).
- **NFR-REL-3**: Phase 2 sync menggunakan eventual consistency dengan retry mechanism exponential backoff (1s, 2s, 5s, 15s, 60s) sampai sukses atau user dismiss.
- **NFR-REL-4**: Conflict resolution sync bersifat deterministic — tidak ada lost update bila dua device update record yang sama (last-write-wins berdasarkan logical timestamp, dengan log untuk user audit).
- **NFR-REL-5**: Backup ke cloud user storage (Google Drive) berjalan otomatis per minggu (configurable) dan setiap kali ada >50 transaksi baru.
- **NFR-REL-6**: Aplikasi dapat recovery dari corrupted local DB dengan auto-restore dari backup terakhir tanpa intervensi manual.

### Scalability

- **NFR-SCA-1**: Database lokal mendukung ≥10.000 transaksi tanpa degradasi performance (target untuk 5+ tahun penggunaan personal).
- **NFR-SCA-2**: Phase 3 shared wallet mendukung ≥5 concurrent users dengan ≤2 detik sync latency.
- **NFR-SCA-3**: Cloud backend (Phase 2+) dapat scale dari 1 user (Irvine) ke 100 sharers tanpa perlu re-architecture (siapkan dengan stateless backend + horizontal scaling ready).
- **NFR-SCA-4**: Cost operational (Phase 2+) tidak melebihi Rp 100.000/bulan untuk solo use, dan ≤Rp 5.000/user/bulan saat 100 sharers (paid tier opsional, atau self-host).

### Accessibility

- **NFR-ACC-1**: Touch target ≥48dp sesuai Material Design.
- **NFR-ACC-2**: Text dapat diperbesar mengikuti system font scale Android sampai 200% tanpa breaking layout.
- **NFR-ACC-3**: Color contrast ratio minimal 4.5:1 untuk text normal, 3:1 untuk large text (WCAG AA).
- **NFR-ACC-4**: Screen reader friendly — semua interactive elements punya semantic label (TalkBack Android).
- **NFR-ACC-5** (Web Phase 2): WCAG 2.1 AA compliance — keyboard navigation lengkap, focus indicator jelas, ARIA labels.
- **NFR-ACC-6**: Dukungan dark mode (system-driven default + manual override).

### Compatibility

- **NFR-COM-1**: Android: API 24 (Android 7.0) minimum.
- **NFR-COM-2**: Web (Phase 2): 2 versi terakhir dari Chrome, Edge, Firefox, Safari.
- **NFR-COM-3**: Schema migration database lokal mendukung backward compatibility — user yang upgrade dari versi lama tidak kehilangan data atau perlu re-onboard.
- **NFR-COM-4**: Export/Import format CSV stabil — file CSV dari versi lama tetap bisa diimport ke versi baru.

### Maintainability

- **NFR-MAI-1**: Codebase dapat di-setup dari nol oleh Irvine dalam ≤30 menit dengan README yang up-to-date.
- **NFR-MAI-2**: Coverage unit test untuk capture parser, kategorisasi, dan budget calculation ≥70%.
- **NFR-MAI-3**: Build & deploy mobile ke test device <5 menit (CI/CD).
- **NFR-MAI-4**: Architectural decisions terdokumentasi sebagai ADR (Architecture Decision Record) di repo.
- **NFR-MAI-5**: Dependency baru hanya ditambahkan setelah evaluasi: maintenance status, size, security track record, dan justifikasi tertulis.

### Integration (Phase 2+)

- **NFR-INT-1**: OCR provider abstracted — bisa swap antara on-device ML Kit, Tesseract, atau cloud (Google Vision) lewat configuration tanpa code change major.
- **NFR-INT-2**: Cloud sync provider abstracted — bisa swap antara Supabase, Firebase, atau custom backend lewat repository pattern.
- **NFR-INT-3**: Notification Listener parser modular per app (GoPay, OVO, DANA, ShopeePay, bank apps) — penambahan parser baru tidak butuh perubahan core logic.








