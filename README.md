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
    ├── image/
    │   ├── logo-mark.png    → monogram D (header, footer, favicon)
    │   ├── logo-full.png    → lockup lengkap (kartu showcase di hero)
    │   ├── favicon.png      → ikon tab browser
    │   ├── Creative_Studio.PNG
    │   └── Rektr.PNG
    └── js/
        └── main.js          → semua interaksi
```

### Logo

Logo asli diambil dari `idiecraft2.PNG` (file 1254×1254, latar transparan),
lalu dipotong jadi dua:

| File | Isi | Dipakai di |
|------|-----|------------|
| `assets/image/logo-mark.png` | monogram D saja | header, footer, favicon |
| `assets/image/logo-full.png` | D + tulisan IDIE CRAFT + DESAIN | kartu showcase di hero |
| `assets/image/favicon.png` | monogram di atas latar ink 128×128 | ikon tab browser |

Warnanya putih, jadi otomatis menyatu di atas latar gelap. Kalau mau ganti logo
lagi, cukup timpa ketiga file itu dengan nama yang sama — HTML dan CSS tidak
perlu disentuh.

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
| `index.html` → `.work-grid` | Kartu portofolio dummy → foto karya asli |
| `index.html` → `.slide` | Testimoni dummy → testimoni asli |

### Cara mengganti kartu portofolio dengan gambar asli

Cari blok ini di `index.html` (kartu yang belum punya gambar asli):

```html
<div class="work-thumb"><span class="work-mark">K</span></div>
```

Ganti jadi:

```html
<div class="work-thumb has-img">
  <img src="assets/image/kopi-senja.png" alt="Logo Kopi Senja">
</div>
```

Class `has-img` bikin gambar ditampilkan utuh (bukan dipotong `cover`) dengan
padding di dalam kartu — cocok untuk logo yang punya latar terang. Tanpa class
itu, gambar akan mengisi penuh kartu dan pinggirnya terpotong.

Taruh gambarnya di `assets/image/`.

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
- Logo asli (monogram D + lockup) dipasang di header, footer, showcase, dan favicon

---

## Catatan Teknis

- Font: Plus Jakarta Sans via Google Fonts. Kalau offline, otomatis pakai font
  sistem — tampilan tetap aman.
- Warna memakai `color-mix()`. Didukung Chrome/Edge 111+, Firefox 113+,
  Safari 16.2+. Kalau perlu dukungan browser sangat lama, ganti `color-mix`
  dengan nilai rgba manual.
- Tidak ada dependensi eksternal selain font.
