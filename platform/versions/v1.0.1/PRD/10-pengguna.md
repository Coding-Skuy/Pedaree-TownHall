> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `PRD/10-pengguna.md` (templat)

# PRD 10 — Pengguna Pedaree

## Daftar Peran

| Peran | Kebutuhan utama | Fase |
|---|---|---|
| Pengelola dapur rumah | mencatat belanja dan pemakaian dengan cepat, tahu apa yang harus dipakai dulu | MVP |
| Pengguna web pendamping | melihat dasbor, mengimpor dan mengekspor stok | MVP |
| Pengelola dapur resto atau usaha makanan | mengendalikan stok bahan dan biaya bahan terbuang | setelah MVP, belum dijadwalkan |

## Hak Akses

- Pengguna hanya melihat dapur rumah tangganya sendiri.
- Autentikasi memakai JWT audiens `pedaree`: akses 15 menit dan refresh 7 hari.
- Peran staf untuk dapur usaha belum dirancang.

## Batasan

Dokumen ini hanya memuat peran dan hak akses. Rumus stok ada di FSD.
