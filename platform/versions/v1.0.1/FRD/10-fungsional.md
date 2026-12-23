> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `FRD/10-fungsional.md` (templat)

# FRD 10 — Kebutuhan Fungsional

## Inventori

- FR-101 Sistem mencatat bahan, batch, dan lokasi simpan per rumah tangga. (BR-101, BR-102)
- FR-102 Sistem mengonversi 13 satuan baku dan menolak satuan yang tidak berlaku untuk suatu komoditas. (BR-103, BR-104)
- FR-103 Sistem memotong stok dengan urutan FEFO; bahan tanpa tanggal kedaluwarsa memakai batch tertua. (US-002)
- FR-104 Sistem menulis satu mutasi untuk setiap perubahan stok. (US-004)
- FR-105 Sistem menerima opname, pindah lokasi, dan buang dengan alasan yang wajib diisi.

## Kedaluwarsa

- FR-201 Sistem menghitung status kedaluwarsa setiap hari pukul 06.00 WIB. (BR-202)
- FR-202 Sistem mengirim push hanya saat status naik tingkat. (BR-202, US-003)
- FR-203 Sistem mengunci batch kedaluwarsa dari pemakaian. (BR-205)

## Permintaan dan metrik

- FR-301 Sistem menerbitkan `stok.menipis`, `stok.habis`, dan `kedaluwarsa.dekat` lewat kontrak `pedaree.stok.v1`. (BR-305, US-005)
- FR-302 Sistem menghitung stockout harian dan bahan terbuang bulanan. (BR-301, BR-302, US-006)
- FR-303 Sistem mengubah kiriman TitipO yang diterima menjadi draf catat masuk.
- FR-304 Sistem menyediakan impor dan ekspor CSV di web.

## Batasan

FRD tidak menentukan cara implementasi. Kebutuhan dapur usaha belum dimasukkan.
