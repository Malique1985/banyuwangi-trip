# Itinerary Banyuwangi — Open Trip 3 Hari

Halaman itinerary perjalanan **Banyuwangi, 2–4 Juli 2025** (open trip + perjalanan mandiri dari Malang). Satu file HTML statis dengan tampilan **glassmorphism + 3D**, lengkap dengan foto destinasi dan tautan Google Maps di setiap tempat. Dibuat untuk dibuka di browser dan disimpan sebagai PDF.

## Cuplikan isi

- **Kamis 1 Juli** — berangkat dari Malang (mobil pribadi, 13:00), check-in Hotel Santika.
- **Jumat 2 Juli** — Djawatan · Pantai Mustika · Green Island · Pulau Merah.
- **Sabtu 3 Juli** — Grand Watu Dodol · Pulau Menjangan · Pulau Tabuhan · TN Baluran; malam pindah ke Dialoog.
- **Minggu 4 Juli** — Kawah Ijen Bluefire (dini hari) → sunrise → drop off.
- Section **Hotel** (Santika, Dialoog) dan **Tempat Makan** rekomendasi.

## Cara pakai

Tidak perlu build atau dependency. Cukup buka filenya:

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Atau jalankan live server (auto-reload saat diedit):

```bash
npx serve .
```

### Simpan ke PDF

Buka `index.html` di browser → **tunggu semua foto termuat** → tekan **Ctrl+P** (Windows/Linux) atau **Cmd+P** (Mac) → pilih tujuan **Save as PDF**.

## Struktur file

```
banyuwangi-itinerary/
├── index.html     # seluruh halaman (HTML + CSS dalam satu file)
├── CLAUDE.md      # konteks untuk Claude Code (dibaca otomatis tiap sesi)
└── README.md      # file ini
```

## Teknis

- **Vanilla HTML + CSS murni, tanpa JavaScript** (disengaja — menghindari "script error" di sebagian viewer). Jangan tambahkan JS tanpa alasan.
- Font: **Sora** (heading) + **Inter** (body) via Google Fonts.
- Foto: Wikimedia Commons (`Special:FilePath`) — butuh koneksi internet saat dibuka.
- Tautan peta: Google Maps dengan `place_id` resmi.
- Sudah dioptimasi untuk cetak (`@media print`), responsif mobile, dan `prefers-reduced-motion`.

## Lanjut mengembangkan dengan Claude Code

Dari dalam folder ini:

```bash
claude
```

`CLAUDE.md` akan otomatis terbaca sebagai konteks, jadi tidak perlu menjelaskan ulang proyeknya. Contoh permintaan: "ganti foto Green Island dengan `assets/green-island.jpg`", "tambah hari ke-4", "buat versi latar terang untuk hemat tinta", atau "konversi ke Next.js 15 + Tailwind".

---

*Dibuat oleh Claude AI Travel Agent.*
