# Generator Menu Cravy

Ubah nama dan harga menu Cravy sekali, lalu unduh lima layout sebagai PDF siap cetak atau PNG untuk layar.

Layout: Cravy x Not So Fast - BTP, Cravy x Not So Fast - Vertical, Cravy - Vertical, Cravy - Perintis, dan Cravy - Perintis Drink.

## Cara pakai

Halaman ini perlu dibuka lewat hosting web. Untuk mencobanya di komputer, jalankan `python3 -m http.server` di folder ini, lalu buka `http://localhost:8000`.

Perubahan hanya tersimpan di browser yang dipakai. Untuk berpindah perangkat, pakai **Simpan data** dan **Buka data** di bagian Lainnya. Perlu internet untuk mengunduh PDF.

## Isi

- `index.html`: halaman, tampilan, dan logika generator.
- `menu.json`: nama, harga, dan posisi menu. Data awal memuat harga per 31 Desember 2026.
- `glyphs.json`: bentuk huruf.
- `pics.json`: foto produk.
- `bg*.webp`: latar pratinjau dan PNG.
- `template*.pdf`: template cetak tiap layout.
