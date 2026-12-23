> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `FSD/30-kontrak.md` (templat)

# FSD 30 — Kontrak API dan Event

Isi request dan response lengkap: [`produk/20-kontrak-api-KMP-mobile.md`](../../../../produk/20-kontrak-api-KMP-mobile.md) dan [`produk/21-kontrak-api-web-bun.md`](../../../../produk/21-kontrak-api-web-bun.md).

## Keputusan yang mengalahkan dokumen `produk/`

| Hal | Tertulis di `produk/20` dan `21` | Yang berlaku |
|---|---|---|
| Server | Bun + Elysia | Rust + Axum 0.8 |
| Basis URL | `https://api.pedaree.id/v1` | `https://api.pedaree.chefgenie.id/v1` |
| Token | 30 hari | akses 15 menit, refresh 7 hari |
| Jenis sinyal | `MENIPIS`, `HABIS` | ditambah `kedaluwarsa.dekat` |
| Pemilik `:shared:pantry-resep` (`produk/30`) | Pedaree | Pawonee |

Keputusan ini sudah tercatat di `AGENTS.md` repo kode Pedaree, pedoman organisasi, dan KONTEKS §1 serta §3.1.

## Endpoint

| Kelompok | Endpoint |
|---|---|
| Stok | `GET /pantry/items`, `GET /pantry/items/{id}`, `POST /pantry/items` |
| Mutasi | `POST /pantry/batches`, `POST /pantry/consume`, `POST /pantry/opname`, `POST /pantry/batches/{id}/pindah`, `POST /pantry/batches/{id}/buang` |
| Kedaluwarsa dan sinyal | `GET /pantry/expiring`, `GET /demand/signals`, `POST /demand/titipo` |
| Web | `GET /web/dashboard`, `POST /web/import/csv`, `GET /web/export/csv`, `GET /web/export/mutasi`, `GET /web/titipo/parcels`, `POST /web/titipo/parcels/{id}/draft-masuk` |

## Event

`pedaree.stok.v1` adalah kontrak bilateral Pedaree ke TitipO dengan jenis `stok.menipis`, `stok.habis`, dan `kedaluwarsa.dekat`. Payload dan aturan duplikat ada di KONTEKS §3.1.

## Batasan

Perubahan kontrak wajib lewat bump versi dan ADR di repo backend.
