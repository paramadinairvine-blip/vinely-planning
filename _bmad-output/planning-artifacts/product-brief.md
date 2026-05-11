---
project: 'Vinely'
projectCodename: 'Money_Manager'
author: 'Irvine'
date: '2026-05-10'
type: 'product-brief'
mode: 'personal-first'
inputDocuments:
  - _bmad-output/planning-artifacts/prd.md
  - _bmad-output/brainstorming/brainstorming-session-2026-05-10-1104.md
---

# Product Brief: Vinely

> Aplikasi pencatatan keuangan pribadi yang dibangun pertama untuk diri sendiri,
> dirancang agar dapat bermanfaat untuk orang lain bila terbukti berhasil.

---

## Executive Summary

**Vinely** adalah aplikasi pencatatan keuangan pribadi mobile-first untuk Android, dibangun oleh Irvine — pertama untuk dirinya sendiri, dirancang untuk dapat di-share bila terbukti bermanfaat. Vinely lahir dari pertanyaan sederhana: *"kenapa saya selalu bingung uang saya pergi kemana?"*

Aplikasi ini menyelesaikan masalah **buta finansial** — kondisi di mana saldo selalu pas-pasan tanpa kita sadar penyebabnya, total kekayaan tidak terlihat utuh, dan keputusan keuangan dibuat sambil menebak. Aplikasi sejenis sudah banyak (Money Lover, BukuKas, Finansialku, dll.) namun gagal mempertahankan konsistensi pengguna karena friksi pencatatan terlalu tinggi. Tanpa konsistensi → tidak ada data → tidak ada kesadaran.

Vinely menggabungkan tiga hal yang seringkali tersedia terpisah di app lain: **pencatatan friksi-nol** (text natural language, foto struk, auto-detect notif e-wallet), **visibility yang bermakna** (kemana uangmu pergi, dalam visual yang jujur), dan **insight yang mendewasakan** (bukan menggurui, tapi membantu mata terbuka). Semua dirancang dari nol untuk konteks Indonesia — multi e-wallet native, kategori lokal, bahasa default Indonesia, privacy-first dengan local storage.

---

## The Problem

Setiap akhir bulan, banyak orang mengalami pola yang sama:

- 💸 Saldo bank atau e-wallet tipis-tipis menjelang gajian, tidak tahu kenapa
- 🤷 Punya 4-7 wallet (cash, BCA, GoPay, OVO, ShopeePay, kartu kredit), tapi tidak tahu total kekayaan bersih
- 😩 Pernah mencoba aplikasi keuangan, tapi berhenti dalam 2 minggu karena terlalu ribet untuk catat tiap transaksi
- 📊 Ingin tahu pengeluaran per kategori, tapi data tidak terkumpul karena pencatatan tidak konsisten
- 🤔 Saat mau ambil keputusan keuangan (beli sesuatu, naikkan tabungan, cut langganan), terpaksa menebak karena tidak punya gambaran utuh

Akar masalahnya bukan kurangnya alat — alat sudah banyak. Akar masalahnya adalah **friksi pencatatan**. Bila mencatat butuh 30 detik tap-tap-pilih-dropdown, otak akan menolak setelah 2 minggu. Tanpa konsistensi, semua aplikasi keuangan jadi sama tidak bergunanya seperti tidak punya aplikasi sama sekali.

---

## The Solution

Vinely dirancang dengan satu prinsip: **konsistensi pencatatan adalah prasyarat kesadaran finansial**. Karenanya, segala keputusan UX di Vinely diukur dari pertanyaan: *"apakah ini menambah atau mengurangi friksi?"*

**Pencatatan se-mudah napas:**
- Text natural language: ketik `kopi 25rb` → tercatat dalam 7 detik
- Foto struk: jepret → AI ekstrak total/tanggal/kategori
- Bulk OCR: kumpulkan struk seminggu, foto sekaligus
- (Phase 2) Auto-detect notif GoPay/OVO/dll. → suggest transaksi tinggal konfirmasi

**Visibility yang jujur:**
- Total kekayaan bersih di home (aset minus hutang, lintas semua wallet)
- Top kategori pengeluaran bulan ini, dengan delta vs bulan lalu
- Sisa saldo yang masih bisa dipakai sampai income berikutnya

**Insight yang mendewasakan:**
- Laporan bulanan otomatis — bukan lapor angka, tapi cerita
- Pattern detection (Phase 2): *"makan luar naik 32%, pemicu: weekend kafe"*
- Tone informasional, bukan menggurui. Vinely tidak menyuruh — Vinely menampilkan, user yang memutuskan.

---

## What Makes This Different

Vinely bukan inovasi terobosan. Vinely adalah **eksekusi dengan tiga pilihan jelas** yang sering tidak diambil aplikasi sejenis:

1. **Indonesia-first, bukan adaptasi Barat** — Default kategori, wallet (GoPay, OVO, DANA, BCA, BRI, dll.), bahasa, dan konteks adalah Indonesia. Phase 2 akan punya zakat tracker, kondangan/amplop tracker, dan THR planner sebagai first-class concept.

2. **No-judgment, no-guilt UX** — Banyak app keuangan pakai red alerts, guilt trips, nagging. Riset menunjukkan ini menurunkan retensi untuk pengguna anxious. Vinely menolak pattern ini eksplisit: "tidak tercatat" sebagai status valid, banner ringan bukan merah, insight informasional bukan menggurui.

3. **Privacy & local-first** — Aplikasi MVP berfungsi 100% offline tanpa registrasi atau email. Data finansial dienkripsi di device. Cloud sync menjadi opt-in di Phase 2, bukan keharusan. Pattern ini umum di tools developer (Obsidian, Logseq) tapi jarang di aplikasi keuangan.

Diferensiasi Vinely bukan teknologi — semua teknologi sudah ada. Diferensiasinya adalah **siapa pemiliknya, bagaimana suaranya, dan apa yang dirasakan saat dipakai**.

---

## Who This Serves

**Primary user (Phase 1): Irvine sendiri**
- Solo developer Indonesia, late-20s, mobile-first
- Multi-wallet user (cash, BCA, GoPay, OVO, kartu kredit)
- Pernah coba 2-3 aplikasi keuangan, semua gagal di tengah jalan karena friksi
- Tantangan utama: konsistensi pencatatan dan kesadaran finansial

**Secondary user (Phase 2-3): Lingkaran terdekat Irvine**
- 5-10 orang teman/keluarga yang mengalami pola buta finansial yang sama
- Non-developer, butuh app yang "tinggal pakai"
- Akan dibukakan akses bila MVP terbukti berhasil dirinya sendiri

**Bukan target Vinely (clarity penting):**
- Pekerja UMKM (BukuKas lebih cocok)
- Investor aktif yang butuh portfolio tracking real-time (apps lain lebih cocok)
- User yang prefer cloud-first dengan tim besar (Wallet by Budgetbakers, dll.)

---

## Success Criteria

Karena ini personal-first project, sukses tidak diukur dalam revenue atau user growth, tapi dalam **perubahan perilaku & kesadaran finansial**.

**Phase 1 (Personal — 0-3 bulan):**
- Irvine konsisten catat ≥80% transaksi nyatanya selama 30 hari berturut-turut
- Irvine bisa menjawab "kemana uang gue habis bulan ini" dalam <30 detik membuka app
- Irvine mengidentifikasi minimal 2 area "bocor halus" yang sebelumnya tidak disadari

**Phase 2 (Validation — 3-6 bulan):**
- Irvine telah membuat ≥1 keputusan finansial signifikan berdasarkan data Vinely (cut langganan, tambah tabungan, atau menunda pembelian impulsif)
- Waktu rata-rata input transaksi <10 detik

**Phase 3 (Sharing — 12+ bulan, opsional):**
- Bila Vinely matang, share ke 5-10 orang lingkaran terdekat
- Minimal 30% dari early sharers tetap pakai setelah 30 hari
- Bukan fokus akuisisi, tapi membantu yang mengalami pain yang sama

---

## Scope

**In scope (MVP, Phase 1):**
- Capture transaksi: text natural language, foto struk OCR, bulk OCR, lump-sum entry
- Multi-wallet management (cash, ≥2 bank, ≥3 e-wallet, kartu kredit)
- Transfer antar wallet (anti double-counting)
- Dashboard kekayaan bersih, breakdown per wallet
- Kategorisasi pengeluaran (default + custom)
- Laporan bulanan dasar (top 5 kategori, vs bulan lalu)
- Local-first storage encrypted, no signup
- Android, satu platform

**Out of scope (Phase 2+):**
- iOS port, web companion, cloud sync
- Auto-detect notifikasi e-wallet/SMS bank
- AI insight bulanan, voice input
- Goal tracker, budget alert, forecast saldo
- Konteks Indonesia ekstra (zakat, kondangan, THR) — Phase 2
- Multi-user / sharing wallet — Phase 3
- Investment tracking, AI Coach — Phase 3

**Tech default:** Flutter + Drift (encrypted SQLite) + Google ML Kit (OCR on-device).

**Effort target:** 8-12 minggu part-time untuk MVP. Bukan komitmen keras — solo dev project.

---

## Vision (2-3 tahun ke depan)

Bila Vinely sukses, dunia user-nya terlihat seperti ini:

> *"Setiap kali mau ambil keputusan keuangan — beli laptop baru, naikkan tabungan, mau atau tidak ke kondangan minggu ini — saya buka Vinely sebentar dan langsung tahu kondisi & arah uang saya. Saya bisa bilang 'iya' atau 'tidak' dengan mata terbuka, bukan menebak-nebak."*

Bila di-share ke orang lain dan jadi bermanfaat:

> *"Mungkin ada beberapa orang Indonesia yang dulu sama-sama bingung kemana uang habis, sekarang punya cermin yang ramah untuk lihat keuangannya. Bukan app yang menggurui. Bukan app yang menjual data mereka. Hanya alat yang membuat mereka lebih sadar — sadar adalah langkah pertama untuk bijak."*

Vinely tidak bermimpi jadi unicorn. Vinely bermimpi jadi **alat yang dipakai dengan tenang setiap hari** oleh sekumpulan orang yang merasa terbantu.

---

## Status & Cara Terlibat

**Status saat ini:** Fase planning lengkap (PRD + UX awal). Coding belum dimulai.

**Bila Anda baca ini dan tertarik:**
- 💬 **Punya feedback?** Saya senang dengar — apa yang masuk akal, apa yang aneh
- 🧪 **Mau jadi early sharer (Phase 2-3)?** Sebut saja, saya akan invite saat siap
- 🛠️ **Punya pengalaman bangun finance app?** Saran tech atau gotcha apapun sangat welcome
- 🎨 **Punya skill desain?** Saya solo dev, bantuan UX selalu berguna

**Filosofi saya:** Vinely dibangun dengan niat tulus, bukan target IPO. Bila bermanfaat, syukur. Bila tidak, setidaknya saya sendiri terbantu.

— Irvine

---

# LLM Distillate (Token-Efficient Version)

> Untuk feed ke AI agent saat coding atau iterasi. Padat, no fluff.

```yaml
project: Vinely
codename: Money_Manager
type: personal-finance-tracker
context: personal-first, share-optional
platform: Android-only (MVP+P2), iOS Phase 3 opsional, Web Phase 2 opsional
tech_default: Flutter + Drift (SQLite+SQLCipher) + Google ML Kit (OCR on-device)

vision: |
  Bantu user keluar dari "buta finansial" → kesadaran finansial yang lahir dari data.
  Bukan tracker, tapi cermin yang membantu user buat keputusan dengan mata terbuka.

three_pillars:
  - friksi_nol: |
      Capture multi-modal (text NL, foto OCR, bulk OCR, lump-sum, voice P2,
      auto-detect notif/SMS P2). Target waktu capture <10 detik. Konsistensi =
      prasyarat kesadaran.
  - visibility_bermakna: |
      Net worth lintas wallet, breakdown kategori, sisa-sampai-gajian.
      3 pertanyaan core dijawab <30 detik membuka app:
      (1) total kekayaan bersih, (2) total pengeluaran bulan ini + top kategori,
      (3) sisa yang bisa dipakai.
  - insight_mendewasakan: |
      Tone non-judgmental, no-guilt. Pattern detection P2: "naik 32%, pemicu X".
      Vinely menampilkan data, user yang memutuskan.

differentiators:
  - Indonesia-first: |
      Default kategori, wallet (GoPay/OVO/DANA/BCA/BRI/dll), bahasa, konteks.
      P2: zakat, kondangan, THR sebagai first-class.
  - no_judgment_ux: |
      "Tidak tercatat" status valid. Banner ringan bukan merah. Strict mom mode
      sebagai opt-in, bukan default.
  - privacy_local_first: |
      MVP 100% offline, no signup. Encrypted SQLite (AES-256). Cloud sync P2 opt-in.
      Tidak ada data finansial ke pihak ketiga tanpa consent.

mvp_capabilities: # 8 core
  - capture_text_nl + foto_ocr + bulk_ocr + lump_sum_entry
  - multi_wallet (cash + ≥2 bank + ≥3 e-wallet + kartu kredit)
  - transfer_antar_wallet (anti-double-counting)
  - dashboard_net_worth + breakdown_per_wallet
  - kategorisasi_manual (default+custom) + tag bebas
  - laporan_bulanan_dasar (top 5, vs prev month)
  - local_first_storage encrypted, no signup
  - single_platform Android

phase_2:
  - auto_detect notif e-wallet & SMS bank (Android only)
  - voice_input
  - web_companion + cloud_sync (opt-in)
  - ai_insight_bulanan + forecast saldo
  - goal_tracker + budget_alert
  - konteks_indonesia (zakat/kondangan/THR)
  - smart_auto_categorization (on-device ML)

phase_3:
  - sharing 5-10 orang lingkaran
  - multi_user / family_wallet
  - ai_coach 24/7
  - investment_tracking
  - e2e_encrypted_sync

success_metrics_phase_1:
  konsistensi_30hari: ≥80% coverage transaksi
  visibility_3pertanyaan: <30 detik dijawab
  bocor_halus_terdeteksi: ≥2 area
  capture_waktu_avg: <10s text, <15s foto

constraints:
  performance:
    cold_start: <2s Android mid-range
    capture_e2e: <5s text, <10s foto OCR
    dashboard_render: <1s untuk 1000+ transaksi
  security:
    encryption_at_rest: AES-256 (SQLCipher)
    no_pii_to_third_party: granular consent
    permission_just_in_time: tidak all-at-once di onboarding
  privacy:
    uu_pdp_compliance: delete-my-data ≤24h
    analytics_pii_free: event tanpa konten
    no_sdk_to_transaction_data: whitelist crash-only
  reliability:
    crash_free_session: ≥99% MVP, ≥99.5% P2
    no_data_loss: write-through local first
    backup: weekly + every >50 trx, encrypted ke Google Drive

design_principles:
  1. friksi_nol_selalu_menang (bila trade-off, pilih friksi rendah)
  2. no_judgment_no_guilt (tampilkan, jangan menggurui)
  3. privacy_by_default (local-first, opt-in cloud)
  4. indonesia_first (bukan adaptasi Barat)
  5. reflection_over_reaction (data > suruh tindakan)

scoping_discipline:
  - no_feature_mid_mvp (ide baru → backlog P2)
  - mvp_done_eq_mvp_done (8 capability core, ship dulu)
  - dogfood_30hari (sebelum invest P2)
  - reevaluate_with_data (setelah 30 hari, drop yang tidak terpakai)

target_user:
  primary: |
    Irvine — solo dev Indonesia, late-20s, mobile-first, multi-wallet,
    drop-off dari 2-3 app keuangan sebelumnya
  secondary_p2_p3: |
    Lingkaran terdekat 5-10 orang, non-dev, butuh tinggal-pakai
  excluded:
    - umkm (BukuKas lebih cocok)
    - investor_aktif_realtime
    - user_cloud_first_dengan_tim_besar

resource:
  team: solo developer (Irvine)
  effort_mvp: 8-12 minggu part-time (target, bukan komitmen)
  budget_op_mvp: <Rp 100rb/bulan
```

---

**End of Brief.**
