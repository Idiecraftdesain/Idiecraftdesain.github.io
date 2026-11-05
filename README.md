# IDIE CRAFT DESAIN — Landing Page

Landing page statis (HTML + CSS + JS murni, tanpa build tool, tanpa framework).
Cukup buka `index.html` di browser. Tidak perlu install apa pun.

---

## Struktur File

```
LandingPageIDIE/
├── index.html              → seluruh isi halaman
├── README.md               → file ini
└── assets/
    ├── css/
    │   └── style.css        → semua tampilan + PALET WARNA
    └── js/
        └── main.js          → semua interaksi
```

---

## Cara Membuka

1. Buka folder `D:\LandingPageIDIE`
2. Klik dua kali `index.html`

Atau kalau mau lebih rapi (biar hot reload), buka lewat VS Code → klik kanan
`index.html` → **Open with Live Server**.

---

## PALET WARNA — ATURAN 60 / 30 / 10

Warna tetap (ink, violet, emas pasir). Yang diatur sekarang adalah **porsinya**:

| Porsi | Peran | Hex | Dipakai di |
|-------|-------|-----|------------|
| 60% | Dominan — Ink | `#0B0B0F` | latar halaman, panel, kartu, area kosong |
| 30% | Pendukung — Violet | `#8F7BE8` | aurora latar, wash section, border hover, centang, paruh kedua gradasi judul |
| 10% | Aksen — Gold | `#D8C48A` | tombol utama, label section, badge, angka, panah |

Semua nilai ada di **satu tempat**: `assets/css/style.css` → blok `:root`.

| Variabel | Fungsi |
|----------|--------|
| `--c-dominant` | ink 60% |
| `--c-surface`, `--c-surface-2` | panel dan kartu |
| `--c-support`, `--c-support-deep`, `--c-support-soft` | keluarga violet 30% |
| `--c-support-wash` | wash ungu tipis untuk section selang-seling |
| `--c-highlight`, `--c-highlight-2` | emas 10% |
| `--c-text`, `--c-muted`, `--c-line` | teks dan garis |
| `--c-bg`, `--c-accent`, `--c-accent-2` | alias lama, tetap jalan supaya komponen tidak perlu diubah |

### Latar bergerak

Layer latar ada di `index.html` (`.bg-scene`) dan digerakkan dua tempat:

- CSS (`style.css` bagian `1B`) — aurora, pita cahaya, grid, grain
- JS (`main.js` bagian `12`) — debu partikel di `<canvas id="bgDust">`

Kalau mau latarnya diam: hapus blok `.bg-scene` di HTML, atau biarkan saja —
`prefers-reduced-motion` sudah otomatis mematikan semua animasi.

### Mengatur intensitas latar

| Yang mau diubah | Di mana |
|---|---|
| terang/gelap aurora | `opacity` pada `.aurora-violet-1/2/3` dan `.aurora-gold` |
| kecepatan gerak | durasi `animation` pada masing-masing `.aurora` |
| kepadatan debu | pembagi `area / 16000` di `main.js` |
| gelapnya tepi layar | `.bg-vignette` |

---

## Bagian yang Perlu Diganti Sebelum Dipakai Beneran

| Lokasi | Yang diganti |
|--------|--------------|
| `index.html` → section CTA & footer | Nomor WhatsApp `6281234567890` → nomor asli |
| `index.html` → footer | Email & username Instagram/TikTok |
| `index.html` → `.work-grid` | Kartu portofolio dummy → foto karya asli |
| `index.html` → `.slide` | Testimoni dummy → testimoni asli |

### Cara mengganti kartu portofolio dengan gambar asli

Cari blok ini di `index.html`:

```html
<div class="work-thumb"><span class="work-mark">K</span></div>
```

Ganti jadi:

```html
<div class="work-thumb">
  <img src="assets/img/kopi-senja.jpg" alt="Logo Kopi Senja">
</div>
```

Lalu tambahkan di `style.css`:

```css
.work-thumb img { width: 100%; height: 100%; object-fit: cover; }
```

Buat folder `assets/img/` untuk menaruh gambarnya.

---

## Fitur yang Sudah Ada

- Responsif penuh (desktop, tablet, HP)
- Smooth scroll dengan offset header
- Progress bar scroll di atas
- Header blur yang mengecil saat scroll
- Menu mobile dengan animasi hamburger
- Reveal on scroll bertahap (IntersectionObserver)
- Animasi angka statistik
- Tilt 3D pada kartu hero
- Cursor glow (khusus perangkat dengan mouse)
- Slider testimoni (tombol, dot, swipe, autoplay)
- Accordion FAQ
- Highlight menu aktif sesuai posisi scroll
- Tombol kembali ke atas
- Menghormati `prefers-reduced-motion`
- Latar aurora bergerak (violet + emas) dengan debu partikel canvas
- Porsi warna dijaga 60 / 30 / 10

---

## Catatan Teknis

- Font: Plus Jakarta Sans via Google Fonts. Kalau offline, otomatis pakai font
  sistem — tampilan tetap aman.
- Warna memakai `color-mix()`. Didukung Chrome/Edge 111+, Firefox 113+,
  Safari 16.2+. Kalau perlu dukungan browser sangat lama, ganti `color-mix`
  dengan nilai rgba manual.
- Tidak ada dependensi eksternal selain font.
