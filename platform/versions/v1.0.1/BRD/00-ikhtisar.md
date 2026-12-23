> Versi: v1.0.1 | Status: draft | Menggantikan: bagian yang disebut di bawah dari v1.0.0 `BRD/00-ikhtisar.md`

# BRD 00 — Ikhtisar Pedaree

Kategori: **Smart Pantry**

## Core bisnis

Pedaree mengelola stok dapur, baik dapur rumah tangga maupun dapur resto dan usaha makanan.

## Masalah yang diselesaikan

Pemilik dapur tidak tahu pasti apa yang tersisa dan kapan kedaluwarsa, sehingga bahan habis mendadak atau terbuang.

## Pengguna

| Pengguna | Manfaat |
|---|---|
| Rumah tangga | tahu isi dapur, apa yang harus dipakai dulu, dan kapan belanja |
| Resto dan usaha makanan | mengendalikan stok bahan dan biaya bahan terbuang |

## Kebutuhan bisnis inti

- CB-001 Pedaree wajib menjadi sumber kebenaran stok dapur: apa yang ada, berapa, di mana, dan kapan kedaluwarsa.
- CB-002 Pedaree wajib melayani dua kelompok pengguna: rumah tangga dan dapur usaha.
- CB-003 Bahan yang paling cepat kedaluwarsa wajib dipakai lebih dulu (FEFO).
- CB-004 Pedaree wajib memberi tahu sebelum bahan habis atau kedaluwarsa. Sinyal belanja bersifat anjuran dan tidak pernah membuat pesanan otomatis.

Kode `CB` (core bisnis) dipakai agar tidak bentrok dengan nomor `BR` di v1.0.0.

## Batas fase MVP

- Satu dapur rumah tangga per akun data (`householdId`), maksimal 400 bahan aktif dan 2.000 batch.
- 8 kategori, 5 lokasi simpan, 13 satuan baku.
- Target waste dan stockout dihitung per rumah tangga.

Stok dapur resto termasuk core bisnis, tetapi belum masuk MVP dan belum dijadwalkan. Kebutuhan seperti beberapa staf per dapur, beberapa cabang, dan batas jumlah lebih besar belum dirancang.

## Sumber pendapatan

Belum ditetapkan di dokumen mana pun.

## Hubungan dengan divisi lain

- TitipO menerima anjuran belanja `pedaree.stok.v1`.
- Pawonee membaca stok untuk memberi resep; Pedaree memakai modul `:shared:pantry-resep` milik Pawonee.
- Titeny belum menerima data Pedaree secara langsung.

Pedaree tetap punya core bisnis sendiri. Hubungan antar-divisi memperkuat layanannya, bukan menggantikannya.

## Belum diputuskan

- Model pendapatan Pedaree belum ada.
- Data stok belum masuk ke 11 event Titeny, sehingga Titeny belum bisa memberi insight untuk Pedaree.

## Yang tetap berlaku dari v1.0.0

BRD ikhtisar v1.0.0 hanya templat, jadi seluruh isinya digantikan dokumen ini. BRD lain mengikuti daftar di [README v1.0.1](../README.md).
