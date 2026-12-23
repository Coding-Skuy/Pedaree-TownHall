> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `BRD/10-inventori.md`

# BRD 10 — Inventori dan Satuan

Dokumen ini hanya mengoreksi BR-103 dan BR-104. BR-101, BR-102, dan BR-105 dari v1.0.0 tetap berlaku.

## Kebutuhan Bisnis

- BR-103 (koreksi) 13 satuan baku adalah `gram`, `kg`, `ml`, `liter`, `sdm`, `sdt`, `pcs`, `siung`, `buah`, `ikat`, `batang`, `bonggol`, `lembar`. `kg` disimpan sebagai gram (x1000). `liter`, `sdm`, dan `sdt` disimpan sebagai ml (x1000, x15, x5). Satuan hitung pecahan ditolak. Jumlah di atas 50.000 gram atau ml per batch ditolak dan harus dipecah.
- BR-104 (koreksi) Bobot acuan mengikuti tabel §4 di [`inventori/20-satuan-hortikultura.md`](../../../../inventori/20-satuan-hortikultura.md), termasuk kemangi, daun bawang, sawi hijau, kol, kentang, dan jagung yang belum disebut di v1.0.0.

## Alasan koreksi

v1.0.0 menulis `g`, `ons`, `butir`, dan `pak`, serta tidak memuat `sdm`, `sdt`, dan `pcs`. KONTEKS §6 dan §8.5 menetapkan file inventori sebagai sumber sah.

## Batasan

Perubahan bobot acuan wajib diberitahukan ke Pawonee sebagai pemilik `:shared:pantry-resep`.
