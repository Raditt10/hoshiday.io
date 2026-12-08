<div align="center">

<img src="./.github/banner.svg" alt="Hoshi-Day.IO banner" width="100%" />

# Hoshi-Day.IO

**Countdown ulang tahun karakter fiksi favorit kamu, dengan gaya UI ala Phantom Thieves.**

[![React](https://img.shields.io/badge/React-18-20232A?style=flat&logo=react&logoColor=61DAFB)](https://react.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38B2AC?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-0055FF?style=flat&logo=framer&logoColor=white)](https://www.framer.com/motion/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[Live Demo](https://hoshiday.rafadityas.web.id) · [Laporkan Bug](https://github.com/Raditt10/hoshiday.io/issues) · [Ajukan Fitur](https://github.com/Raditt10/hoshiday.io/issues)

</div>

---

## Daftar Isi

- [Tentang Project](#tentang-project)
- [Preview](#preview)
- [Fitur](#fitur)
- [Tech Stack](#tech-stack)
- [Memulai](#memulai)
- [Scripts](#scripts)
- [Routing](#routing)
- [Struktur Project](#struktur-project)
- [Menambah Karakter](#menambah-karakter)
- [Deployment](#deployment)
- [Kontribusi](#kontribusi)
- [Lisensi](#lisensi)

## Tentang Project

**Hoshi-Day.IO** adalah aplikasi web single-page untuk melacak hari ulang tahun karakter anime dan game. Pengguna memasukkan nama target dan tanggal lahir, memilih karakter pengantar, lalu mendapatkan halaman hitung mundur real-time yang dapat dibagikan lewat tautan atau QR Code.

Seluruh data disimpan di sisi klien (URL dan `localStorage`), sehingga aplikasi tidak memerlukan backend.

## Preview

<table align="center">
  <tr>
    <td><img src="public/screenshot/Screenshot%202026-02-15%20023604.png" alt="Mission Briefing" width="300" /></td>
    <td><img src="public/screenshot/Screenshot%202026-02-15%20023613.png" alt="Target Details" width="300" /></td>
    <td><img src="public/screenshot/Screenshot%202026-02-15%20023636.png" alt="Countdown" width="300" /></td>
  </tr>
  <tr align="center">
    <td>Mission Briefing</td>
    <td>Target Details</td>
    <td>Countdown</td>
  </tr>
</table>

## Fitur

| Fitur | Deskripsi |
|-------|-----------|
| **Mission Briefing** | Intro animasi dengan video dan efek chroma key. |
| **Target Details Form** | Input nama target, tanggal lahir, dan karakter pengantar. |
| **Character Roster** | Grid karakter dengan pencarian real-time (Jujutsu Kaisen, Attack on Titan, Resident Evil, Love and Deepspace, dll). |
| **Countdown Real-Time** | Hitung mundur hari, jam, menit, dan detik dengan fase status: *Calm*, *Intense*, *Critical*, *Imminent*. |
| **Share via QR Code** | QR Code unik per countdown dan salin tautan sekali klik. |
| **UI/UX Bergaya Komik** | Font Bangers, panel komik, loading screen video, dan toast notifikasi kustom. |

## Tech Stack

| Kategori | Teknologi |
|----------|-----------|
| Framework | [React 18](https://react.dev) (Create React App / `react-scripts`) |
| Routing | [React Router DOM 6](https://reactrouter.com) |
| Styling | [Tailwind CSS 3](https://tailwindcss.com), PostCSS, Autoprefixer |
| Animasi | [Framer Motion](https://www.framer.com/motion/) |
| QR Code | [qrcode.react](https://github.com/zpao/qrcode.react) |
| Penyimpanan | `localStorage` (tanpa backend) |

## Memulai

### Prasyarat

- [Node.js](https://nodejs.org) 18 atau lebih baru
- [pnpm](https://pnpm.io) (disarankan) atau npm

### Instalasi

```bash
git clone https://github.com/Raditt10/hoshiday.io.git
cd hoshiday.io
pnpm install        # atau: npm install
pnpm start          # atau: npm start
```

Aplikasi berjalan di `http://localhost:3000`.

### Environment Variables

File `.env` hanya berisi pengaturan build CRA, tidak ada secret:

| Variabel | Fungsi |
|----------|--------|
| `ESLINT_NO_DEV_ERRORS` | Error ESLint tidak memblokir dev server. |
| `DISABLE_ESLINT_PLUGIN` | Menonaktifkan plugin ESLint saat build. |

## Scripts

| Perintah | Keterangan |
|----------|------------|
| `pnpm start` | Menjalankan dev server dengan hot reload. |
| `pnpm build` | Membuat build produksi di folder `build/`. |
| `pnpm test` | Menjalankan test runner (Jest). |

## Routing

| Path | Halaman |
|------|---------|
| `/` | Home: mission briefing dan form target. |
| `/characters` | Character roster. |
| `/mission/:name/:day/:month` | Countdown untuk target. |
| `/mission/:name/:day/:month/:character` | Countdown dengan karakter pengantar. |

Contoh: `/mission/Rafa/17/8/gojo`

## Struktur Project

```text
hoshiday.io/
├── public/
│   ├── avatar/          # Gambar karakter
│   ├── chibi/           # Gambar chibi karakter
│   ├── screenshot/      # Screenshot untuk README
│   └── index.html
├── src/
│   ├── components/
│   │   ├── features/    # QRCodeModal
│   │   ├── layout/      # Layout utama
│   │   └── ui/          # BackButton, DatePicker, Footer, LoadingScreen, SearchBar, Warning
│   ├── data/            # characters.js (database karakter)
│   ├── hooks/           # useCountdown
│   ├── pages/           # Home, CharacterRoster, Countdown
│   ├── services/        # CountdownService (localStorage)
│   ├── utils/           # dateHelpers, dateUtils
│   ├── App.js
│   └── index.js
├── tailwind.config.js
├── postcss.config.js
└── package.json
```

## Menambah Karakter

1. Simpan gambar karakter (format `.webp` disarankan) di `public/avatar/`.
2. Tambahkan entri baru di `src/data/characters.js`:

```js
{
  id: 'gojo',                       // dipakai di URL, harus unik
  name: 'GOJO SATORU',
  desc: 'Special Grade',
  img: '/avatar/Gojo_satoru.webp',
  stats: { power: 99, speed: 95, technique: 99 },
  universe: 'JUJUTSU KAISEN'
}
```

## Deployment

```bash
pnpm build
```

Isi folder `build/` dapat di-deploy ke static hosting mana pun (GitHub Pages, Vercel, Netlify). Karena memakai client-side routing, pastikan hosting mengarahkan semua path ke `index.html`.

## Kontribusi

1. Fork repository ini.
2. Buat branch fitur: `git checkout -b feat/nama-fitur`
3. Commit perubahan: `git commit -m "feat: deskripsi singkat"`
4. Push branch: `git push origin feat/nama-fitur`
5. Buka Pull Request.

## Lisensi

Didistribusikan di bawah [MIT License](LICENSE). © 2026 Raditt10, Kanjirouu.

Seluruh karakter dan aset terkait adalah milik pemegang hak cipta masing-masing dan digunakan untuk tujuan fan-made non-komersial.
