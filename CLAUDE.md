# CLAUDE.md

Konteks proyek untuk Claude Code. File ini dibaca otomatis tiap sesi — jangan dihapus.

## Apa ini

Halaman itinerary **open trip Banyuwangi 3 hari** (2–4 Juli 2025) untuk perjalanan pribadi (Abdul Malik & Qibty). Satu file HTML statis: `index.html`. Dibuka langsung di browser, lalu disimpan ke PDF via Ctrl/Cmd+P.

## Stack & arsitektur

- **Vanilla HTML + CSS murni dalam satu file** (`index.html`). Seluruh CSS ada di dalam `<style>` di `<head>`.
- **TIDAK ADA JavaScript.** Ini constraint keras. Versi awal sempat pakai `onerror`/`onclick` inline dan memicu "script error" di viewer tertentu. Semua JS sudah dibuang. **Jangan menambahkan `<script>`, `onclick`, `onerror`, atau atribut event handler apa pun.** Kalau sebuah fitur butuh JS, tanyakan dulu ke user sebelum menambahkannya.
- **Font**: Google Fonts — `Sora` (display/heading) + `Inter` (body), via `<link>` di head.
- **Tema visual**: glassmorphism + efek 3D. Latar gradient vulkanik gelap (toska Ijen → jingga Pulau Merah), kartu kaca buram (`backdrop-filter: blur`), border tipis bercahaya, transform `perspective/rotateX/rotateY` untuk kesan 3D, dua orb cahaya mengambang (`body::before/::after`).
- **Animasi 3D (CSS murni, tanpa JS)**: entrance `@keyframes riseIn` (`animation-fill-mode: backwards`) pada `.dayhead,.rec,table,.sectit,.warn,.foot`. **Kartu** `.card` memakai DUA animasi: `riseIn` (sekali) + `floatCard` (melayang 3D nonstop); tiap kartu di-desync via `animation-duration` per `nth-of-type`; saat hover dipakai `animation-play-state:paused` + `.card:hover transform … !important` agar tilt menang atas animasi. Float kontinu lain: `.daynum` (daynumFloat), `.sectit .ic` (icFloat), `.hero` (heroBreath), `.chip` (chipBob). Kilau menyapu foto: `.imgwrap::before` (shine). Orb latar: float1/float2. Hero animasi mati di mobile; semua animasi dipaksa mati & `opacity:1` di `@media print` dan `prefers-reduced-motion` (catatan: kalau macOS "Reduce Motion" aktif, SEMUA animasi mati — bukan bug).
- **Gaya nama kegiatan**: kolom Aktivitas memakai judul fun + emoji, sering menyebut "Qibty" / "Ayah & Qibty" / "Mama Yani Cs". Kolom Lokasi/Catatan tetap berisi info faktual & tips.

## Konvensi penting (jangan dilanggar)

1. **Nol JavaScript** — lihat di atas.
2. **Foto** kini memakai **file lokal di `assets/`** (disediakan user) — `src="assets/<nama>.jpg"`, path relatif, tak butuh internet. File: `santika`, `djawatan`, `green-island`, `pulau-merah`, `menjangan`, `tabuhan`, `baluran`, `ijen`, `hotel-dialog`. Kartu hotel (Santika & Dialoog) di section Hotel memakai `<img class="rec-img">`. Bila perlu foto baru, tambahkan ke `assets/` dan rujuk path relatif. (Riwayat: dulu pakai endpoint Wikimedia `Special:FilePath` + beberapa proxy area sekitar; sudah diganti foto asli user.)
3. **Link Google Maps** memakai format resmi dengan `place_id` (bukan sekadar nama):
   `https://www.google.com/maps/search/?api=1&query=<Nama+URL+encoded>&query_place_id=<PLACE_ID>`
   Semua tautan memakai class `.gmap` dan `target="_blank" rel="noopener"`.
4. **Aman untuk cetak PDF**: ada blok `@media print` yang mematikan animasi/tilt, mencegah kartu terpotong (`break-inside: avoid`), dan mempertahankan warna latar (`print-color-adjust: exact`). Jaga blok ini tetap berfungsi saat mengedit.
5. **Responsif**: ada breakpoint `@media (max-width:560px)` dan dukungan `prefers-reduced-motion`. Pertahankan.

## Struktur konten

- **Hero** — judul "Banyuwangi", subjudul tanggal, chip ringkasan, hint cara simpan PDF.
- **Day 0 — Kamis 1 Juli** (badge amber): perjalanan mandiri Malang→Banyuwangi, berangkat 13:00, check-in Hotel Santika.
- **Day 1 — Jumat 2 Juli**: Djawatan · Pantai Mustika · Green Island · Pulau Merah.
- **Day 2 — Sabtu 3 Juli**: Grand Watu Dodol · Pulau Menjangan · Pulau Tabuhan · TN Baluran; malam pindah ke Dialoog.
- **Day 3 — Minggu 4 Juli**: penjemputan 00:30 → Kawah Ijen Bluefire → sunrise → drop off.
- **Section Hotel**: Santika (2 malam), Dialoog (1 malam).
- **Section Tempat Makan**: Sego Tempong Mbok Wah, Soto Ayam P. Slamet, Pulo Merah Cafe.
- **Section Rincian Biaya**: `<table class="budget">` Item/Rincian/Biaya + baris `<tr class="total">`. Total estimasi ± Rp 9.230.800 (termasuk estimasi makan rest area Rp 200rb yang belum dipastikan user; BBM+tol dihitung PP, pulang lewat jalur Pasuruan; jet ski Qibty Rp450rb; beberapa Grab hotel↔meeting point & antar-hotel).
- **Footer**: tips (sholat Jumat Hari 1, perlengkapan Ijen, konfirmasi e-ticket ke operator).

### Peserta

- **Ayah (Abdul Malik) & Qibty**: open trip penuh, berangkat Kamis 1 Juli naik mobil pribadi dari Malang.
- **Mama Yani, Aksa & Atan**: menyusul Sabtu 3 Juli naik KA Eksekutif dari Malang (08:50 → tiba 14:55), lalu Grab ke Dialoog. Tercatat di tabel jadwal Day 2 & section biaya.

### Pola markup yang dipakai ulang

- Header hari: `.day > .dayhead > .daynum + .daytitle`
- Tabel jadwal: `<table>` kolom Jam / Aktivitas / Lokasi-Catatan / **Biaya** (4 kolom)
- Tabel biaya: `<table class="budget">` kolom Item / Rincian / Biaya, baris akhir `<tr class="total">`
- Kartu destinasi: `.card > .imgwrap(.img) + .body(.time, h3, .loc, p, a.gmap)`
- Kartu rekomendasi: `.rec > .top(h3 + .rate) + .tag + p + a.gmap`
- Peringatan: `.warn`
- Judul section: `.sectit > .ic + h2`

## Menjalankan / preview

File statis — tidak perlu build. Pilih salah satu:

```bash
# buka langsung
open index.html        # macOS
xdg-open index.html    # Linux

# atau live server (auto-reload saat diedit)
npx serve .
```

Simpan ke PDF: buka di browser → tunggu foto termuat → Ctrl/Cmd+P → Save as PDF.

## Catatan fakta perjalanan (verifikasi sebelum berangkat)

- Kawah Ijen **tutup setiap Jumat minggu pertama** (Ijen Rijik). Minggu 4 Juli 2025 aman.
- TN Baluran **tutup setiap Senin**.
- E-ticket Ijen via `tiket.bbksdajatim.org` + surat sehat — biasanya diurus operator open trip; konfirmasi ke penyelenggara.
- Hari 1 jatuh hari Jumat → sisihkan waktu sholat Jumat di sela perjalanan Djawatan→Mustika.
- Jam pada Day 1–3 mengikuti jadwal open trip dan dapat berubah sesuai operator.

## Permintaan umum yang mungkin diminta user

- Mengganti/menambah destinasi, hotel, atau tempat makan (ikuti pola markup + sertakan link `.gmap` ber-`place_id`).
- Menyesuaikan tanggal/jam.
- Mengganti foto proxy dengan foto asli user (ganti `src` `<img>` terkait; bila file lokal, taruh di `assets/` dan rujuk path relatif).
- Menyetel intensitas efek kaca atau membuat latar versi terang (hemat tinta saat cetak).
- Konversi ke project **Next.js 15 + Tailwind + shadcn/ui** bila user ingin pindah ke stack utamanya.
