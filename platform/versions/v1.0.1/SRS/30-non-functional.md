> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `SRS/30-non-functional.md` (templat)

# SRS 30 — Kebutuhan Non-Fungsional

- NFR-001 Keamanan: JWT audiens `pedaree`; token dengan audiens lain ditolak.
- NFR-002 Isolasi: hanya basis data `pedaree` yang ditulis. Data satu rumah tangga tidak terlihat rumah tangga lain.
- NFR-003 Luring: lima alur catat stok berjalan tanpa internet.
- NFR-004 Idempotensi: kirim ulang dengan `X-Request-Id` sama dalam 24 jam tidak membuat mutasi ganda.
- NFR-005 Audit: tidak ada perubahan stok tanpa mutasi.
- NFR-006 Batas laju: mobile 60 permintaan per menit per token, web 120 permintaan per menit per sesi.

## Batasan

Target waktu respons API belum ditetapkan di dokumen sumber dan harus diputuskan sebelum coding.
