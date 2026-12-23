> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `PRD/20-alur.md` (templat)

# PRD 20 — Alur Produk

Sumber isi: [`produk/10-alur-catat-stok.md`](../../../../produk/10-alur-catat-stok.md).

| Alur | Yang dilakukan pengguna | Hasil |
|---|---|---|
| Catat masuk | memilih bahan, jumlah, tanggal, dan lokasi; kiriman TitipO bisa menjadi draf otomatis | batch baru |
| Catat pakai | memilih bahan dan jumlah, atau menekan "Masak ini" dari Pawonee | batch paling dekat kedaluwarsa terpotong dulu |
| Opname | memasukkan stok hasil hitung fisik dan alasan selisih | stok catat sama dengan stok fisik |
| Pindah | memilih lokasi tujuan | lokasi berubah dan tercatat |
| Buang | memilih jumlah dan alasan | tercatat sebagai bahan terbuang |

## Aturan pengalaman pengguna

- Setiap alur selesai maksimal 3 layar di mobile dan 2 langkah di web.
- Ringkasan konversi, misalnya `2 ikat = 400 g`, tampil sebelum disimpan.
- Semua alur bisa dipakai tanpa internet.
- Bila stok kurang, aplikasi menampilkan kekurangannya dan tombol "Tambah ke TitipO".

## Batasan

Aplikasi tidak pernah membuat pesanan TitipO tanpa tindakan pengguna.
