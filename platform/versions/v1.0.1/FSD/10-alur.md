> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `FSD/10-alur.md` (templat)

# FSD 10 — Alur Sistem

## Status batch

| Status | Syarat |
|---|---|
| `AKTIF` | jumlah lebih dari 0 dan belum lewat tanggal |
| `HABIS` | jumlah 0 dan belum lewat tanggal |
| `KEDALUWARSA` | lewat tanggal dan jumlah lebih dari 0 |
| `DIBUANG` | hanya lewat aksi buang |

## Ambang kedaluwarsa

`AMAN` lebih dari 7 hari, `WASPADA` 4 sampai 7 hari, `SEGERA` 1 sampai 3 hari, `HARI_INI` 0 hari, `KEDALUWARSA` lewat tanggal.

## Catat pakai

1. Ubah jumlah ke satuan simpan.
2. Ambil batch `AKTIF`, urutkan dari tanggal kedaluwarsa terdekat; batch tanpa tanggal memakai urutan masuk.
3. Potong satu per satu sampai kebutuhan terpenuhi dan tulis satu mutasi per batch.
4. Bila kurang, kembalikan daftar kekurangan.
5. Bila stok menjadi menipis atau habis, terbitkan sinyal dengan batas 1 per jenis per bahan per 24 jam.

## Luring

Aplikasi menyimpan perubahan ke antrean lokal dan mengirimnya dengan `X-Request-Id`. Server menyimpan hasil 24 jam sehingga kirim ulang tidak membuat mutasi ganda.

## Batasan

Rumus konversi dan FEFO berada di modul `:shared:pantry-resep` milik Pawonee dan tidak disalin.
