# ☕ CAFE CYNELOK: Coffee & Dessert Management

> Arcade Cooking Management / Time Management Simulator — **Christmas Edition**
> **Kelompok Timur Bercerita** · UAS Desain Game IT9063, Semester Gasal 2026/2027

**Versi:** v1.0-uas (Build v0.4 – Christmas Edition) · **Tag GitHub:** `v1.0-uas` · **Finalisasi:** 15 Desember 2026
**Platform:** Web Browser (HTML5 Canvas, CSS3, JavaScript ES6+, Web Audio API) — PC & Mobile
**Target player:** Casual & Mid-core gamers (13–30 tahun)

## 🔗 Tautan Pengumpulan
| Berkas | Tautan |
|---|---|
| Playable Game (itch.io) | https://marfixxx.itch.io/cynelok-coffee-dessert-management |
| Source Code | https://github.com/M4RFI/cafe-cynelok |
| Video Demo | https://youtu.be/gsD137eUq-A |
| Final GDD | [`docs/GDD.md`](docs/GDD.md) (versi Google Docs tertaut di [`docs/SUBMISSION.md`](docs/SUBMISSION.md)) |
| Slide Pitch | lihat [`docs/SUBMISSION.md`](docs/SUBMISSION.md) |

## 👥 Tim
| Nama | NIM | Peran |
|---|---|---|
| Marfi Missio Christi Pelamonia | 71241171 | Game Designer & Lead |
| Ryan Giovanno Gerrits ("Gio") | 71241136 | Programmer / Developer |
| Ardhia Keisya Afriyani ("Keisya", Ketua) | 71241166 | UI/UX Artist & QA Analyst |

## Cerita Singkat
Cyntia, Elko, dan Okin bermimpi membuka kedai kopi **CYNELOK**. Okin pergi tanpa pamit, lalu kembali untuk meminta maaf. Pemain menjadi barista sekaligus pengelola kafe agar CYNELOK menjadi kafe kopi & dessert terfavorit. Cerita disampaikan dalam 4 adegan visual novel.

## Fitur Utama
- Splash screen Timur Bercerita (±3,5 dtk, bisa di-skip) & Main Menu Christmas Edition
- Smart backstory (sekali per perangkat) + tutorial sekali di Level 1
- 3 mode kesulitan: Anak Magang, Karyawan Tetap, Bos Besar (progres terpisah)
- 15 level per mode (Mudah 1–3, Sedang 4–7, Sulit 8–11, Ahli 12–15), Rush Hour mulai Level 6
- Dapur multi-stasiun: 3 mesin kopi, 6 piring saji, panel Rasa Pastry, 3 oven + Combo (hingga ×2,0)
- Upgrade Store (Peralatan Dapur, Bahan Makanan, Dekorasi & Kafe, Tema Suasana), XP & Level Pemain
- Tema Natal yang bisa diaktifkan/dinonaktifkan

## Cara Menjalankan Source
Clone/unduh repo, lalu buka `index.html` di browser modern (Chrome/Edge/Firefox) atau pakai Live Server (VS Code):
```bash
python3 -m http.server 8000   # http://localhost:8000
```

## Struktur Repository
```
cafe-cynelok/
├── index.html      # build final satu berkas (v1.0-uas, TIDAK diubah)
├── assets/         # (opsional) aset terpisah
├── docs/           # GDD.md, SUBMISSION.md
├── point.md
├── LICENSE
└── README.md
```
> `index.html` adalah build final yang dikumpulkan (sudah mandiri; hanya memuat Google Fonts dari internet) dan tidak boleh diubah.

## Lisensi
Kode: MIT. Aset visual orisinal © Kelompok Timur Bercerita. Font Silkscreen & Fredoka: SIL OFL 1.1.
