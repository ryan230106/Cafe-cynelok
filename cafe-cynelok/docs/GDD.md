# GAME DESIGN DOCUMENT (GDD) — FINAL
**Kelompok Timur Bercerita**
**Nama Game:** CAFE CYNELOK: Coffee & Dessert Management
**Genre:** Arcade Cooking Management / Time Management Simulator
**Versi Build Final:** v1.0-uas (Build v0.4 – Christmas Edition)
**Tanggal Finalisasi:** 15 Desember 2026
**Platform:** Web Browser (HTML5), satu berkas build `index.html`

> Sumber: `Final_GDD_docx.pdf`. Gambar/flowchart/screenshot ada di PDF aslinya (Gambar 1–17); di sini hanya teks.

---

## 1. GAME OVERVIEW & CONCEPT

### Story Synopsis
Cyntia, Elko, dan Okin bermimpi membuka kedai kopi bernama CYNELOK, singkatan dari nama mereka bertiga. Okin pergi tanpa pamit, sehingga Cyntia dan Elko membuka kafe sendiri. Pada awal gameplay Okin kembali untuk meminta maaf dan merebut tempatnya. Pemain menjadi barista sekaligus pengelola kafe yang melayani pelanggan secepat dan seefisien mungkin agar CYNELOK menjadi kafe kopi & dessert terfavorit. Cerita disampaikan dalam **empat adegan visual novel** dan ditutup dengan pilihan sikap terhadap Okin; pilihan disimpan di perangkat tetapi belum memengaruhi gameplay.

### Game Elements
* **Core Verbs:** Tap/Klik untuk memilih mesin kopi & varian rasa, memasukkan adonan Croissant/Cromboloni ke oven, mengambil pastry matang ke piring saji, dan memilih rasa topping. Tap pelanggan untuk menyajikan item yang dipegang. Tombol Sampah untuk membuang item salah/gosong. Tap to Upgrade di Toko untuk peningkatan alat dapur, bahan, dan dekorasi.
* **Objectives:** Melayani pesanan tepat waktu sebelum *patience bar* habis dan mengumpulkan koin ≥ **Target Koin** saat shift berakhir.
* **Challenges:** Batas waktu shift, **Rush Hour pada 25% waktu terakhir (mulai Level 6)**, slot dapur terbatas, pastry gosong, **batas jumlah pelanggan yang boleh pergi**, dan perbedaan kesulitan antar-mode.
* **Resources:** Koin (koin shift & saldo dompet), Sisa Waktu Shift, **XP pemain**, Kapasitas Slot Dapur (3 Mesin Kopi, 6 Piring Saji, 3 Oven).
* **Player:** Single Player.

### Technical Specs
2D Vector & Pixel-Retro UI Art, First-Person Counter Perspective. Web Browser (HTML5) PC & mobile; HTML5 Canvas (efek salju dan hujan), CSS3, JavaScript ES6+, **Web Audio API** (SFX & musik), `localStorage` (progres, pengaturan, penanda backstory).

---

## 2. GAMEPLAY & GAME FLOW

### Ringkasan Gameplay
Dari counter view, **tiga pelanggan** datang membawa balon pesanan berisi minuman kopi (Susu Gula Aren, Moka, Caramel, Vanilla, Americano) dan dessert pastry (Croissant & Cromboloni dengan rasa topping). Pemain meracik di dapur bawah, menyajikan sebelum kesabaran habis, dan mengumpulkan koin untuk membuka level berikutnya serta membeli upgrade.

### Alur Pembuka & Fitur Utama (v1.0-uas)
* **Animated Splash Screen:** ±3,5 dtk (fade-in, gentle zoom-in, kilau). Skip: klik / Space / Enter.
* **Main Menu (Christmas Edition):** judul bersalju, partikel salju (canvas ringan yang tidak menghalangi klik), salju di atap/kanopi, lampu hias merah-hijau-emas, karangan bunga di pintu. Tombol Mulai, Pengaturan, Keluar. Label versi v0.4 di pojok kanan bawah.
* **Pengaturan:** toggle Suara, Musik, Tema Natal (default Aktif), dan tombol *Lihat Cerita* (juga ada di Pilih Level).
* **Smart Backstory Flow:** key `cynelok_has_seen_backstory` dicek saat Mulai ditekan. Belum ada → backstory 4 adegan, simpan `true`, lanjut ke Pilih Mode; sudah `true` → langsung Pilih Mode. **Tutorial singkat** tampil sekali di Level 1.
* **Sistem 3 Mode Kesulitan:** 15 level per mode — Mudah (1–3), Sedang (4–7), Sulit (8–11), Ahli (12–15). Progres disimpan di `cynelok_progress_magang`, `cynelok_progress_karyawan`, `cynelok_progress_bos`. Daftar level menampilkan label mode aktif dan tombol Ganti Mode.

| Mode | Deskripsi | Target Koin | Kedatangan Pelanggan | Kesabaran | Panggang |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Anak Magang** | Standar untuk pemula | 1.0× | Standar | Standar | Standar |
| **Karyawan Tetap** | Jam sibuk, antrean ramai | +35% | Lebih cepat 15% | −15% | Standar |
| **Bos Besar** | Tantangan maksimal | +70% | Lebih cepat 30% | −25% | Lebih cepat gosong |

* **Interactive Multi-Station Kitchen & Combo System:** 3 Mesin Kopi, 6 Piring Saji, panel Rasa Pastry, 3 Oven, Combo Multiplier.
* **Tema Natal di Gameplay:** aksesori Natal acak pada pelanggan (topi Santa, tanduk rusa, syal rajut, earmuffs); pohon Natal berlampu kerlip, kaus kaki gantung, garland jendela, salju di luar jendela; panel dapur hijau pinus/cranberry/emas; piring motif Natal; pastry bertabur gula salju & holly; jingle lonceng saat pesanan selesai.
* **Upgrade Store:** Peralatan Dapur, Bahan Makanan, Dekorasi & Kafe (termasuk tema suasana kafe).

---

## 3. GAME FLOWCHART
*(Gambar 1 & 2 pada PDF asli.)*

**Alur 1 — Navigasi:** Start → Splash → Main Menu → Mulai → cek `has_seen_backstory` (Ya: Backstory 4 adegan + simpan flag) → Pilih Mode → Pilih Level 1–15 → Detail Level (target, waktu, kesabaran, batas pergi) → (Tutorial sekali di Level 1) → Load Scene Game. Jalur opsional: Ganti Mode, Toko Upgrade, Lihat Cerita, Pengaturan.

**Alur 2 — Core Loop satu shift:**
1. **Mulai Shift:** timer 75–117 dtk, target koin sesuai mode & level, reset combo, Rush Hour di 25% waktu akhir (level ≥ 6).
2. **Pelanggan Datang:** spawn sesuai interval mode (×0,55 saat Rush), 3 kursi, aksesori Natal acak, balon pesanan + patience bar.
3. **Terima Pesanan:** 1–3 item per pelanggan (kopi 5 varian dan/atau Croissant/Cromboloni + rasa).
4. **4a Racik Kopi:** pilih mesin (1–3) → varian rasa; seduh ±3 dtk → badge nama kopi "SIAP!" + cangkir berwarna. **4b Panggang Pastry:** tap Croissant/Cromboloni → oven (3,5 dtk) → ambil saat HANGAT → pilih rasa; terlalu lama = GOSONG.
5. **Cek item vs pesanan:** *Sesuai* → sajikan (+koin: Kopi 120, Croissant 150, Cromboloni 180, × combo maks ×2,0). *Tidak* → buang (item salah −20 koin; pastry gosong −15 koin; combo reset).
6. **Cek kondisi pelanggan:** patience habis → pelanggan marah & pergi (pelanggan pergi +1, combo reset).
7. **Kondisi akhir:** pelanggan pergi ≥ batas level → KAMU KALAH. Waktu habis: koin ≥ target → **KAMU MENANG** (1–3 bintang pada ≥1×, ≥1,25×, ≥1,5× target; bonus level + XP; level berikutnya terbuka; koin masuk dompet), selain itu KAMU KALAH (koin tetap ke dompet).

---

## 4. PLAYER DEFINITION & PROPERTIES
* **Peran:** Barista & Pengelola Kafe CYNELOK.
* **Player Actions:** Tap/Klik (seduh, oven, ambil ke piring, topping); tap pelanggan (sajikan); tombol Sampah.
* **Progres Mode & Level:** terpisah per mode; gembok terbuka, 1–3 bintang emas.
* **Koin:** umpan balik "+koin", "Kombo xN", SFX gemerincing, progress bar Target di HUD. Koin shift masuk **dompet (saldo awal 1.500)** untuk Toko.
* **Combo Meter:** pengali = 1 + 0,1 × combo beruntun (maks ×2,0; naik dengan upgrade Tanaman Hias); pill ×n di HUD; reset bila item salah, dibuang, atau pelanggan pergi marah.
* **XP & Level Pemain:** Level Pemain = 1 + XP ÷ 150; membuka item upgrade tertentu.
* **Customer State Machine:** ENTERING → WAITING_NORMAL → IMPATIENT → HAPPY_LEAVE / ANGRY_LEAVE (patience bar berubah warna).
* **Rewards:** Koin, Bonus Level, XP, bintang emas, level baru, upgrade.

---

## 5. USER INTERFACE (UI) & CONTROL LAYOUT
1. **Splash Screen:** logo Timur Bercerita, latar krem hangat, teks "Mempersembahkan..." (Gambar 3).
2. **Main Menu Natal** (Gambar 4).
3. **Backstory:** visual novel 4 adegan + tombol lewati + layar pilihan sikap (Gambar 5–6).
4. **Pengaturan** (Gambar 7).
5. **Pilih Mode:** 3 kartu dengan deskripsi, parameter, ringkasan progres (bintang & level terbuka), tombol pilih; nuansa kayu hangat, bingkai hijau/merah/emas, holly saat Tema Natal aktif. Kartu Anak Magang menampilkan "Level 1: lulus 1.800 · ★★★ 2.800 koin" (Gambar 8).
6. **Pilih Level:** 15 level, label mode + Ganti Mode, bintang, gembok (tanpa angka), Lihat Cerita, Toko. Font angka **Silkscreen** (cadangan Fredoka/Rubik ExtraBold), warna `#FCE4A6` + bayangan karamel agar 2 dan 8 jelas. Dialog detail: target koin, waktu shift, kesabaran, batas pelanggan pergi (Gambar 9–10).
7. **Gameplay:**
   * **Top Bar (HUD):** badge level, progress bar Target toko, timer, pill combo, tombol Toko, Pause; di bawahnya chip kategori, chip mode, "Dilayani X · Pergi Y/Z", banner RUSH HOUR!.
   * **Center Arena:** 3 pelanggan, balon pesanan + patience bar, dekorasi Natal.
   * **Bottom Area:** 6 Piring Saji & 3 Mesin Kopi di kiri bawah (badge nama varian + cangkir berwarna); panel **Rasa Pastry** (Coklat, Vanilla, Strawberry, Lotus, Pistachio, Caramel) di kanan atas; tombol Croissant & Cromboloni bersebelahan dengan Oven 1–3 di kanan bawah, tombol Sampah di bawahnya (Gambar 11).
8. **Pause Menu:** Lanjutkan, Ulangi shift, Pilih level (Gambar 12).
9. **Victory/Defeat:** bintang, koin shift vs target, kombo terbaik, pelanggan dilayani, bonus level, XP (Gambar 13–14).
10. **Upgrade Store:** 3 tab; header Level Pemain, bar XP, bintang, saldo (Gambar 15–17).

### Daftar Upgrade Store
| Item | Tab | Efek per level | Lv maks | Harga dasar |
| :--- | :--- | :--- | :-: | -: |
| Mesin Kopi | Peralatan Dapur | +10% kecepatan seduh | 5 | 1.000 |
| Oven Pastry | Peralatan Dapur | +10% kecepatan panggang | 5 | 1.200 |
| Wajan Anti Gosong | Peralatan Dapur | +2 dtk toleransi sebelum gosong | 3 | 1.800 |
| Biji Kopi Premium | Bahan Makanan | +8% harga jual semua kopi | 5 | 1.000 |
| Butter Croissant | Bahan Makanan | +12% harga jual Croissant | 5 | 1.100 |
| Pistachio Topping | Bahan Makanan | +15% harga jual Cromboloni | 4 | 1.600 |
| Karamel Spesial | Bahan Makanan | +12% harga jual rasa Caramel | 4 | 2.000 |
| Meja Kayu Jati | Dekorasi & Kafe | +5% kesabaran pelanggan | 5 | 900 |
| Kursi Empuk | Dekorasi & Kafe | +5% kesabaran pelanggan | 5 | 1.100 |
| Tema Kafe Hangat | Dekorasi & Kafe | +5% bonus koin tiap pesanan | 3 | 2.400 |
| Tanaman Hias | Dekorasi & Kafe | +10% bonus kombo | 3 | 800 |
| Tema Suasana Kafe | Dekorasi & Kafe | Klasik (gratis), Pagi Cerah 1.200, Senja Estetik 1.800, Malam Hangat 2.500 | 4 tema | — |

Harga naik tiap level upgrade; sebagian item terbuka pada Level Pemain tertentu.

### Kontrol
| Aksi | Kontrol |
| :--- | :--- |
| Seduh kopi | Tap mesin kopi → tap varian rasa; tunggu ±3 dtk sampai badge nama kopi & "SIAP!" |
| Panggang pastry | Tap Croissant/Cromboloni → tap oven kosong; ambil saat HANGAT sebelum gosong |
| Beri topping | Tap pastry matang (pindah ke piring) → tap rasa di panel Rasa Pastry |
| Sajikan | Tap item di mesin/piring → tap pelanggan yang memesan |
| Buang item | Pilih item salah/gosong → tap Sampah (−20 koin; pastry gosong −15) |
| Jeda / Toko | Tombol Pause dan Toko di HUD |

---

## 6. PLAYTESTING, GAMEPLAY METRICS & BALANCING
5 responden eksternal (P1–P5), lembar observasi + kuesioner singkat.

| Metric | Target Awal | Hasil Aktual | Temuan |
| :--- | :--- | :--- | :--- |
| Completion Time (Lv 1) | 90–120 dtk | Median 64 dtk (60–75) | Terlalu mudah; target 1.100 tercapai jauh sebelum waktu habis |
| Error Rate | ≤ 2 / sesi | Rata-rata 2,8 / sesi | 4/5 lupa varian kopi di mesin; 3 kesulitan karena bahan pastry jauh dari oven |
| First-Attempt Win Rate | 70–85% | 100% (5/5) | Kurva terlalu landai; pemain berpengalaman minta kesulitan bertingkat |

### Refinement yang diterapkan (v1.0-uas)
1. **Kalibrasi Level 1 (Anak Magang):** target 1.100 → **1.800** (Bintang 3: **2.800**); interval pelanggan ±6,5 → ±5,5 dtk.
2. **3 Mode Kesulitan.**
3. **Label varian kopi** (badge teks + warna cangkir) pada mesin.
4. **Relokasi ergonomi dapur:** Mesin Kopi ke kiri bawah; Croissant/Cromboloni bersebelahan dengan Oven 1–3.
5. **Tipografi level** (2 vs 8) & backstory sekali per perangkat.

### Rencana Lanjutan (Post-UAS)
Mode *Endless Rush* + leaderboard harian; SFX per stasiun dapur dan BGM dinamis saat Rush Hour.

---

## 7. TIM, KONTRIBUSI & LISENSI ASET

| Anggota | Peran | Tugas Luaran UAS | Peran Presentasi (10 mnt) |
| :--- | :--- | :--- | :--- |
| **Marfi Missio Christi Pelamonia (71241171)** | Game Designer & Lead | Menyusun & memfinalisasi Final GDD; melengkapi Submission Hub (Lampiran A); memastikan 5 tautan dapat diakses sebelum dikumpulkan ke Eclass | Pitch Pembuka (1 mnt); memimpin Design Defense (3 mnt) |
| **Ryan Giovanno Gerrits "Gio" (71241136)** | Programmer / Developer | Memfinalisasi build HTML5 v0.4 (v1.0-uas), memastikan jalan di itch.io, merapikan GitHub + README + tag/release final | Live Game Demonstration (4 mnt); jawab pertanyaan teknis kode & penyimpanan |
| **Ardhia Keisya Afriyani "Keisya" (71241166), Ketua** | UI/UX Artist & QA Analyst | Satu slide pitch (PPTX/PDF di Drive); video demo ≤ 60 dtk di YouTube; ringkasan bukti playtesting di GDD & itch.io | Mendampingi Design Defense (3 mnt): data playtest, metrik, alasan perbaikan UI/UX |

### Sumber & Lisensi Aset
Aset visual orisinal karya kelompok untuk proyek akademik IT9063. Font Google Fonts *Silkscreen* & *Fredoka* di bawah SIL OFL 1.1 (cadangan Rubik ExtraBold).

---

## LAMPIRAN: GAME PLAY OUTLINE & KEY FEATURES
* **Modes:** Single Player Level Progression, 3 mode kesulitan.
* **Game Levels:** 15 level per mode dengan target koin, batas waktu, kesabaran, dan batas pelanggan pergi yang meningkat; Rush Hour mulai Level 6.
* **Winning:** Target Koin tercapai saat waktu habis. **Losing:** waktu habis sebelum target, atau terlalu banyak pelanggan pergi.
* **End:** KAMU MENANG / KAMU KALAH dengan opsi Level berikutnya, Main lagi/Coba lagi, Ke toko, Pilih level.
* **Why fun:** manajemen waktu cepat, kombo memuaskan, suasana Natal hangat, kepuasan visual dari upgrade dapur dan tema kafe.
* **Design Guidelines:** 2D Vector hangat dengan sentuhan Pixel-Retro; interface dapur di area bawah agar mudah dijangkau tap/klik; ritme menantang tanpa antarmuka rumit.
