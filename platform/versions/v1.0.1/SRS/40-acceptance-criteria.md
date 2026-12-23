> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `SRS/40-acceptance-criteria.md` (templat)

# SRS 40 — Acceptance Criteria (QA Gate)

QA-001 sampai QA-003 dari v1.0.0 tetap berlaku. Skenario berikut menambah isi domainnya.

| Kode | Skenario | Hasil yang wajib |
|---|---|---|
| QA-101 | Catat masuk 2 ikat bayam | tersimpan 400 gram |
| QA-102 | Catat 3 sdm minyak | tersimpan 45 ml |
| QA-103 | Catat 1,5 ikat kangkung | ditolak |
| QA-104 | Catat 2 siung wortel | ditolak: satuan tidak berlaku untuk komoditas ini |
| QA-105 | Pakai 300 g; batch A 200 g kedaluwarsa besok, batch B 500 g minggu depan | A habis, B tersisa 400 g, ada 2 mutasi |
| QA-106 | Pakai dari batch kedaluwarsa | ditolak |
| QA-107 | Stok bahan yang sama menipis dua kali dalam 24 jam | hanya 1 sinyal `stok.menipis` |
| QA-108 | Kirim ulang dengan `X-Request-Id` sama | hasil sama, tidak ada mutasi kedua |
| QA-109 | Sinyal terkirim ke TitipO | tidak ada pesanan yang dibuat otomatis |
| QA-110 | JWT dengan audiens selain `pedaree` | ditolak 401 |

## Batasan

Rilis diblokir bila satu skenario gagal.
