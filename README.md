# Latihan Slicing Level 1 — StudioKita

![HTML5](https://img.shields.io/badge/HTML5-semantic-orange) ![CSS3](https://img.shields.io/badge/CSS3-Flexbox%20%7C%20Grid-blue)

Mini portfolio website hasil latihan slicing Level 1: mengubah desain referensi menjadi halaman website yang responsive menggunakan HTML dan CSS murni, tanpa framework.

## Preview

![Preview StudioKita](screenshot.png)

## Live Demo

> Tambahkan link demo kamu di sini setelah deploy (Vercel / Netlify / GitHub Pages).

- **Demo:** _(isi link demo di sini, contoh: https://latihan-level1.vercel.app)_
- **Repository:** https://github.com/ahmadsolehmihardi/latihanlevel1

## Tentang Project

Project ini adalah latihan pertama dari rangkaian latihan slicing Figma untuk persiapan melamar kerja sebagai Frontend Developer freelance remote. Fokus utama Level 1 adalah membangun fondasi layout yang benar sebelum masuk ke JavaScript di level berikutnya.

Yang dikerjakan pada project ini:

- Navbar dengan logo, menu navigasi, tombol CTA, dan hamburger untuk mobile
- Hero section dua kolom: teks (badge, judul, paragraf, tombol, statistik) dan area ilustrasi
- Section Keunggulan dengan 3 kartu
- Banner CTA dan footer

## Teknologi yang Digunakan

- **HTML5 semantic** — `header`, `nav`, `main`/`section`, `footer`, heading hierarchy yang benar
- **CSS3** — Flexbox untuk navbar/hero, Grid untuk kartu, CSS variables di `:root`
- **Google Fonts** — Inter

## Teknik yang Dipelajari

- Menyusun layout Flexbox (dua kolom, `space-between`, alignment)
- Membuat grid kartu yang sama lebar dengan `repeat(3, 1fr)`
- Menyimpan warna & ukuran ke CSS variables agar mudah diubah
- Responsive design dengan breakpoint **768px** (tablet) dan **480px** (HP): hero dan kartu menumpuk 1 kolom, menu navbar disembunyikan di HP
- Hover effect pada tombol dan kartu dengan `transition`

## Struktur File

```
latihanlevel1/
├── index.html     # Struktur halaman (semantic HTML)
├── style.css      # Semua styling, variables, dan media queries
└── screenshot.png # Tangkapan layar untuk preview README ini
```

## Cara Menjalankan

Tidak perlu instalasi apa pun:

1. Clone repo ini: `git clone https://github.com/ahmadsolehmihardi/latihanlevel1.git`
2. Buka `index.html` langsung di browser, **atau**
3. Jalankan dengan Live Server di VS Code untuk hasil terbaik.

## Responsive

| Perangkat | Lebar | Tampilan |
|---|---|---|
| Desktop | 1440px | Hero 2 kolom, 3 kartu sejajar |
| Tablet | 768px | Hero & kartu menumpuk 1 kolom |
| HP | 360px | Menu hilang, tombol CTA tetap terlihat, tidak ada scroll horizontal |

## Catatan

- Level 1 sengaja hanya menggunakan HTML & CSS murni (tanpa Bootstrap/Tailwind) untuk melatih fondasi layout.
- Gambar pada hero masih berupa placeholder; pada project sungguhan akan diganti aset asli dari Figma.
- JavaScript akan mulai dipakai pada Level 3 (slider, accordion, validasi form).

---

Dibuat sebagai latihan slicing untuk persiapan melamar kerja sebagai Frontend Developer freelance remote.
