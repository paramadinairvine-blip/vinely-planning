---
stepsCompleted: ['step-01-init', 'step-02-discovery', 'step-03-core-experience', 'step-04-emotional-response', 'step-05-inspiration', 'step-06-design-system', 'step-07-defining-experience', 'step-08-visual-foundation', 'step-09-design-directions', 'step-10-user-journeys', 'step-11-component-strategy', 'step-12-ux-patterns', 'step-13-responsive-accessibility', 'step-14-complete']
workflowComplete: true
completedDate: '2026-05-10'
inputDocuments:
  - _bmad-output/planning-artifacts/prd.md
  - _bmad-output/brainstorming/brainstorming-session-2026-05-10-1104.md
project: 'Vinely'
projectCodename: 'Money_Manager'
---

# UX Design Specification — Vinely

**Author:** Irvine
**Date:** 2026-05-10
**App name:** Vinely
**Project codename:** Money_Manager

---

<!-- UX design content will be appended sequentially through collaborative workflow steps -->

## Executive Summary

### Project Vision

Vinely adalah aplikasi pencatatan keuangan pribadi Android yang mengubah pencatatan keuangan dari "PR" menjadi gerakan reflex yang ringan. Visi UX-nya: setiap tap, setiap ketukan, setiap tampilan — dirancang untuk **menambah konsistensi pencatatan**, karena konsistensi adalah prasyarat kesadaran finansial. Pengguna tidak datang ke Vinely untuk "belajar atur uang"; mereka datang untuk *melihat dengan jelas* kemana uangnya pergi, sehingga bisa ambil keputusan dengan kepala dingin.

### Target Users

**Primary User (Phase 1) — Irvine:**
Solo developer Indonesia, late-20s, mobile-first daily user. Multi-wallet (cash, BCA, GoPay, OVO, kartu kredit). Domain knowledge UX tinggi (paham anti-pattern). Tantangan inti: konsistensi pencatatan dan kesadaran finansial. Sudah drop-off dari 2-3 aplikasi keuangan karena friksi terlalu tinggi.

**Secondary User (Phase 2-3) — Lingkaran Terdekat:**
5-10 orang non-developer, pengguna Android umum. Familiar dengan WhatsApp dan e-wallet, tapi belum pernah konsisten pakai aplikasi keuangan. Toleransi friksi lebih rendah dari Irvine — onboarding harus se-mulus mungkin.

**Bukan Target Vinely:**
- Pengguna UMKM/bisnis (BukuKas dan sejenisnya lebih cocok)
- Investor aktif yang butuh portfolio tracking real-time
- Pengguna yang prefer cloud-first dengan data siap di-share antar tim

### Key Design Challenges

1. **Friksi pencatatan adalah taruhan utama.** Setiap detik tambahan dalam alur capture menurunkan probabilitas konsistensi 30 hari. Target: text capture <10 detik, foto OCR <15 detik. Setiap keputusan UX harus dijawab dengan: *"apakah ini menambah atau mengurangi friksi?"*

2. **Tone non-judgmental sebagai disiplin desain.** Mayoritas aplikasi fintech menggunakan red alerts, guilt trips, dan nagging — pattern yang mengusir pengguna anxious. Vinely menolak ini secara eksplisit. Banner ringan, bukan merah. "Tidak tercatat" sebagai status valid. Insight informasional, bukan menggurui. *Disiplin ini harus terasa di setiap copy, warna, dan transisi.*

3. **Multi-modal capture yang koheren.** Text NL, foto OCR, lump-sum, (Phase 2) voice, auto-detect notif — semua harus terasa **satu aplikasi**, bukan kumpulan fitur. User tidak boleh bingung mode mana yang harus dipakai kapan.

4. **Visibility tanpa overwhelm.** 3 pertanyaan core (kekayaan bersih, total bulan ini, sisa-sampai-gajian) harus terjawab <30 detik. Tapi dashboard tidak boleh jadi seperti pesawat tempur — kepadatan info harus dibalut clarity yang tenang.

5. **Onboarding nol-friction.** No signup, no email, sub-90 detik dari install ke transaksi pertama. Wallet wizard harus terasa membantu, bukan birokratis.

6. **Backfill experience yang supportive.** Saat user lupa catat 5 hari, banyak app keuangan bikin user merasa "gagal". Vinely harus terasa supportive — banner ringan, bulk OCR mudah, "tidak tercatat" valid.

7. **Konteks Indonesia secara native.** Bukan adaptasi terjemahan dari produk Barat. Multi e-wallet (GoPay, OVO, DANA, ShopeePay) sebagai first-class. Phase 2: zakat, kondangan, THR sebagai konsep first-class (bukan add-on lokal).

### Design Opportunities

1. **Conversational capture sebagai differensiator.** Saat aplikasi lain memaksa user isi 5 field, Vinely menerima `kopi 25rb`. Ini bukan teknologi terobosan, tapi pilihan UX yang konsisten — perlu dirancang agar terasa natural, bukan gimmick.

2. **Tone of voice yang membedakan.** Copy Vinely harus terasa seperti **teman yang baik**: jujur, hangat, tidak menggurui, tidak berlebihan. Microcopy adalah battleground utama — setiap tooltip, error message, dan empty state adalah kesempatan menampilkan philosophy.

3. **Empty states sebagai delight moment.** Mayoritas aplikasi keuangan punya empty states yang dingin atau panik. Vinely bisa pakai empty states sebagai welcome moment, onboarding mikro, atau cermin yang ramah.

4. **Notification yang dinanti, bukan diabaikan.** Daily reminder ringan ("Belum catat hari ini, tap untuk lanjut"), bukan alarm. Quiet hours respected. Frequency cap. Notification yang diabaikan = trust yang hilang.

5. **Settings minimum, advanced tersembunyi.** Default harus pas untuk 90% kasus. Advanced features ada tapi di balik "More" — tidak menampar pengguna baru.

6. **Visual style tenang, bukan korporat.** Indonesia-first, tone hangat. Bukan biru bank-style yang dingin. Mungkin earth tones, mungkin warna alam — kita akan eksplorasi di Visual Foundation step.

7. **Reflektif, bukan reaktif.** Animasi minimal di flow utama (capture). Animasi lebih ada di laporan bulanan (memberi rasa "merenung sejenak"). Visual rhythm membentuk psikologi pengguna.

## Core User Experience

### Defining Experience

**Core User Action:** Mencatat satu transaksi keuangan, sederhana mungkin, dengan hasil yang akurat.

Bila satu interaksi ini gagal terasa effortless, semua fitur lain tidak relevan. Bila pencatatan terasa "PR", user tidak akan konsisten — dan tanpa konsistensi, data tidak terkumpul, dashboard kosong, insight tidak bisa lahir, kesadaran tidak tumbuh. Jadi inilah satu domino yang harus dijatuhkan: **capture transaksi se-mudah napas**.

**The Defining Experience:**
> Pukul 14.30, di tengah rapat, Irvine baru tap kopi 28rb di GoPay. Dia buka Vinely. Type `kopi 28k` di textbox. App parse → kategori "Makan & Minum", wallet "GoPay" (last-used). Tap centang. **6 detik. Selesai.** Kembali ke rapat tanpa kehilangan flow.

Bila ini terasa effortless 30 hari berturut-turut, Vinely sudah menang.

### Platform Strategy

**Platform: Android-only (MVP & Phase 2). iOS Phase 3 opsional. Web Phase 2 opsional.**

| Pertimbangan | Keputusan |
|--------------|-----------|
| Form factor | Mobile portrait, touch-first |
| Orientation | Portrait primary; landscape graceful (tidak prioritas) |
| Offline | **Wajib 100% functional offline**; sync (Phase 2) opt-in |
| Hardware capabilities | Camera (OCR), biometric (lock), notification listener (Phase 2) |
| One-handed use | Critical — capture flow harus bisa one-thumb |
| Reachability | Action bar di area thumb-friendly (bottom area), bukan top |
| Min Android | API 24 (Android 7.0) — coverage ≥95% pengguna aktif Indonesia |

**Implikasi UX:**
- Bottom navigation > top nav (thumb reachability)
- FAB atau persistent bottom action untuk capture (paling sering)
- Settings di top kanan (jarang dipakai, OK kalau perlu reach)
- Modal sheet > full-screen modal (less context loss)
- Haptic feedback untuk konfirmasi krusial (capture saved)
- Status bar warna sesuai screen (immersive)

### Effortless Interactions

Daftar interaksi yang **harus terasa zero-thought**:

1. **Membuka app & langsung capture** — App buka di home (atau langsung capture screen kalau via widget), tidak ada loading screen, tidak ada login. Tap textbox, ketik, save. Total <10 detik.

2. **Auto-parse natural language** — `kopi 25rb`, `bensin 50k`, `gajian 5jt`, `transfer 100rb ke GoPay`. App harus paham intent, suffix unit, dan suggest kategori/wallet tanpa user pikir.

3. **Foto struk → transaksi tercatat** — Tap kamera, jepret, tunggu 3 detik, konfirmasi, save. Tidak perlu pilih kategori (auto), tidak perlu input merchant (extracted), tidak perlu tanggal (extracted).

4. **Wallet wizard onboarding** — Default Indonesia sudah ada (Cash, BCA, GoPay, OVO, dll.). Toggle aktif, isi saldo awal, selesai. Skip wallet wizard juga harus oke (tambah belakangan).

5. **Lihat 3 angka penting** — Saat buka home, dalam <2 detik mata user harus nemu: total kekayaan bersih, total pengeluaran bulan ini, sisa-sampai-gajian. Tidak perlu scroll, tidak perlu tap.

6. **Transfer antar wallet** — Pilih wallet asal, pilih wallet tujuan, isi jumlah, save. Bukan transaksi income/expense, tidak ada konfirmasi double-counting yang membingungkan.

7. **Backfill saat lupa beberapa hari** — App detect gap, banner ringan menawarkan bantuan, user pilih: foto bulk struk, lump-sum, atau skip. Tidak ada guilt trip.

### Critical Success Moments

Momen yang **menentukan apakah user tetap pakai atau drop**:

1. **First Capture (Detik 0-90 setelah install)**
   *"Bisa nggak gue catat transaksi pertama dalam <10 detik tanpa signup?"*
   - Bila YA → user merasa "wah, ringan banget", trust naik
   - Bila TIDAK → drop-off rate tinggi, user kembali ke pattern lama

2. **Day 7 Streak (Minggu Pertama)**
   *"Gue masih ingat catat ya tiap hari?"*
   - Trigger: daily reminder ringan → user balik ke app → capture cepat
   - Bila gap >2 hari → flag risk drop-off
   - Win moment: streak 7 hari + lihat data terbentuk = "wah, ada datanya nih"

3. **First Monthly Reflection (Day 30+)**
   *"Bulan pertama selesai, gue bisa lihat apa?"*
   - User buka laporan, lihat top kategori, breakdown wallet
   - **Aha moment**: "Wah, kopi 412rb sebulan?!" atau sejenisnya
   - Critical karena ini "ROI moment" — user merasa effort 30 hari berbayar

4. **First Decision Influenced by Data (Bulan 1-3)**
   *"Gue ambil keputusan keuangan berdasarkan data Vinely"*
   - Cut langganan, ubah pola spending, naikkan tabungan, dll.
   - Ini adalah validasi sukses Phase 1 — Vinely **merubah perilaku**, bukan cuma tracking

5. **Recovery After Gap (Saat lupa catat 3-5 hari)**
   *"App ngajak balik tanpa bikin gue ngerasa gagal"*
   - Banner ringan, opsi bulk OCR, lump-sum, skip
   - Bila terasa supportive → user balik
   - Bila terasa guilt-trip → user uninstall

### Experience Principles

Lima prinsip yang akan **menjadi tolok ukur setiap keputusan UX selanjutnya**:

1. **Sub-10-Second Default** — Tidak ada tugas inti yang butuh >10 detik. Bila ada, kita re-design atau pindahkan ke alur sekunder. *Question: "Berapa detik ini memakan?"*

2. **No Guilt, Ever** — Tidak ada copy, warna, atau interaksi yang membuat user merasa gagal. "Tidak tercatat" valid. Streak putus tidak ditampilkan dengan merah. *Question: "Apakah ini terasa supportive atau menghakimi?"*

3. **Show, Don't Tell** — Vinely tidak menyuruh, Vinely menampilkan. Insight informasional, bukan instruksi. User yang memutuskan tindakan. *Question: "Apakah ini menampilkan data atau menyuruh user?"*

4. **Indonesia by Default** — Bahasa, kategori, wallet, copy semuanya Indonesia-first. Bukan adaptasi terjemahan. *Question: "Apakah ini terasa untuk user Indonesia atau user umum?"*

5. **Quiet by Default, Loud When Needed** — Animasi minimal di flow inti (capture). Animasi lebih kaya di laporan bulanan (saat user perlu "merenung sejenak"). *Question: "Apakah ini noise atau signal?"*

## Desired Emotional Response

### Primary Emotional Goals

Saat user pakai Vinely, kami ingin mereka merasakan **dua emosi inti** yang biasanya sulit dirasakan saat berurusan dengan keuangan:

1. **Tenang (Calm)** — Bukan dingin, bukan kosong. Tenang yang lahir dari rasa "saya tahu dimana posisi saya". Lawan dari cemas finansial, lawan dari panik akhir bulan. Vinely harus terasa seperti **menyalakan lampu di ruang gelap** — bukan alarm yang bikin berdebar.

2. **Sadar (Clear-eyed)** — Mata terbuka tanpa rasa bersalah. User melihat data keuangannya secara jujur, tidak terdistorsi oleh shame atau denial. *Bukan "Vinely menghakimi saya", tapi "Vinely membantu saya melihat diri sendiri."*

Bila user menutup app, perasaan yang harus tertinggal:
*"Saya tahu kondisi saya. Saya bisa ambil keputusan."*

### Emotional Journey Mapping

| Stage | Emotion yang Diinginkan | Emotion yang Dihindari |
|-------|------------------------|------------------------|
| **Pertama install** | Penasaran ringan, tidak ditekan untuk komitmen | Skeptis, was-was di-spam |
| **Onboarding (90 detik pertama)** | Lega ("loh, mudah ya?") | Capek, bingung, "kapan selesainya?" |
| **First capture** | Surprise positif ("cuma 7 detik?") | Frustrasi, "kok ribet" |
| **Daily capture (rutin)** | Effortless, hampir reflex, tidak terasa beban | Wajib, tugas, ngebebanin |
| **Lupa catat 1-2 hari** | Santai ("ya udah, balik aja") | Gagal, malu, guilty |
| **Lupa catat 5+ hari (gap)** | Diberdayakan ("ada cara mudah balik") | Jera, "udah males buka lagi" |
| **First monthly reflection** | Aha moment + pemberdayaan ("oh ternyata...") | Shock, malu, defensive |
| **Setelah ambil keputusan dari data** | Confident, dewasa, mature | Reaktif, impulsif |
| **Kembali ke app setelah jeda** | Welcome home, no-judgment | Ditegur, "kemana aja?" |

### Micro-Emotions

State emosional halus yang **menentukan apakah user kembali atau drop**:

| Wajib Ada | Wajib Dihindari |
|-----------|------------------|
| **Confident** — "saya yakin angkanya akurat" | Skeptical — "datanya bener gak ya?" |
| **Trust** — "data saya aman, ini app gue sendiri" | Suspicious — "kok minta permission ini?" |
| **Accomplishment** — saat streak/laporan | Frustration — saat capture lambat/error |
| **Delight ringan** — saat OCR berhasil, microcopy hangat | Overwhelmed — saat dashboard ramai |
| **Belonging** — terasa "untuk orang Indonesia" | Alienation — "kenapa pakai Mr/Mrs?" |
| **Curiosity** — "mau lihat data lebih dalam" | Anxiety — "takut lihat angka" |
| **Lightness** — terasa ringan dipakai | Heaviness — terasa berat seperti pekerjaan |

### Design Implications

Bagaimana emotion target diterjemahkan jadi keputusan UX konkret:

| Emotion Target | UX Decision | Anti-Pattern yang Dihindari |
|----------------|-------------|------------------------------|
| **Tenang** | Animasi minimal di flow inti, palet warna soft (earth tones, bukan saturasi tinggi), spacing nyaman, white space dipakai dengan sengaja | Konfetti berlebihan, warna neon, padat info |
| **Sadar** | Visualisasi data jujur (bukan flatter), insight informasional ("kategori X naik 32%"), drill-down tersedia | Sugar-coating ("bagus banget!" saat ngga juga), generic positive affirmation |
| **Effortless / Lightness** | Sub-10s capture, smart defaults, last-used memory, haptic feedback halus saat save | Multi-step wizard untuk hal sederhana, tap berlebihan |
| **No Guilt** | Banner ringan bukan merah, "tidak tercatat" sebagai status valid, copy supportive saat gap | Red alerts, exclamation marks ("BUDGET TERLAMPAUI!!!"), red dashboards |
| **Trust** | Privacy-first di onboarding ("data tetap di HP"), permission just-in-time, transparency log | Cloud-first paksa, permission banyak di awal, dark patterns |
| **Belonging (Indonesia)** | Bahasa hangat Indonesia, kategori familiar (warteg, kondangan, dll. Phase 2), wallet native | Terjemahan kaku, "transaction" instead of "transaksi" |
| **Calm during reflection** | Animasi lebih ada di laporan (scrolling smooth, chart fade-in), tone meditatif | Rapid-fire data, ringkas semua di 1 layar yang penuh |

### Emotional Design Principles

Lima prinsip emosional yang **harus dijaga konsisten**:

1. **Hospitable, Not Salesy** — Vinely seperti tuan rumah yang ramah, bukan sales yang mengejar engagement. Tidak ada "Selamat! Anda telah catat 7 transaksi!" yang gimmicky. Penghargaan halus, sadar diri.

2. **Light Touch, Not Heavy Hand** — Setiap interaksi terasa ringan. Microcopy pendek dan jujur. Tidak ada "Untuk melanjutkan, harap konfirmasi bahwa Anda...". Hanya "Yakin?" cukup.

3. **Mirror, Not Judge** — Vinely menampilkan data apa adanya, tidak mengkategorikan baik/buruk. *"Kopi 412rb bulan ini"* bukan *"Wah, boros banget!"*. User yang menafsirkan, user yang memutuskan.

4. **Quiet Moments Matter** — Empty states, loading states, dan transitions adalah ruang emosional. Daripada spinner generik, kita pakai messages yang manusiawi. *"Lagi proses struk..."* > "Loading..."

5. **Hangat Indonesia, Bukan Korporat** — Tone yang mengingatkan teman dekat, bukan customer service bank. Bahasa Indonesia yang natural (bukan gaul berlebihan, bukan formal kaku). Pakai "kamu" atau bahkan tidak pakai pronoun secukupnya.

## UX Pattern Analysis & Inspiration

### Inspiring Products Analysis

Empat aplikasi sebagai sumber inspirasi utama Vinely, dipilih karena beberapa diantaranya selaras dengan dua emosi inti (**Tenang & Sadar**) dan sebagian lagi sebagai pembanding negatif untuk anti-pattern.

#### 1. Things 3 (To-do app, iOS/Mac)

**Apa yang bisa kita pelajari:**
- **Quiet visual rhythm** — banyak white space, tipografi yang tenang, animasi transisi yang lembut
- **Fast capture (Magic Plus button)** — input task <3 detik, paling friksi rendah di kategori
- **Empty states sebagai welcome moment**, bukan kekosongan
- **No gamification gimmicks** — tidak ada streak, badge, atau celebration berlebihan
- **Hospitable copy** — pendek, hangat, tidak menggurui

**Untuk Vinely:** Capture flow Vinely harus berasa Things-3-level smooth. White space sebagai pernyataan, bukan ruang kosong. Empty states sebagai delight, bukan placeholder.

#### 2. WhatsApp (Messaging, Universal Indonesia)

**Apa yang bisa kita pelajari:**
- **Familiarity Indonesia** — semua orang sudah kenal, bahasa terasa natural
- **Super low-friction text input** — buka, ketik, kirim. <3 detik
- **Reply tap-and-hold pattern** — discoverable tapi tidak menonjol
- **Read receipts halus** — informasi tanpa "loud"
- **Stickers/emoji native Indonesia** — feel hangat tanpa lebay

**Untuk Vinely:** Bahasa & tone harus terasa se-natural WhatsApp. Capture textbox harus sefamiliar mengetik chat. Tidak ada yang "bikin mikir" cara pakainya.

#### 3. Spotify (terutama Wrapped & Empty States)

**Apa yang bisa kita pelajari:**
- **Wrapped (yearly recap)** — model storytelling data yang shareable, tidak cringe
- **Daily Mix** — algoritmik tapi terasa personal, bukan generic
- **Empty playlist states** — invite to action dengan tone hangat
- **Color palette per artist/playlist** — cara kategorisasi visual yang tidak korporat

**Untuk Vinely:** Monthly reflection harus terasa mirip Wrapped — storytelling, bukan laporan kering. Personal touch (nama merchant favorit, kategori top, dll.) yang contextual.

#### 4. Notion (Productivity, Cross-platform)

**Apa yang bisa kita pelajari:**
- **Slash command interface** — power user friendly, beginner tetap bisa
- **No mandatory account untuk explore** — banyak fitur bisa dipakai tanpa login (di desktop)
- **Empty pages punya hint, tidak kosong**
- **Tone microcopy** — friendly, ringan ("Type / for commands")
- **Block-based interaction** — flexible, tidak kaku

**Untuk Vinely:** Capture textbox bisa belajar dari Notion's natural-language input. Microcopy yang short and friendly. No-signup philosophy yang konsisten.

#### 5. Apple Wallet (Reference Visual untuk Fintech UX)

**Apa yang bisa kita pelajari:**
- **Card metaphor** — wallet sebagai kartu yang stack, intuitif
- **Glance value** — saldo terlihat tanpa tap berlebihan
- **Animasi halus saat tap card** — celebration yang tidak lebay
- **Privacy-first messaging** ("Your transaction history is end-to-end encrypted...")
- **Minimal chrome** — tidak ada nav bar berlebihan

**Untuk Vinely:** Multi-wallet visualization bisa belajar dari "card stack" pattern. Dashboard glance value seperti Wallet — saldo penting muncul tanpa harus tap.

### Apps as Anti-Pattern Reference (What NOT to Do)

#### Indonesian Banking Apps (BCA Mobile, BRImo, dll.)

**Apa yang dihindari:**
- Dashboard padat banner promo & kartu kredit yang agresif
- Permission request banyak di awal tanpa konteks
- Alur transfer yang panjang & teknis (rekening dest, bank dest, jumlah, berita, konfirmasi 3x)
- Tone formal ("Yth. Nasabah, Anda telah berhasil melakukan...")
- Red alerts agresif untuk hal kecil
- UI dengan elemen yang banyak (saturated icons, multiple call-to-actions)

**Pelajaran untuk Vinely:** Vinely adalah **antitesis** UX banking Indonesia. Hangat, sederhana, tidak menjual, tidak agresif.

#### Money Lover & sejenisnya

**Apa yang dihindari (positif: ada yang bisa dipelajari):**
- Friksi capture tinggi (tap "+", pilih tipe, pilih wallet, isi jumlah, pilih kategori, isi note, konfirmasi)
- Banner premium upsell yang agresif (anti-pattern berbahaya untuk trust)
- Notifikasi marketing
- Default ke "expense" tanpa konteks

**Yang bisa dipelajari positif:**
- Multi-wallet management — pattern UI sudah teruji
- Kategori dengan icon — visual recognition cepat

#### Duolingo Streak System

**Yang dihindari:**
- Streak putus = guilt-trip (red flame emoji, "you lost your streak!")
- Push notification yang agresif & emosional ("Duolingo misses you")
- Mascot yang manipulatif ("nyalain streak demi gue")

**Yang bisa dipelajari positif:**
- Streak sebagai motivator konsistensi (hanya kalau implementation no-guilt)
- Visual progress yang jelas

**Untuk Vinely:** Streak boleh ada di Phase 2, tapi **tanpa guilt mechanism**. Streak putus = "tidak masalah, mari mulai lagi". Bukan red, bukan emosional.

### Transferable UX Patterns

| Pattern | Sumber | Untuk Vinely |
|---------|--------|--------------|
| **Magic capture button (FAB)** | Things 3 | Persistent capture FAB di home, satu tap untuk catat |
| **Natural language input** | Notion, WhatsApp | Text capture parser (`kopi 25rb`) |
| **Card stack metaphor** | Apple Wallet | Multi-wallet visualisasi |
| **Yearly storytelling** | Spotify Wrapped | Monthly reflection storytelling (Phase 2) |
| **Empty state sebagai welcome** | Things 3, Notion | Empty home, empty kategori dengan tone hangat |
| **Quiet animation rhythm** | Things 3 | Animasi minimal di flow inti, lebih kaya di reflection |
| **Familiar Indonesia tone** | WhatsApp | Bahasa hangat seperti chat sama teman |
| **Privacy-first messaging** | Apple Wallet | "Data tetap di HP" sebagai trust statement |
| **Discoverable advanced** | Notion (slash command) | Power features ada tapi tidak menampar pemula |

### Anti-Patterns to Avoid

| Anti-Pattern | Sumber | Mengapa Konflik dengan Vinely |
|--------------|--------|-------------------------------|
| **Banner promo agresif** | Banking apps | Vinely bukan jualan, vinely tools personal |
| **Permission overload di awal** | Banking apps, finance apps | Trust hilang sebelum value muncul |
| **Red alerts berlebihan** | Banking apps, budgeting apps | Konflik dengan Tenang & No-Guilt |
| **Multi-step capture flow** | Money Lover, banking apps | Konflik dengan Sub-10-Second |
| **Tone formal-korporat** | Banking apps | Konflik dengan Hangat Indonesia |
| **Streak guilt** | Duolingo | Konflik dengan No-Guilt |
| **Engagement gimmicks** (konfetti, celebration berlebihan) | Banyak app keuangan modern | Konflik dengan Hospitable |
| **Cloud-required signup** | Mainstream finance apps | Konflik dengan Privacy-First |
| **Generic empty states** | Banyak app | Konflik dengan Quiet Moments Matter |

### Design Inspiration Strategy

**Yang Diadopsi (langsung):**
- Things 3's **quiet visual rhythm** + **Magic Plus capture pattern**
- WhatsApp's **familiar Indonesia tone** untuk semua copy
- Notion's **natural language input pattern** untuk capture textbox
- Apple Wallet's **card stack metaphor** untuk multi-wallet view

**Yang Diadaptasi (modifikasi):**
- Spotify Wrapped → Monthly Reflection storytelling (Phase 2), tapi non-shareable default (privacy)
- Streak system (Duolingo) → tanpa guilt mechanism, opsional, Phase 2
- Apple Wallet's privacy messaging → di-Indonesia-kan, tone lebih casual

**Yang Dihindari (eksplisit):**
- Banking app patterns: dashboard padat, banner promo, formal tone, red alerts
- Money Lover patterns: capture flow panjang, premium upsell agresif
- Duolingo guilt mechanics: red streak loss, emotional FOMO push
- Generic finance patterns: konfetti celebration, "great job!" sugar-coating

## Design System Foundation

### Design System Choice

**Vinely menggunakan Material 3 sebagai foundation, dengan custom theming aggressive dan signature components untuk area krusial (Atomic Hybrid Approach).**

Bukan custom design system from scratch (tidak realistic solo dev), bukan pula Material 3 vanilla (terasa korporat). Material 3 jadi *foundation* yang menyediakan accessibility, componentry, dan keandalan; di atasnya **theming + signature components** memberi Vinely identitas khasnya.

### Rationale for Selection

**Mengapa Material 3:**
- **Native Flutter** — `useMaterial3: true` builtin, tidak ada dependency tambahan
- **Accessibility for free** — touch target ≥48dp, contrast WCAG AA, dynamic font scaling
- **Komponen lengkap** — Button, Card, Dialog, Sheet, FAB, Chip, SnackBar, dll. siap pakai
- **Dynamic Color (Material You)** — bisa adapt ke wallpaper user di Android 12+
- **Komunitas & dokumentasi** — masalah cepat ada solusinya
- **Solo dev friendly** — tidak ada learning curve framework asing

**Mengapa ditambah Custom Theming Aggressive:**
- Default Material 3 theme = banyak app Android pemula = terasa "generik"
- Vinely butuh feel yang khas (calm + sadar + Indonesia hangat)
- Theme tokens (color, typography, shape, motion) bisa di-overhaul tanpa ganti komponen
- Hindari color scheme default Material (purple-ish primary) — earth tones lebih tepat

**Mengapa Atomic Hybrid (signature components di atas Material):**
- Komponen umum (button, dialog, list) tidak butuh diferensiasi
- Komponen signature **butuh** identitas:
  - **Capture Textbox** — natural language input field (Notion-inspired)
  - **Wallet Card** — multi-wallet visualization (Apple Wallet card stack inspired)
  - **Net Worth Hero** — dashboard angka utama (kekayaan bersih)
  - **Monthly Reflection Cards** — Spotify Wrapped-inspired storytelling
  - **Empty State Illustration** — welcome moment bukan kekosongan
- 5 signature components dengan effort terkontrol vs full custom system

### Implementation Approach

**Phase 1 (MVP) — Setup foundation & theme:**
1. Setup Material 3 di Flutter dengan `useMaterial3: true`
2. Define design tokens: ColorScheme, TextTheme, ShapeTheme, MotionScheme
3. Override default Material color (purple-ish) dengan palette Vinely (earth tones — akan dieksplorasi di Step 8 Visual Foundation)
4. Build 5 signature components di atas Material primitives
5. Build screen-screen MVP pakai mix Material + signature

**Phase 2:**
- Refine signature components berdasarkan usage
- Tambah animasi storytelling untuk Monthly Reflection (Spotify Wrapped-inspired)
- Eksplor Material You dynamic color sebagai opt-in personalization

**Phase 3:**
- Bila perlu (sharing), evaluate ulang — mungkin tambah light variant untuk casual user

### Customization Strategy

Aggressive theming sambil tetap menjaga Material's strength:

**Theme Tokens yang Di-Customize:**

| Token | Default Material | Vinely Override |
|-------|-----------------|------------------|
| **Primary color** | Material purple | Earth tone (TBD Step 8 — kemungkinan terracotta/sage/amber) |
| **Secondary color** | Material complement | Soft accent (TBD) |
| **Surface color** | Pure white/black | Slight warm off-white (cream) / warm dark |
| **Typography family** | Roboto | Custom pair (e.g., Inter + serif untuk angka, atau Plus Jakarta Sans untuk Indonesian feel) |
| **Heading scale** | Material standard | Slight tighter, more breathable |
| **Shape (corner radius)** | Material default (16dp besar, 8dp sedang) | Konsisten 12dp untuk feel modern-tenang |
| **Motion duration** | Material standard 250-300ms | Slightly slower 350-400ms untuk capture flow (terasa unhurried) |
| **Elevation** | Material 5-level shadow | Reduced — pakai border subtle untuk feel flat-tenang |

**Yang TIDAK Di-Customize (biarkan Material default):**
- Touch target sizing (≥48dp — accessibility)
- Focus indicators (untuk a11y)
- Density (default for mobile)
- Ripple effect (terasa Android-native, jangan dihilangkan)

**Signature Component Strategy:**

Tiap signature component dibangun composable dari Material primitives, **tidak** dari nol:

1. **Capture Textbox** = Material `TextField` + custom decoration + suggestion overlay + parser logic
2. **Wallet Card** = Material `Card` + custom layout + gradient + saldo formatter
3. **Net Worth Hero** = Material `Container` + custom typography + animated counter
4. **Reflection Card** = Material `Card` + custom illustration + scroll-driven animation
5. **Empty State** = Material `Column` + custom illustration + microcopy

**Dependency Plan:**
- `flutter_material_3` — built in
- `google_fonts` (untuk typography custom)
- Maybe `lottie` untuk illustration signature (Phase 2, bukan MVP)
- Hindari pull library lain kecuali sangat justified

## Defining Core Experience — Capture Transaksi

### Defining Experience

> *Tinder = "Swipe to match." Spotify = "Play any song instantly." Vinely = "Catat transaksi se-mudah napas."*

**The Vinely Experience (one sentence):** *Tap → ketik `kopi 25rb` → confirm → done dalam 7 detik.* Bila user bisa lakukan ini secara reflex setelah 1 minggu pakai, tanpa harus mikir "mode mana yang harus saya pakai?", Vinely sudah berhasil.

**Karakteristik Defining Experience Vinely:**
- **Effortless** — sub-10-detik dari intent ke saved
- **Forgiving** — input tidak harus sempurna; AI yang menerjemahkan
- **Predictable** — hasilnya akurat 95% dari waktu, sisanya mudah dikoreksi
- **Light** — tidak ada keraguan atau friksi yang membebani
- **Familiar Indonesia** — `25rb`, `50k`, `2jt` paham native, bukan "25.000"

### User Mental Model

**Bagaimana user (Irvine) saat ini berpikir tentang catat transaksi:**

1. **Pre-Vinely:** "Catat transaksi = harus buka app, tap +, pilih dropdown, ketik amount, pilih kategori, pilih wallet, save. Ribet. Skip aja."
2. **Post-Vinely target:** "Catat transaksi = ketik di textbox seperti chat. Done."

**Mental model paralel dari domain lain:**
- **Texting/Chatting** — buka WA, ketik, kirim. Sudah otot reflex.
- **Search** — buka browser/Spotlight, ketik query, dapat hasil. Familiar.
- **Voice memo** — tap mic, ngomong, save. Cepat, tidak struktural.

**Vinely capture textbox = chat dengan AI yang ngerti finance.** User type seperti chat, AI parse intent, suggest, user confirm. Mental model ini **sudah ada di kepala user** (berkat ChatGPT/Notion AI yang familiar) — Vinely tinggal pakai.

**Friction points yang harus dilenyapkan:**
- "Saya harus pilih dropdown apa?" — solusi: AI auto-suggest, user confirm/edit
- "Format angka berapa?" — solusi: terima `25rb`, `25k`, `25.000`, `25000`, semua oke
- "Wallet mana?" — solusi: last-used per kategori sebagai default
- "Kategori apa?" — solusi: AI nebak dari merchant/keyword + user override

### Success Criteria

**Capture Experience dianggap "berhasil" bila:**

1. **Quantitative:**
   - Median waktu capture (text) <10 detik dari open app sampai save
   - Akurasi parsing ≥85% (jumlah, kategori, wallet) tanpa user perlu edit
   - Akurasi OCR struk ≥80% (jumlah, tanggal, merchant) untuk struk Indonesia umum
   - Konsistensi pencatatan ≥80% transaksi nyata setelah 30 hari

2. **Qualitative (signal "user merasa app ini ringan"):**
   - User catat di tempat-tempat tak terduga: di rapat, di toilet, di transport
   - User tidak menunda catat karena merasa ringan
   - User tidak mengeluh "ribet" di review/feedback
   - User berkata: *"loh, udah selesai? cepat ya."*

**Failure indicators (sinyal kita gagal):**
- User pakai 5 langkah meskipun ada shortcut
- User skip catat transaksi kecil karena friksi
- User edit hasil parser >50% waktu (artinya AI tidak akurat)
- User uninstall karena "lebih cepat catat di Notes"

### Novel UX Patterns

**Vinely's defining experience adalah BLEND patterns yang sudah established, bukan novel pattern baru.**

**Pattern yang dipakai (familiar):**
1. **Chat-style text input** (WhatsApp, Notion AI) — user familiar
2. **Auto-complete suggestion** (Google search, code editor) — user familiar
3. **Tap to confirm** (banyak app) — user familiar
4. **FAB persistent** (Material Design standard) — Android user familiar
5. **Bottom sheet for capture** (banyak modern app) — familiar

**Twist Vinely yang khas:**
- **Natural language parser yang khusus finance Indonesia** — `25rb`, `kopi`, `gajian`, `transfer ke X` semua paham dengan konteks finance, bukan generic NL
- **Last-used-per-context memory** — bukan "last-used overall", tapi ingat berdasarkan jam, kategori, merchant
- **Confirm screen yang minimal tapi editable** — user bisa langsung tap save (kalau parsing benar) atau tap field untuk edit (kalau salah)

**User education yang diperlukan: minimal.** Karena pattern familiar, user tidak butuh tutorial khusus. Cukup placeholder text (`Contoh: kopi 25rb`) di textbox dan empty state pertama yang welcoming.

### Experience Mechanics — Detail Step-by-Step

**Capture flow Vinely (text mode), detail per detik:**

#### 0. Initiation (0-1s)

User memikirkan: *"saya barusan beli kopi 25rb di GoPay."*

**Tiga jalur untuk start capture:**

| Path | Friction | Use Case |
|------|----------|----------|
| **A) Tap FAB di home** | 1 tap | Sedang buka app |
| **B) Tap textbox di home** | 1 tap | Sedang buka app, mau cepat ketik |
| **C) Quick tile widget (Phase 2)** | 1 tap dari home screen | Tidak buka app sama sekali |

**MVP path utama: B (textbox tap di home)** — paling intuitive, mental model "buka app → langsung ketik".

#### 1. Input (1-5s)

User type: `kopi 25rb`

**Saat user mengetik, real-time:**
- Smart suggestions muncul (kategori "Makan & Minum", wallet "GoPay" karena last-used untuk kopi)
- Format angka di-detect (`25rb` → Rp 25.000 ditampilkan di samping/di bawah)
- Tidak ada validasi error yang muncul saat masih ngetik (anti-distraction)

**Microinteraction yang baik:**
- Cursor langsung aktif di textbox tanpa delay
- Keyboard muncul instant (no lag)
- Suggestion dropdown muncul setelah ~500ms idle (tidak terlalu cepat = tidak mengganggu)

#### 2. Confirm Screen (5-7s)

User tap "centang" atau enter → muncul **confirm screen** (bottom sheet, NOT new screen):

**Layout confirm screen:**

```
┌─────────────────────────────────┐
│  Yakin?                         │
│                                 │
│  Rp 25.000                      │
│  Kopi                           │
│                                 │
│  Kategori: Makan & Minum   ed   │
│  Wallet:   GoPay           ed   │
│  Tanggal:  Hari ini        ed   │
│                                 │
│  [   Simpan   ]                 │
└─────────────────────────────────┘
```

**Behavior:**
- Tap field edit untuk modify — modal kecil terbuka, ganti, balik
- Tap "Simpan" — save instant, haptic feedback halus, snackbar konfirmasi
- Tap di luar bottom sheet — minimize ke draft (tidak hilang)

**Anti-pattern dihindari:**
- Tidak ada full-screen modal yang mengisolasi user
- Tidak ada konfirmasi 3x ("Are you sure? Really? Confirm again?")
- Tidak ada loading spinner besar (save instant lokal)

#### 3. Feedback (7-8s)

Setelah tap "Simpan":
- **Haptic feedback ringan** (selectionClick, bukan heavyImpact)
- **Snackbar muncul** di bottom: *"Tersimpan. Batal?"* (5 detik undo window)
- **Saldo wallet GoPay otomatis terupdate** di home (kalau user balik ke home)
- **TIDAK ADA**: konfetti, "selamat!", animasi besar, success screen full-page

**Why minimal feedback:**
- User tidak butuh celebration untuk tugas yang akan diulang berkali-kali
- Celebration berlebihan bikin terasa gimmicky setelah 3-4x
- Feedback halus = elegant, sesuai tone "Hospitable, Not Salesy"

#### 4. Completion (8-10s)

User otomatis kembali ke home screen, dengan transaksi terbaru terlihat di feed (animasi slide-in dari atas, halus, ~300ms).

**Apa yang harus terjadi:**
- Saldo dompet update (animasi counter halus)
- Total pengeluaran bulan update
- Feed transaksi terbaru shows new entry di top
- Capture textbox di-clear, siap untuk capture berikutnya

**Apa yang TIDAK terjadi:**
- Modal "Mau catat lagi?" — anti-pattern
- Notif/banner "Anda sudah catat 5 transaksi hari ini!" — gimmicky
- Pop-up rating/review request setelah capture — mengganggu

**End state:** User merasa: *"Hmm, gampang. Selesai."* — and that's the win.

## Visual Design Foundation

### Color System

**Strategy: Warm Earth Palette — Calm, Grounded, Indonesian.**

Warna Vinely dirancang untuk **menampilkan keuangan tanpa drama**. Tidak ada saturasi tinggi (yang bikin cemas), tidak ada ungu/biru korporat (yang bikin dingin), tidak ada merah agresif untuk expense (yang triggers guilt). Earth tones memberi feel **alami, matur, dan tenang** — sesuai philosophy reflection over reaction.

#### Primary Palette

| Token | Warna | Hex (Light) | Hex (Dark) | Penggunaan |
|-------|-------|-------------|------------|------------|
| **`primary`** | Sage Green | `#5F7A61` | `#9DBA9F` | Action utama, FAB, link aktif. Hijau-sage memberi rasa pertumbuhan & ketenangan |
| **`primary-container`** | Sage soft | `#D7E5D8` | `#3D5740` | Background untuk container primary |
| **`secondary`** | Terracotta | `#C97B5B` | `#E8A584` | Accent untuk highlight, badge, important state. Hangat Indonesia |
| **`secondary-container`** | Terracotta soft | `#FAE0D2` | `#5E3A28` | Container secondary |
| **`tertiary`** | Warm Amber | `#D4A24C` | `#EAC179` | Tertiary highlight (jarang dipakai, untuk variety) |

#### Surface & Background

| Token | Warna | Hex (Light) | Hex (Dark) | Penggunaan |
|-------|-------|-------------|------------|------------|
| **`background`** | Cream | `#FAF7F2` | `#1F1D1A` | Background utama, slightly warm off-white/dark |
| **`surface`** | Pure white-ish | `#FFFFFF` | `#2A2825` | Card surfaces |
| **`surface-variant`** | Light cream | `#F0EAE0` | `#3A3833` | Secondary surfaces, dividers, subtle differensiasi |
| **`outline`** | Warm gray | `#7D7670` | `#A39E97` | Border subtle, tidak loud |

#### Semantic Colors (Anti-Pattern Aware)

**KUNCI: Tidak pakai merah untuk expense biasa.** Merah hanya untuk benar-benar critical (error fatal, data loss). Expense biasa pakai warna netral atau secondary-tone.

| Token | Warna | Hex (Light) | Penggunaan |
|-------|-------|-------------|------------|
| **`income`** | Sage Green (= primary) | `#5F7A61` | Pemasukan, transfer in |
| **`expense`** | Warm Charcoal | `#3A3833` | Pengeluaran (NEUTRAL, bukan merah!) |
| **`transfer`** | Warm Gray | `#7D7670` | Transfer antar wallet (visually de-emphasized) |
| **`success`** | Sage Green | `#5F7A61` | Confirmation positif (catat berhasil, goal tercapai) |
| **`warning`** | Soft Amber | `#D4A24C` | Peringatan ringan (budget approaching, dll.) |
| **`error`** | Muted Crimson | `#A8534A` | Hanya untuk error critical. Tidak terlalu loud |
| **`info`** | Soft Blue | `#6B8AAB` | Informasi netral, tips |

**Accessibility:**
- Semua color token kombinasi text/background ≥4.5:1 ratio (WCAG AA)
- `primary` di atas `background`: 5.8:1 OK
- Semantic colors (income/expense) tidak hanya bergantung warna — selalu disertai ikon/sign (`+` / `-`) untuk colorblind support

### Typography System

**Strategy: Plus Jakarta Sans (Primary) + IBM Plex Mono (Numeric).**

#### Font Pair

| Role | Font | Rationale |
|------|------|-----------|
| **Primary (UI text, body, headings)** | **Plus Jakarta Sans** | Geometric humanist, namanya sendiri "Jakarta" — terasa Indonesian, modern, friendly. Available via Google Fonts. Open-source. |
| **Numeric (currency, large numbers)** | **IBM Plex Mono** atau **Plus Jakarta Sans tabular** | Angka uang harus rata kanan dan readable. Plex Mono memberi feel "data" yang clean. Alternatif: tabular figures dari Plus Jakarta Sans untuk konsistensi font. |

**Trade-off note:** Untuk konsistensi font tunggal, pakai Plus Jakarta Sans dengan tabular figures saja. Untuk diferensiasi numerik (financial app feel), pakai IBM Plex Mono untuk display besar (saldo total, dashboard hero). MVP default: **Plus Jakarta Sans saja dengan tabular figures** untuk simplicity solo dev.

#### Type Scale

| Style | Size (sp) | Weight | Line Height | Letter Spacing | Penggunaan |
|-------|-----------|--------|-------------|----------------|------------|
| **Display Large** | 36 | SemiBold (600) | 44 | -0.5 | Net worth hero (saldo besar di home) |
| **Display Medium** | 28 | SemiBold (600) | 36 | -0.3 | Heading utama section |
| **Headline** | 22 | Medium (500) | 28 | 0 | Section heading |
| **Title** | 18 | Medium (500) | 24 | 0 | Card title, subsection |
| **Body Large** | 16 | Regular (400) | 24 | 0 | Body text utama |
| **Body Medium** | 14 | Regular (400) | 20 | 0.1 | Secondary text, descriptions |
| **Label Large** | 14 | Medium (500) | 20 | 0.1 | Button labels, chips |
| **Label Medium** | 12 | Medium (500) | 16 | 0.2 | Small labels, captions |
| **Numeric Display** | 32 | SemiBold (600) — tabular | 40 | 0 | Saldo wallet, total transaksi besar |

#### Type Hierarchy Principles

1. **Maksimal 3 levels heading per screen** — display, title, body. Lebih dari ini = visual noise.
2. **Body = 16sp (Body Large) sebagai default** — readable di Android tanpa zoom.
3. **Numeric tabular** untuk semua display angka uang — supaya angka rata vertical.
4. **Bold dipakai sparingly** — untuk emphasize, bukan dekorasi.
5. **Italic dihindari** — kecuali untuk quote/excerpt saat reflection.

### Spacing & Layout Foundation

**Strategy: Generous, Breathable — based on 4dp grid.**

#### Spacing Tokens

| Token | dp | Usage |
|-------|-----|-------|
| `xs` | 4 | Tight gap (between icon and text) |
| `sm` | 8 | Small gap (chip padding, tight stack) |
| `md` | 12 | Default gap (between rows in list) |
| `lg` | 16 | Section gap, card padding |
| `xl` | 24 | Major section divider |
| `2xl` | 32 | Hero spacing (around net worth display) |
| `3xl` | 48 | Page-level major spacing |

#### Layout Principles

1. **Generous over Dense** — Vinely bukan power tool yang harus tampilkan semua data sekaligus. Whitespace adalah pernyataan: "ada ruang untuk berpikir."

2. **Vertical rhythm konsisten** — antar section gap 24dp (xl); antar row gap 12dp (md); dalam card padding 16dp (lg).

3. **Card-based composition** — surface utama dipecah jadi cards. Cards punya 12dp corner radius, 16dp internal padding, 12dp gap antar cards.

4. **Edge inset standard** — 16dp dari edge layar untuk content. Tidak terlalu mepet, tidak terlalu jauh.

5. **Touch target minimum 48dp** (Material standard, tidak diganggu untuk a11y).

6. **Bottom-safe padding** — 24dp di bawah untuk content yang mendekati bottom nav (anti overlap dengan FAB).

#### Layout Grid

| Element | Spec |
|---------|------|
| **Page horizontal margin** | 16dp |
| **Card corner radius** | 12dp (konsisten lintas semua card) |
| **Button corner radius** | 8dp (filled), 8dp (outlined) |
| **Bottom sheet corner radius** | 24dp top corners only |
| **Dialog corner radius** | 16dp |
| **Image/avatar radius** | 50% (circle) untuk avatar, 8dp untuk thumbnail |

### Shape & Motion

**Shape:**
- Konsisten: cards 12dp, buttons 8dp, sheets 24dp (top), dialogs 16dp
- Avoid sharp corners (kecuali untuk full-bleed images)
- Avoid corner > 24dp (terasa childish)

**Motion:**
- **Standard duration:** 250-300ms (Material default, OK untuk mayoritas)
- **Capture flow:** sedikit lebih lambat 350-400ms — terasa unhurried
- **Reflection/laporan:** lebih elaborate, 500-700ms, scroll-driven animation
- **Easing:** standard easeOutCubic untuk masuk, easeInCubic untuk keluar
- **No bounces** untuk MVP — terasa childish; bounces hanya boleh di reflection (Phase 2)

### Iconography

**Style: Outline-style icons, weight medium (1.5-2dp), rounded corners.**

- **Default library:** Material Symbols (rounded variant) — built-in Flutter, gratis, konsisten
- **Custom icons:** untuk wallet logos (BCA, GoPay, OVO, dll.) — pakai brand assets resmi atau abstrak
- **Avoid:** filled icons (kecuali state aktif), icon dengan detail berlebihan, emoji sebagai pengganti icon UI

### Accessibility Considerations

**Visual:**
- Color contrast ≥4.5:1 untuk semua text-background combination (WCAG AA)
- Color tidak satu-satunya cara menyampaikan informasi (e.g., expense pakai sign `-`, bukan hanya warna)
- Font scaling support sampai 200% tanpa breaking layout
- Dark mode: semua token punya pair, kontras dijaga

**Motor:**
- Touch target minimum 48dp x 48dp (Material standard)
- Spacing antar interactive elements ≥8dp
- One-handed reachability di area thumb-friendly (bottom 2/3 layar)

**Cognitive:**
- Hierarki visual jelas (size, weight, spacing menunjukkan importance)
- Bahasa simpel, tidak jargon-heavy
- Microcopy supportive, bukan menggurui

**Screen Reader (TalkBack):**
- Semantic labels lengkap untuk semua interactive
- Heading levels proper (h1, h2, h3)
- Live regions untuk update dynamic (saldo update setelah save)

## Design Direction Decision

### Design Directions Explored

Tiga direction visual yang dieksplorasi, dari minimalist sampai expressive. Setiap direction tetap pakai foundation visual yang sudah disepakati (sage green primary, terracotta secondary, Plus Jakarta Sans, generous spacing) — yang berbeda adalah **ekspresi & komposisi**.

#### Direction 1: "Notion-like Calm" (Minimalist)

**Filosofi:** Text-first, content-as-hero, hampir tidak ada chrome.

**Karakteristik:**
- Sangat banyak whitespace — kadang 50% layar adalah ruang kosong
- Hampir tidak pakai card/border — hanya divider tipis untuk hierarki
- Color palette di-pakai sangat sparse — primary hanya untuk CTA, sisanya neutral
- Tipografi jadi star — heading big, body comfortable
- Zero illustration kecuali absolutely necessary

**Cocok bila:** Irvine prefer aesthetic Notion/Things 3, ingin serasi rasa tenang maksimal, OK dengan layout yang "kosong terasa".

**Trade-off:** Bisa terasa terlalu sparse untuk user baru (Phase 3 sharers); butuh dekade-detik untuk mata adapt; sedikit kurang "delight".

#### Direction 2: "Modern Wallet" (Card-Forward) — Chosen

**Filosofi:** Card-based composition (Apple Wallet inspired), playful tapi tenang, balance antara minimal dan expressive.

**Karakteristik:**
- Multi-wallet visualisasi sebagai card stack (mirip Apple Wallet)
- Card shadow subtle, border 12dp radius
- Net worth hero card sebagai centerpiece di home (dengan sedikit gradient sage→cream)
- Quick action cards di bawah (capture, laporan, goals)
- Color dipakai functional — primary untuk CTA, secondary untuk highlight kategori spesifik
- Iconography Material Symbols, weight medium
- Sedikit illustration di empty state (welcoming)

**Home screen vibe:**

```
┌──────────────────────────────────┐
│ Halo, Irvine                     │
│                                  │
│ |==============================| │
│ | TOTAL KEKAYAAN BERSIH        | │
│ | Rp 12.350.000                | │
│ |                              | │
│ | Sisa sampai gajian           | │
│ | Rp 1.2jt (~12 hari)          | │
│ |==============================| │
│                                  │
│ Wallet                           │
│ ┌─────┐ ┌─────┐ ┌─────┐         │
│ │BCA  │ │GoPay│ │Cash │ ...     │
│ │5.2jt│ │245k │ │180k │         │
│ └─────┘ └─────┘ └─────┘         │
│                                  │
│ Catat transaksi...        [+]   │
│                                  │
│ Bulan ini                        │
│ ┌──────────────────────────────┐ │
│ │ Pengeluaran Rp 3.4jt         │ │
│ │ Top: Makan & Minum (Rp 980k) │ │
│ └──────────────────────────────┘ │
└──────────────────────────────────┘
```

**Cocok bila:** Irvine ingin balance familiar (mirip wallet apps yang user kenal) tapi unique (sage tones, bukan biru korporat); ingin clarity wallet stack untuk multi-wallet user.

**Trade-off:** Sedikit lebih ramai dari Direction 1; butuh disiplin agar tidak jadi "banking app overdose"; card overload bisa terasa template-y kalau tidak di-curate.

#### Direction 3: "Indonesia Hangat" (Editorial/Cozy)

**Filosofi:** Magazine/journal-inspired, slightly editorial, warm Indonesian feel, storytelling-focused.

**Karakteristik:**
- Tipografi mixed — heading slightly serif (atau Plus Jakarta Sans semibold dengan letter spacing tighter), body Plus Jakarta regular
- Terracotta lebih prominent (sebagai secondary di Direction 2, primary moment di Direction 3)
- Hero section punya "headline" feel ("Bulan ini, kamu pakai uangmu untuk...")
- Insight-first layout (bahkan di home, sebagian space untuk reflection ringan)
- Illustration custom (line art Indonesia-inspired) untuk empty states & monthly reflection
- Cards punya warmth touch — bg terracotta soft untuk insight, cream untuk default

**Cocok bila:** Irvine ingin Vinely terasa **personal & journaling-like**, bukan tools analytical; prefer reflection-first daripada data-first.

**Trade-off:** Lebih opinionated, ada risk terasa "lifestyle app" daripada tools; butuh copywriting yang lebih kuat (overhead solo dev); illustration custom = effort tambahan.

### Chosen Direction

**Direction 2: "Modern Wallet" (Card-Forward) sebagai default MVP**, dengan **selective elements dari Direction 3** untuk **Monthly Reflection feature** (Phase 2).

### Design Rationale

Direction 2 dipilih bukan karena paling cantik, melainkan paling **fungsional untuk core problem**:

1. **Multi-wallet UX terselesaikan elegant** — Card stack metaphor menjawab pain point "punya 4-7 wallet, gak tahu total" secara visual. Direction 1 terlalu sparse, Direction 3 tidak fokus di sini.

2. **Net worth hero card** — Direct answer untuk "3 pertanyaan core" yang harus terjawab dalam <30 detik. Hero card pattern proven (Apple Wallet, banking apps modern).

3. **Realistic untuk solo dev** — Direction 2 pakai Material 3 standard cards yang sudah ada. Direction 3 butuh custom illustration & copywriting yang heavy.

4. **Foundation visual matched** — Sage primary + terracotta secondary + warm cream surface dari Step 8 fit di Direction 2 tanpa overwhelm.

5. **Editorial moment di Phase 2** — Monthly Reflection (Spotify Wrapped-inspired) adalah tempat yang tepat untuk ekspresi Direction 3.

**Selective borrowings dari Direction 1:**
- Generous spacing principle dipertahankan (jangan jadi "banking overload")
- Kosong terasa OK untuk empty states (bukan placeholder)
- Tipografi sebagai hierarki utama (bukan colorful badges everywhere)

**Selective borrowings dari Direction 3:**
- Greeting hangat ("Halo Irvine" / "Sore Irvine") — Indonesia warmth
- Storytelling hooks di Monthly Reflection (Phase 2)
- Empty states dengan microcopy hangat

### Implementation Approach

**Phase 1 (MVP):**
- Setup Material 3 dengan tokens dari Step 8 (sage primary, terracotta secondary, dll.)
- Build 5 signature components (Capture Textbox, Wallet Card, Net Worth Hero, Reflection Card, Empty State)
- Pakai standard Material cards untuk komponen lain (kategori chips, transaksi list, dll.)
- Fokus polish home screen + capture flow (high-frequency surfaces)

**Phase 2:**
- Refine Monthly Reflection dengan Direction 3 elements (storytelling, illustration, warm tones)
- Tambah micro-interactions yang lebih ekspresif (Spotify Wrapped-inspired)
- Eksplor Material You dynamic color sebagai opt-in personalization

**Phase 3:**
- Bila sharing dibuka: simplify onboarding lebih casual untuk non-developer user
- Mungkin tambah light variant atau tema alternatif

## User Journey Flows

Empat journey detail di-translate dari narrative PRD ke flow mechanics. Tiap flow mencakup: entry points, decision points, success path, error recovery, progressive disclosure.

### Journey 1: First-Time Setup ("Hari Pertama Vinely")

**Goal:** User dari install ke transaksi pertama tercatat dalam <90 detik.

**Flow Diagram:**

```mermaid
flowchart TD
    A[Install & Open App] --> B[Splash Screen]
    B --> C[Welcome Screen]
    C --> D{Mau setup wallet?}
    D -->|Ya| E[Wallet Wizard]
    D -->|Skip| F[Home Empty State]
    E --> E1[Pilih wallet default Indonesia]
    E1 --> E2[Toggle aktif Cash, BCA, GoPay, OVO]
    E2 --> E3[Isi saldo awal opsional]
    E3 --> G[Home dengan wallet siap]
    F --> G
    G --> H[Empty State: tap textbox]
    H --> I[User type: kopi 25rb]
    I --> J[Smart suggestions muncul]
    J --> K[Tap simpan]
    K --> L[Saved + snackbar konfirmasi]
    L --> M[Home updated dengan first transaction]

    style A fill:#FAF7F2
    style L fill:#D7E5D8
    style M fill:#D7E5D8
```

**Critical decision points:**
- Welcome to Wizard or Skip: wajib ada eksplisit "Skip", default user friendly
- Wallet Wizard: bisa tambah custom wallet dari sini juga
- First Capture: textbox langsung aktif, keyboard auto-popup

**Error recovery:**
- Bila parsing gagal di first capture, tampilkan confirm screen dengan field kosong yang user isi manual (tidak dianggap "error", anggap normal)

**Success indicators:**
- Time elapsed install to first save: <90 detik
- User tidak skip wizard tanpa setup minimal 1 wallet

### Journey 2: Daily Capture ("Bocor Halus Tertangkap")

**Goal:** User catat transaksi reflexively dalam <10 detik.

**Flow Diagram:**

```mermaid
flowchart TD
    A[User mau catat] --> B{Entry point}
    B -->|Tap home textbox| C[Home capture mode]
    B -->|Tap FAB| C
    B -->|Phase 2: lock screen widget| C
    C --> D[Type natural language]
    D --> E[Real-time parser]
    E --> F[Suggestions: kategori, wallet]
    F --> G[Tap simpan / enter]
    G --> H{Parsing valid?}
    H -->|Valid 95%| I[Confirm bottom sheet]
    H -->|Ambiguous| J[Ask: pilih kategori/wallet]
    J --> I
    I --> K{Field perlu edit?}
    K -->|Tidak| L[Tap simpan]
    K -->|Ya| M[Tap field edit]
    M --> N[Modal kecil edit field]
    N --> I
    L --> O[Save lokal + haptic]
    O --> P[Snackbar: tersimpan, batal?]
    P --> Q[Home updated, feed slide-in]

    style A fill:#FAF7F2
    style O fill:#D7E5D8
    style Q fill:#D7E5D8
```

**Critical decision points:**
- Entry point flexibility: minimal 2 cara untuk mulai capture (textbox + FAB)
- Confirm vs direct save: confirm screen ada untuk validasi, tapi bisa dilewati kalau parsing 100% confident (Phase 2 optimization)
- Edit field: modal kecil, tidak full screen

**Error recovery:**
- Parsing gagal total: confirm screen dengan field kosong, user isi manual
- Save gagal (jarang, lokal): snackbar error + auto-retry; data tidak hilang
- User tap "Batal" di snackbar: undo, transaksi reverted

**Phase 2 enhancement:**
- Auto-detect notif e-wallet: pre-filled confirm screen, user tinggal tap simpan

### Journey 3: Monthly Reflection ("Tutup Bulan dengan Mata Terbuka")

**Goal:** User review pengeluaran bulan dan ambil insight dengan tone supportive.

**Flow Diagram:**

```mermaid
flowchart TD
    A[End of month / tap laporan] --> B{Akses laporan}
    B -->|Tap badge home| C[Laporan Bulanan]
    B -->|Bottom nav: Laporan| C
    B -->|Push notif weekly summary| C
    C --> D[Hero: total income, expense, sisa]
    D --> E[Top 5 Kategori]
    E --> F[Delta vs bulan lalu]
    F --> G{Drill down?}
    G -->|Tap kategori| H[Daftar transaksi kategori]
    G -->|Tap wallet| I[Daftar transaksi per wallet]
    G -->|Swipe ke insight| J[Insight section P2: pattern detection]
    H --> K[Edit/delete transaksi individual]
    K --> C
    I --> C
    J --> L[Insight ditampilkan tone informasional]
    L --> M[CTA optional: set budget kategori P2]

    style A fill:#FAF7F2
    style D fill:#FAE0D2
    style L fill:#FAE0D2
```

**Critical decision points:**
- Navigation: 3 entry points (badge home, bottom nav, push notif weekly)
- Drill-down: dari overview ke kategori ke individual transaksi (3 levels max)
- Phase 2 Insight: opsional swipe ke section terpisah, tidak menampar di muka

**Tone protection (anti-pattern):**
- Tidak ada red color untuk overspending
- Tidak ada copy guilt-trip ("Wah, boros banget!")
- Insight informasional ("Kategori X naik 32%") bukan menggurui ("Anda harus...")

**Success indicators:**
- User scroll sampai bawah laporan (engagement >30 detik)
- User drill-down ke minimal 1 kategori
- User aha moment: "Wah, ternyata X habis Y"

### Journey 4: Backfill After Gap ("Backfill Tanpa Drama")

**Goal:** User yang lupa catat 3-7 hari bisa rekonsiliasi tanpa drama, tanpa guilt.

**Flow Diagram:**

```mermaid
flowchart TD
    A[User buka app setelah gap] --> B[App detect gap >2 hari]
    B --> C[Banner ringan home]
    C --> D{User tap banner?}
    D -->|Skip| E[Home normal, banner persistent halus]
    D -->|Tap| F[Backfill flow]
    F --> G{Pilih cara backfill}
    G -->|Foto bulk struk| H[Buka galeri pick multiple]
    G -->|Lump-sum entry| I[Form simpel: jumlah + tanggal range]
    G -->|Tandai tidak tercatat| J[Mark gap as tidak-tercatat]
    H --> K[Bulk OCR processing]
    K --> L[Daftar draft transaksi]
    L --> M[Swipe-confirm satu per satu]
    M --> N[Save bulk]
    I --> O[Manual split kategori opsional]
    O --> N
    J --> P[Gap closed, tidak ada data palsu]
    N --> Q[Banner hilang, home update]
    P --> Q
    E --> R[Banner stay sampai user resolve]

    style A fill:#FAF7F2
    style C fill:#FAE0D2
    style Q fill:#D7E5D8
    style P fill:#D7E5D8
```

**Critical decision points:**
- Gap detection threshold: >2 hari (configurable di Settings)
- Banner tone: ringan ("Ada gap. Bantu rekonsiliasi?"), bukan red alert
- 3 ways out: foto bulk, lump-sum, atau "tandai tidak tercatat"
- "Tandai tidak tercatat" sebagai status valid — penting untuk no-guilt

**Tone protection:**
- Banner color: surface-variant (cream-ish), bukan merah
- Microcopy: "ada 5 hari belum tercatat" bukan "Anda lupa catat 5 hari!"
- "Tandai tidak tercatat" tidak punya warning/confirmation berlebihan

**Error recovery:**
- OCR fail untuk salah satu foto: user bisa edit manual atau skip foto itu
- User tutup app di tengah backfill: resume dari last state saat balik

### Journey Patterns

Pattern yang muncul lintas 4 journey, jadi reusable di seluruh app:

#### Navigation Patterns

| Pattern | Penggunaan | Implementasi |
|---------|-----------|--------------|
| **Bottom Navigation** | Top-level nav (Home, Laporan, Settings) | Material `BottomNavigationBar` 3 destinations |
| **FAB Persistent** | Capture transaksi dari any screen | Material `FloatingActionButton.extended`, label "Catat" |
| **Banner Top** | Notif kontekstual (gap, upgrade, dll.) | Custom banner widget, dismissible |
| **Bottom Sheet Modal** | Confirm, edit, picker | Material `showModalBottomSheet` dengan radius 24dp |
| **Drill-down List** | Kategori ke transaksi ke detail | Standard list + navigator push |

#### Decision Patterns

| Pattern | Penggunaan |
|---------|-----------|
| **Skip-able actions** | Setup wizard, banner, prompt — selalu ada "Skip" |
| **Confirm with edit** | Capture confirm bottom sheet — bukan "Are you sure?" tapi "preview + tap to edit" |
| **Multi-path entry** | Setiap action besar punya minimal 2 cara akses (Capture: textbox + FAB) |

#### Feedback Patterns

| Pattern | Penggunaan |
|---------|-----------|
| **Snackbar with Undo** | Save success, delete (5 detik undo window) |
| **Haptic Light** | Save, toggle, selection (selectionClick, bukan heavyImpact) |
| **Subtle Banner** | Persistent state info (gap detection, sync pending) — cream bg, bukan red |
| **Inline Suggestion** | Capture textbox suggestions — muncul setelah 500ms idle |
| **Animated Counter** | Saldo update setelah save — count-up animation 300ms |

### Flow Optimization Principles

Lima prinsip yang diterapkan di setiap flow:

1. **Minimum Steps to Value** — Capture: open app, 1 tap, type, save = 3 steps. Tidak ada setup detour, tidak ada signup gate.

2. **Progressive Disclosure** — Confirm screen tampil 3 field utama; advanced (note, tag, tanggal custom) di balik tap "More". Default terlihat, advanced discoverable.

3. **Forgiveness Built-In** — Setiap aksi destructive punya undo window 5 detik (snackbar batal). Setiap save punya recovery (drift, disconnect).

4. **Anti-Trap, Pro-Skip** — Setiap flow punya exit. Wizard onboarding bisa di-skip. Banner bisa di-dismiss. Prompt bisa di-tunda. Tidak ada "you must complete this".

5. **Tone Protection per Stage** — Setiap stage flow harus dijaga tone-nya. Gap recovery = supportive, bukan judgment. Reflection = informational, bukan menggurui. Capture = light, bukan ceremonial.

## Component Strategy

### Design System Components (Material 3 — Foundation)

Komponen yang dipakai langsung dari Material 3 Flutter (dengan custom theming dari Step 8) — tidak butuh custom build:

| Material Component | Penggunaan di Vinely |
|--------------------|---------------------|
| `FilledButton` | CTA utama (Simpan, Konfirmasi, Lanjut) |
| `OutlinedButton` | CTA secondary (Skip, Batal, Edit) |
| `TextButton` | Inline action (Lihat semua, Edit) |
| `IconButton` | Icon-only action (more, close, edit) |
| `FloatingActionButton.extended` | FAB Capture global ("Catat") |
| `BottomNavigationBar` | Navigasi top-level (Home, Laporan, Settings) |
| `Card` | Wrapper untuk content groups (transaksi item, kategori summary, dll.) |
| `ListTile` | Daftar transaksi, daftar wallet di drawer/list views |
| `Chip` / `FilterChip` | Tag transaksi, filter kategori, period selector |
| `Dialog` | Konfirmasi destructive (delete transaksi) |
| `AlertDialog` | Permission rationale, error messages |
| `BottomSheet` | Confirm capture, picker, edit field |
| `SnackBar` | Save success + undo, error messages |
| `Switch` | Toggle settings (notif, dark mode, dll.) |
| `Slider` | Sensitivity slider Phase 2 (notif level) |
| `TextField` | Input umum (capture textbox, search, settings) |
| `LinearProgressIndicator` | Goal progress (Phase 2), bulk OCR progress |
| `CircularProgressIndicator` | Loading sementara (jarang dipakai, prefer skeleton) |
| `Divider` | Pemisah subtle dalam list |
| `Tab` / `TabBar` | Switch period di laporan (Mingguan / Bulanan / Tahunan) |
| `RefreshIndicator` | Pull-to-refresh laporan & transaction feed |
| `Badge` | Notif count, unread indicator |
| `NavigationDrawer` | Phase 2 — settings navigation kompleks |

**Total foundation: ~22 Material components dipakai langsung dengan theme.**

### Custom Components (Signature 5 + Supporting)

Komponen yang **tidak ada di Material** atau **butuh modifikasi besar** sehingga harus custom-build di atas Material primitives.

#### Signature Component 1: Capture Textbox

**Purpose:** Natural language input untuk catat transaksi cepat. Antarmuka utama core experience Vinely.

**Built atop:** Material `TextField` + custom decoration + suggestion overlay layer

**States:**
- `default` — placeholder text "Catat transaksi..."
- `focused` — border primary, keyboard up, cursor active
- `typing` — suggestion strip muncul setelah 500ms idle
- `saving` — disabled, spinner inline
- `error` — border error tone (jarang, hanya untuk input invalid extreme)

**Variants:**
- `compact` — di home (1 line)
- `expanded` — di capture screen / bottom sheet (multi-line, hint help)

**Accessibility:**
- `semantic_label`: "Textbox catat transaksi"
- `hint_text`: spoken sebagai placeholder
- Suggestion strip: announce changes via `live_region`
- Keyboard: type-ahead support, Enter untuk save

**Interaction Behavior:**
- Tap → cursor active, keyboard up
- Type → real-time parser, suggestion update setelah 500ms idle
- Enter / tap centang → confirm bottom sheet
- Escape (back) → minimize ke draft, tidak hilang

#### Signature Component 2: Wallet Card

**Purpose:** Visualisasi single wallet dengan saldo dan icon. Building block untuk multi-wallet stack.

**Built atop:** Material `Card` + custom layout + brand asset

**States:**
- `default` — saldo positif
- `low_balance` — saldo <Rp 50k atau <10% dari rata-rata; subtle amber accent (bukan red)
- `negative_balance` — kartu kredit dengan limit terpakai banyak; subtle warning
- `selected` — highlighted (saat picker mode di transfer)

**Variants:**
- `compact` (96x80dp) — horizontal scroll di home
- `full` (full-width) — di wallet management screen
- `picker` (compact, with checkmark) — saat user pilih wallet

**Accessibility:**
- `semantic_label`: "Wallet GoPay, saldo Rp 245.000, hari ini turun 28 ribu"
- Tap area: full card minimal 48dp height
- Color tidak satu-satunya signal (icon + text)

**Interaction Behavior:**
- Tap card → drill down ke detail wallet (transaksi list, edit settings)
- Long press → quick actions menu (transfer, edit, hide)
- Horizontal scroll di home dengan momentum

#### Signature Component 3: Net Worth Hero

**Purpose:** Centerpiece di home screen yang menjawab pertanyaan core #1 (total kekayaan bersih) dalam <2 detik glance.

**Built atop:** Material `Container` + custom typography + animated counter

**States:**
- `default` — angka stabil
- `updating` — saat baru save transaksi, animate counter dari old ke new (300ms)
- `loading` — skeleton shimmer (saat first load)
- `empty` — saat user belum input apapun, copy invitation (welcoming)

**Variants:**
- `default` (full-width hero) — di home
- `compact` (smaller version) — di laporan / monthly recap

**Accessibility:**
- `semantic_label`: "Total kekayaan bersih: Rp 12 juta 350 ribu. Sisa sampai gajian: Rp 1 juta 200 ribu, sekitar 12 hari."
- Live region: announce updates saat saldo berubah

**Interaction Behavior:**
- Tap → drill down ke breakdown wallet
- Long press → quick action: "Hide balance" (privacy mode toggle)

#### Signature Component 4: Reflection Card (Phase 2)

**Purpose:** Card untuk monthly insight dengan storytelling (Spotify Wrapped-inspired). Phase 2 feature, di MVP cukup placeholder dengan data mentah.

**Built atop:** Material `Card` + custom illustration + scroll-driven animation

**States:**
- `loading` — skeleton sementara compute
- `ready` — content lengkap dengan animasi reveal (Phase 2)
- `empty` — bila bulan belum cukup data (~hari pertama)

**Variants:**
- MVP: `simple` — tanpa illustration, hanya text + delta
- Phase 2: `expressive` — dengan illustration, animasi scroll-driven

**Accessibility:**
- Headline = h2 semantic
- Illustration = decorative dengan `excludeSemantics: true`
- Live region untuk animasi counter

**Interaction Behavior:**
- Tap "Lihat detail" → drill down ke kategori detail
- Phase 2: Swipe horizontal antar reflection cards (multiple insights)

#### Signature Component 5: Empty State Welcome

**Purpose:** Mengganti generic "no data" dengan welcoming moment yang sesuai tone Vinely.

**Built atop:** Material `Column` + custom illustration + microcopy

**Variants per Context:**
- **Home empty (no transactions yet):** "Mulai catat hari ini..."
- **Kategori empty:** "Belum ada transaksi di kategori ini bulan ini."
- **Wallet empty (no wallets yet):** "Tambah wallet pertama untuk mulai."
- **Search no results:** "Tidak ada transaksi yang cocok. Coba kata kunci lain."
- **After delete all:** "Bersih. Catat transaksi baru saat siap."

**Accessibility:**
- Illustration = decorative (`excludeSemantics`)
- Heading + body proper semantic order
- CTA dengan clear label

**Interaction Behavior:**
- Empty state ringan, tidak punya animasi loud
- Bila ada CTA, tap → bawa user ke action sesuai konteks

### Supporting Custom Components

Komponen tambahan yang juga butuh custom build, tapi kompleksitas lebih rendah:

| Component | Purpose | Built Atop |
|-----------|---------|------------|
| **Capture Confirm Sheet** | Bottom sheet konfirmasi transaksi | `BottomSheet` + custom layout |
| **Category Chip** | Selector kategori dengan icon | `FilterChip` + custom icon |
| **Transaction List Item** | Item di feed transaksi | `ListTile` + custom layout (icon, kategori, jumlah, wallet, time) |
| **Wallet Picker Sheet** | Bottom sheet pilih wallet | `BottomSheet` + custom list of wallet cards |
| **Period Selector** | Switch periode laporan | `TabBar` custom-styled |
| **Numeric Input Field** | Input angka uang dengan formatter | `TextField` + currency formatter + keyboard numeric |
| **Backfill Banner** | Banner gap detection ringan | Custom container dengan dismiss + tap action |
| **Sync Status Indicator (P2)** | Subtle badge status sync | Custom small widget di top app bar |
| **Goal Progress Card (P2)** | Progress visualization untuk goal | `Card` + `LinearProgressIndicator` + custom layout |
| **Streak Display (P2)** | Streak harian (no-guilt) | Custom layout dengan number + label |

### Component Implementation Strategy

**Build order (priority by user impact):**

1. **Phase 1 MVP — Critical (Build first):**
   - Capture Textbox (signature)
   - Capture Confirm Sheet
   - Wallet Card (signature, compact variant)
   - Net Worth Hero (signature)
   - Transaction List Item
   - Empty State Welcome (signature, multiple variants)
   - Numeric Input Field
   - Category Chip
   - Period Selector
   - Wallet Picker Sheet
   - Backfill Banner
   - Reflection Card (signature, simple variant)

2. **Phase 2 — Enhancement:**
   - Reflection Card expressive variant (with illustration & animation)
   - Sync Status Indicator
   - Goal Progress Card
   - Streak Display

3. **Phase 3 — Sharing:**
   - Multi-user wallet card variant (with collaborator avatars)
   - Activity feed item
   - Member picker

**Implementation principles:**

1. **Material primitives sebagai base** — semua custom components dibangun di atas Material widget. Tidak ada widget yang fully custom dari `RenderObject`.

2. **Theme-aware** — semua komponen pakai `Theme.of(context)` tokens, tidak ada hardcoded color/spacing.

3. **Composable** — komponen kompleks (Wallet Picker Sheet) dibangun dari komponen sederhana (Wallet Card variant `picker`).

4. **A11y-first** — semantic_label dan keyboard support didefinisikan di constructor, bukan afterthought.

5. **Variants via constructor** — daripada banyak class terpisah, pakai variant enum di constructor (`WalletCard.compact()`, `WalletCard.full()`, `WalletCard.picker()`).

6. **Composition over inheritance** — prefer wrapping Material widgets, hindari extending.

### Implementation Roadmap

| Sprint | Komponen | Output |
|--------|----------|--------|
| **Sprint 1 (Foundation)** | Theme setup, Empty State, Wallet Card, Net Worth Hero | Home screen viewable dengan data dummy |
| **Sprint 2 (Capture)** | Capture Textbox, Capture Confirm Sheet, Numeric Input, Category Chip | Capture flow end-to-end functional |
| **Sprint 3 (Feed & Reports)** | Transaction List Item, Period Selector, Reflection Card simple | Laporan bulanan basic working |
| **Sprint 4 (Edge & Polish)** | Backfill Banner, Wallet Picker, Empty States all variants | Edge cases handled, polish |
| **Sprint 5 (Phase 2 prep)** | Sync Status, Goal Progress, Streak Display | Phase 2 components ready |

## UX Consistency Patterns

Pattern lintas-aplikasi yang menjaga consistency. Setiap pattern punya tone-protection clause untuk memastikan tidak melanggar 5 prinsip emosional Vinely.

### Button Hierarchy

**Hierarki tindakan: 1 primary, 1-2 secondary, sisanya text/icon.**

| Hierarki | Component | Visual | Penggunaan |
|----------|-----------|--------|------------|
| **Primary** | `FilledButton` | Solid sage green, white text | Action utama tiap screen ("Simpan", "Lanjut", "Mulai") |
| **Secondary** | `OutlinedButton` | Border sage green, sage text | Action alternatif ("Skip", "Batal", "Edit") |
| **Tertiary / Text** | `TextButton` | Text sage green, no border | Inline action ("Lihat semua", "Selengkapnya") |
| **Icon-only** | `IconButton` | Icon outline rounded | Repeat actions (more, close, edit, delete) |
| **FAB** | `FloatingActionButton.extended` | Solid sage, "Catat" + icon | Capture transaksi (persistent global) |
| **Destructive** | `FilledButton` color=`error` | Muted crimson, white text | Hanya di confirmation dialog destructive |

**Aturan:**
1. **Maksimal 1 primary per screen** — kalau ada 2, salah satu jadi secondary
2. **Tidak ada destructive di luar confirmation dialog** — delete tidak langsung, ada undo
3. **FAB hanya satu, untuk core action (capture)** — tidak multi-FAB
4. **Loading state** pakai `child: CircularProgressIndicator(size: 16)` di dalam button, bukan replace button
5. **Disabled state** pakai 38% opacity (Material default), bukan abu-abu kustom

**Microcopy patterns:**
- "Simpan" (bukan "Save", "Submit", atau "Konfirmasi" yang lebih panjang)
- "Lanjut" (bukan "Next" atau "Continue")
- "Batal" (bukan "Cancel")
- "Tidak, terima kasih" (untuk skip yang ramah)
- TIDAK pakai exclamation marks ("Save!", "Continue!")

### Feedback Patterns

**Empat level feedback, dipakai berdasarkan severity dan persistence.**

| Level | Component | Color | Duration | Penggunaan |
|-------|-----------|-------|----------|------------|
| **Success** | `SnackBar` | Sage primary container | 4 detik | Save berhasil, sync done, action confirmed |
| **Info** | `SnackBar` | Surface variant | 4 detik | Tips, status update neutral |
| **Warning** | `SnackBar` | Soft amber | 6 detik | Budget approaching limit, low balance |
| **Error** | `SnackBar` action=`Coba lagi` | Muted crimson container | Persistent (until dismiss) | Save fail, network fail (jarang, lokal-first) |
| **Critical** | `AlertDialog` | Error tone | Modal, butuh user action | Data loss imminent, permission required |

**Tone protection per level:**

**Success microcopy:**
- "Tersimpan" (bukan "Sukses!", "Berhasil!")
- "GoPay top-up tercatat. Saldo update."
- "Selesai. Lanjut?"

**Warning microcopy (no-guilt):**
- "Kategori Makan sudah 80% dari budget bulan ini." (informational)
- BUKAN: "Hati-hati! Anda hampir kebablasan!"

**Error microcopy (helpful, not alarming):**
- "Gagal simpan. Coba lagi?" (action available)
- BUKAN: "ERROR! Operation failed!"

**Undo pattern:**
- Setiap action destructive (delete, mark-as-untracked) punya **5 detik undo window** di snackbar
- Format: *"[Action] dilakukan. **Batal**"*
- Tap "Batal" → undo, snackbar hilang
- Setelah 5 detik atau action lain → permanent

### Form Patterns

**Vinely form: minimal field, smart defaults, real-time validation (gentle).**

#### Form Hierarchy

1. **Inline form** (1-3 field, di flow utama): tidak ada separate screen, langsung di bottom sheet atau capture flow
2. **Full screen form** (settings, kategori custom): hanya bila >5 field atau butuh focus

#### Field Patterns

| Pattern | Implementasi |
|---------|--------------|
| **Required field** | Tidak ada `*` (asterisk) — semua field di Vinely required by design |
| **Optional field** | Label "(opsional)" di label, ringan |
| **Helper text** | Di bawah field, body medium, muted color |
| **Error message** | Di bawah field, body medium, error tone — *gentle*, e.g., "Coba angka di atas 0" |
| **Smart default** | Pre-fill berdasarkan context (last-used wallet, jam → kategori) |
| **Numeric input** | Keyboard numeric, auto-format dengan separator (Rp 25.000) saat blur |
| **Date input** | Default "Hari ini", picker hanya bila user tap |

#### Validation Patterns

- **Real-time validation:** hanya untuk format obvious (numeric, length max)
- **On-submit validation:** untuk completeness (semua field required terisi)
- **No premature validation:** tidak validate saat user belum selesai mengetik
- **Tone:** "Coba angka di atas 0" bukan "Invalid input!"

#### Submit Pattern

- Button submit selalu di **bottom sticky** atau **floating action**
- Saat field tidak valid: button disabled (opacity 38%)
- Saat submitting: button text → "Menyimpan..." + spinner inline (jangan replace button)
- Saat success: button → success state 1 detik → close form

### Navigation Patterns

**Hierarki navigasi: bottom nav (top-level) → screen → modal/sheet → drill-down.**

#### Top-Level Navigation

`BottomNavigationBar` dengan **3 destinations** (MVP):
1. **Home** (icon: home) — landing, capture, recent feed
2. **Laporan** (icon: bar_chart) — laporan bulanan, kategori, insights
3. **Settings** (icon: settings) — wallet management, preferences

**Phase 2:** Possibly add 4th destination (Goals, atau Wallets).

**Aturan:**
- Maksimal 5 destinations (Material guideline)
- Selalu visible (tidak hide saat scroll, untuk konsistensi)
- Active state: filled icon + label primary color
- Inactive: outline icon + label muted

#### Modal & Overlay Hierarchy

| Type | Use Case | Modal Behavior |
|------|----------|----------------|
| **Bottom Sheet (modal)** | Confirm capture, edit field, picker | Swipe-down to dismiss; tap outside dismisses |
| **Bottom Sheet (persistent)** | Capture textbox in some flows | Tetap muncul sampai action complete |
| **Dialog** | Destructive confirm, error critical | Tap outside dismisses (kecuali destructive) |
| **Full-screen modal** | Onboarding wizard, complex form | Eksplisit close button |

**Aturan:**
- **Prefer bottom sheet > full-screen modal** untuk task harian (less context loss)
- **Bottom sheet height:** initial 50%, expandable ke 90% bila content butuh
- **Animasi entrance:** slide-up 300ms, easeOut
- **Animasi dismiss:** slide-down 200ms, easeIn (sedikit lebih cepat = decisive)

#### Back / Up Navigation

- **Back button:** standard Android gesture (swipe from edge) selalu work
- **Up button:** di app bar untuk drill-down, navigate to parent
- **Close button (X):** di full-screen modal, top-left corner
- **Tidak pakai breadcrumb** — terlalu mobile-unfriendly

### Empty States Pattern

**Empty bukan "no data" — empty adalah opportunity untuk welcome.**

**Rules:**
- Selalu ada illustration atau icon halus (small, sage tone, line art)
- Heading 1 baris (title medium): apa yang bisa dilakukan
- Body 1-2 baris (body medium): cara melakukan
- CTA optional (filled button): bila ada action jelas

**Don't:**
- Pakai illustration yang loud atau lucu (mascot, dll.)
- Tampilkan "No data" atau "Empty" sebagai text
- Pakai exclamation atau emoji berlebihan

### Loading States Pattern

**Prefer skeleton > spinner. Prefer optimistic UI > loading screen.**

| Context | Pattern |
|---------|---------|
| **First load (data fetch)** | Skeleton placeholder dengan shape sesuai content |
| **Refresh (pull-to-refresh)** | Material `RefreshIndicator` (sage tone) |
| **Save action** | Optimistic — assume success, rollback if fail |
| **OCR processing** | Inline progress bar dengan microcopy ("Lagi proses struk...") |
| **Long action (sync, bulk)** | Banner di top dengan progress, dismissible |

**Anti-pattern dihindari:**
- Full-screen spinner di tengah layar untuk save instant
- Progress bar yang stuck di 99%
- "Loading..." sebagai satu-satunya feedback

### Search & Filter Pattern

**Search bar standard Material, filter sebagai chip horizontal.**

#### Search

- Located di top app bar (atau sticky top bila list-heavy)
- Placeholder: "Cari transaksi..."
- Real-time filter (no submit button needed)
- Clear button (X) muncul saat ada query
- Empty state saat no results: "Tidak ada transaksi yang cocok. Coba kata kunci lain."

#### Filter Chip

- Horizontal scroll row, di bawah search bar
- Material `FilterChip` dengan custom theming
- States: default, selected (filled primary container)
- Multi-select support
- "Clear all" muncul bila minimal 1 chip aktif

### Permission Patterns

**Just-in-time permissions, bukan all-at-once di onboarding.**

#### Pre-permission Rationale

Sebelum trigger system permission dialog (Android), tampilkan **rationale screen** atau modal dengan:
- Icon kategori permission
- Penjelasan singkat kenapa butuh
- Privacy guarantee eksplisit ("foto diproses di HP, tidak dikirim ke mana pun")
- Tombol "Lanjut" + "Skip"

**Aturan:**
- Tampilkan rationale **saat user trigger fitur** yang butuh permission
- Privacy guarantee disebut eksplisit ("foto diproses di HP")
- Skip selalu available (graceful degradation)

#### Post-deny Recovery

Bila user deny permission:
- Tampilkan empty state dengan CTA "Aktifkan kamera di Settings" + link ke Settings
- Tidak loop minta permission (Android best practice)

### Confirmation Patterns

**Hanya confirm yang bersifat destructive atau irreversible.**

#### When to Confirm

**Confirm:**
- Delete transaksi
- Delete wallet (dengan transaksi history)
- Reset all data
- Logout (Phase 2 cloud)

**DON'T confirm:**
- Save transaksi (tidak destructive, bisa undo)
- Edit transaksi (bisa undo via edit history)
- Toggle setting

#### Confirm Pattern

Dialog dengan:
- Heading: action yang akan dilakukan ("Hapus transaksi?")
- Body: konsekuensi ("Transaksi ini akan dihapus permanen setelah 5 detik.")
- Primary button: action ("Hapus") dalam tone error
- Secondary button: cancel ("Batal")
- Tap outside dismisses (untuk non-critical)

**For truly critical (data loss):** dialog tidak bisa dismiss kecuali tap action — but this is rare di Vinely (mostly via undo pattern).

### Microcopy Patterns

**Tone Vinely: hangat, jujur, ringan, Indonesia.**

#### Examples Lintas Konteks

| Konteks | Vinely Way | Anti-Pattern |
|---------|------------|--------------|
| **Save success** | "Tersimpan." | "Sukses! Transaksi berhasil disimpan ke database!" |
| **Empty home** | "Mulai catat hari ini." | "No transactions yet. Add one!" |
| **Permission rationale** | "Vinely butuh akses kamera untuk foto struk. Foto diproses di HP, tidak dikirim ke mana pun." | "Allow camera access?" |
| **Error save** | "Gagal simpan. Coba lagi?" | "Error: failed to save transaction. Please retry." |
| **Budget warning** | "Kategori Makan sudah 80% dari budget bulan ini." | "WARNING: Budget exceeded!" |
| **Welcome** | "Halo, Irvine. Apa kabar uang hari ini?" | "Welcome back!" |
| **Confirm delete** | "Hapus transaksi?" | "Are you sure you want to permanently delete this transaction?" |
| **Loading OCR** | "Lagi proses struk..." | "Loading..." |
| **Gap detection** | "Ada 5 hari belum tercatat. Mau bantu rekonsiliasi?" | "You have 5 days of missing data!" |
| **First open after long time** | "Halo lagi. Senang ketemu." | "We've missed you!" |

#### Tone Rules

1. **Pakai bahasa Indonesia hangat** — bukan formal kaku, bukan gaul berlebihan
2. **Pakai "kamu"** atau no pronoun (default), bukan "Anda" (terlalu formal) atau "lu" (terlalu casual)
3. **Tidak pakai exclamation marks** kecuali genuine excitement (jarang)
4. **Tidak pakai "please"/"silakan"** berlebihan — terasa sopan kaku
5. **Pendek > panjang** — 1 baris cukup, 2 baris max untuk body
6. **Tidak menggurui** — informasional, bukan instruksional
7. **Tidak metaphor lebay** ("Mari mulai petualangan finansial Anda!" — anti-pattern)

## Responsive Design & Accessibility

### Responsive Strategy

**MVP scope: Mobile portrait Android. Phase 2: Web companion + tablet graceful.**

#### Mobile (Primary — MVP)

**Target devices:**
- Small Android (compact): 360 x 640dp (e.g., older budget phones)
- Standard Android: 412 x 896dp (e.g., Pixel 6, Samsung mid-range)
- Large Android: 480 x 1024dp (e.g., Pixel 7 XL, Note series)
- Foldables (folded): treat as standard mobile
- Foldables (unfolded): graceful — shows tablet layout (Phase 2 enhancement)

**Layout strategy mobile:**
- Single column always
- Bottom navigation persistent
- FAB di kanan bawah (16dp dari edge)
- Edge inset 16dp horizontal
- Vertical scroll primary, horizontal scroll only untuk wallet card stack
- One-handed reachability: critical actions di bottom 2/3 layar

**Typography scaling:**
- Body 16sp default — readable di compact phones
- Display 36sp scales smoothly via system font scale
- Maximum scale support: 200% (untuk a11y)

**Touch targets:**
- Minimum 48x48dp (Material standard)
- Spacing antar targets ≥8dp
- Edge gesture (back swipe) tidak conflict dengan content

#### Tablet (Graceful — Phase 2)

**Target:** Android tablet 600dp+ width (jarang, tapi siap)

**Strategy: graceful degradation**
- Default behavior: tampil sebagai "stretched mobile" dengan max-width 600dp di tengah
- Phase 2: split-pane layout (master-detail untuk laporan, transaksi list)
- Bottom nav tetap, tidak switch ke side rail (mobile-feel preserved)

#### Web (Phase 2)

**Target browsers:** Chrome, Edge, Firefox, Safari (latest 2 versions)

**Breakpoints:**
- Mobile web: 320-767px (treat seperti mobile, but redirect to native app suggestion)
- Tablet: 768-1023px (split-pane layout)
- Desktop: 1024px+ (multi-column dashboard, sidebar nav)

**Web-specific patterns (Phase 2):**
- Sidebar nav (replace bottom nav untuk desktop)
- Keyboard shortcuts power user (e.g., `c` untuk capture, `/` untuk search)
- Hover states (tidak ada di mobile)
- Multi-column dashboard (lihat saldo, recent transaksi, top kategori berdampingan)
- Wider net worth hero (lebih luas untuk insight)

### Breakpoint Strategy

**Mobile-first dengan Material 3 width breakpoints:**

| Breakpoint | Width Range | Class | Layout |
|------------|-------------|-------|--------|
| **Compact** | <600dp | Mobile | Single column, bottom nav |
| **Medium** | 600-839dp | Tablet portrait | Single column wider, bottom nav |
| **Expanded** | 840-1199dp | Tablet landscape, small desktop | Split-pane potential |
| **Large** | 1200-1599dp | Desktop | Multi-column, sidebar nav |
| **Extra Large** | 1600dp+ | Wide desktop | Constrained max-width 1440dp |

**MVP focus:** Compact only.
**Phase 2:** Medium + Expanded (tablet + web companion).

**Implementation:**
- Flutter `LayoutBuilder` + `MediaQuery.of(context).size.width`
- Atau pakai `flutter_screenutil` package (opsional, untuk konsistensi sizing)
- Adaptive widget pattern: `if (isCompact) MobileLayout() else TabletLayout()`

### Accessibility Strategy

**Target compliance: WCAG 2.1 Level AA.**

Bukan AAA (effort tidak proporsional untuk solo dev personal-first). AA cukup untuk mayoritas pengguna dengan disabilitas, plus baseline yang dianggap industry-standard.

#### Visual Accessibility

**Color & Contrast:**
- Body text di atas background: ≥4.5:1 ratio
- Large text (≥18sp regular atau ≥14sp bold): ≥3:1 ratio
- UI components (buttons, icons): ≥3:1 ratio dari background
- Color tidak satu-satunya signal informasi — selalu paired dengan icon, text, atau shape

**Type Scale Support:**
- Pakai system font scale Android (Settings > Display > Font size)
- Layout flexible dari 100% sampai 200% scale tanpa breaking
- Tested di scale 130%, 150%, 200% sebagai milestone dev

**Dark Mode:**
- Semua color tokens punya pair light/dark
- Auto-follow system theme by default
- Manual override di Settings (System / Light / Dark)
- Kontras ratio dijaga di kedua mode

**Color Blindness:**
- Test dengan simulasi (deuteranopia, protanopia, tritanopia)
- Income/expense pakai sign `+`/`-` PLUS warna (warna alone tidak cukup)
- Status pakai icon shape PLUS warna (warning amber dengan ! icon, error crimson dengan X icon)

#### Motor Accessibility

**Touch Targets:**
- Minimum 48 x 48dp (Material standard)
- Spacing ≥8dp antar interactive elements
- FAB diameter ≥56dp (extended FAB lebih)

**Gestures:**
- Tidak ada gesture tunggal yang tidak punya alternative tap
- Swipe-to-delete punya tap alternatif (long-press menu)
- Pinch-to-zoom tidak digunakan (tidak relevan untuk Vinely)

**One-handed Use:**
- Critical actions di bottom 2/3 layar
- FAB dan capture textbox di area thumb-friendly
- Settings & secondary actions di top (acceptable karena jarang dipakai)

#### Cognitive Accessibility

**Plain Language:**
- Bahasa Indonesia simpel, hindari jargon finansial yang berlebihan
- Jelaskan term teknis secara inline (e.g., "kekayaan bersih = aset minus hutang")
- Microcopy pendek, action-oriented

**Predictable Behavior:**
- Same action selalu hasilkan same result
- Tidak ada hidden gesture atau easter egg yang ganggu predictability
- Confirmation untuk destructive (consistent pattern)

**Reduce Cognitive Load:**
- Smart defaults — user tidak perlu pikir untuk hal generic
- Progressive disclosure — advanced features hidden but discoverable
- Hierarki visual jelas (size, weight, spacing menunjukkan importance)

#### Screen Reader (TalkBack)

**Required implementation:**
- Semua interactive elements punya `semantic_label`
- Image purely decorative pakai `excludeSemantics: true`
- Headings menggunakan semantic role (`isHeader: true`)
- Live regions untuk dynamic updates (saldo update, sync status)
- Order traversal logical (top-to-bottom, left-to-right)

**Critical screens to test dengan TalkBack:**
1. Home screen — net worth, wallets, capture textbox
2. Capture flow — confirm screen, save action
3. Laporan bulanan — chart fallback ke list view bila TalkBack aktif
4. Settings — toggle states

#### Keyboard Navigation (Phase 2 Web)

Untuk web companion:
- Tab order logical
- Focus indicator visible (outline 2dp primary)
- Shortcut keys: `Esc` close modal, `Enter` submit, `/` search
- Skip link "Skip to main content"

### Testing Strategy

#### Responsive Testing

**Device coverage MVP:**
- 1 small phone (< 360dp width) — borrow atau emulator
- 1 standard phone (Android Pixel/Samsung mid-range) — primary dev device
- 1 tablet (Phase 2) — check graceful degradation

**Testing tool:**
- Flutter DevTools — device frame switcher
- Android Studio emulator — multiple device profiles
- Physical device testing wajib sebelum ship

**Regression checklist per breakpoint:**
- Layout tidak break (no overflow, no overlap)
- Text scale 130% dan 200% tested
- Dark mode tested
- Tap targets accessible (≥48dp)

#### Accessibility Testing

**Automated:**
- Flutter `flutter_a11y_test` (kalau ada) atau manual semantic checks
- Color contrast checker: WebAIM Contrast Checker untuk hex pairs
- Lint check Flutter `Semantics` widget usage

**Manual:**
- TalkBack walk-through pada 3 critical screens (Home, Capture, Laporan)
- Keyboard-only navigation di Phase 2 web
- Color blindness simulation (Chrome DevTools, atau Color Oracle app)
- Font scale 130%, 150%, 200% — visual regression check
- One-handed use scenario di compact phone

**User testing:**
- MVP: Irvine sendiri (persona terbatas, tapi tahu UX)
- Phase 2-3: Bila ada sharer dengan disabilitas, libatkan early
- Phase 3 sharing: usability test dengan 3-5 sharers (varied tech literacy)

### Implementation Guidelines

#### For Solo Developer (Irvine)

**Responsive checklist saat build feature:**
1. Test di emulator small (360dp) dan standard (412dp) sebelum commit
2. Pakai `MediaQuery` untuk akses device size, hindari hardcoded dimensions
3. Pakai `Flexible`, `Expanded`, `LayoutBuilder` untuk adaptive layout
4. Image pakai `BoxFit.cover` atau `BoxFit.contain` sesuai konteks
5. Avoid `width: 360` hardcoded — gunakan `MediaQuery.of(context).size.width * factor`

**Accessibility checklist saat build feature:**
1. Wrap interactive widgets dengan `Semantics(label: ..., child: ...)` bila label tidak obvious
2. Untuk image decorative: `ExcludeSemantics(child: Image(...))`
3. Heading text: `Semantics(header: true, child: Text(...))`
4. Test dengan TalkBack sebelum merge ke main
5. Color contrast: pakai Material's theme tokens (sudah di-validate)
6. Font scale: jangan hardcode size, pakai `Theme.of(context).textTheme.*`
7. Touch target: minimum tap area 48x48dp, gunakan `InkWell` dengan padding

**Common pitfalls untuk dihindari:**
- Hardcoded font size di luar TextTheme
- Hardcoded color di luar ColorScheme
- `Container(width: ..., height: ...)` tanpa pertimbangan responsive
- `IconButton` tanpa `tooltip`
- Color sebagai satu-satunya signal info
- Animation tanpa respect `MediaQuery.disableAnimations` (a11y reduce motion)

#### Reduced Motion Support

Untuk user dengan vestibular disorder atau prefer minimal animation:
- Cek `MediaQuery.of(context).disableAnimations`
- Bila true: skip non-essential animations, gunakan instant transitions
- Critical untuk: page transitions, count-up animation, scroll-driven animation
