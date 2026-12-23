> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `FSD/20-model-data.md` (templat)

# FSD 20 — Model Data

Definisi kolom lengkap: [`inventori/10-model-stok-dapur.md`](../../../../inventori/10-model-stok-dapur.md). Dokumen ini hanya mengunci entitas dan aturannya agar tidak ada dua salinan skema.

## Entitas

| Entitas | Isi | Catatan |
|---|---|---|
| PantryItem | satu kartu per bahan per rumah tangga | nama unik untuk item aktif |
| StokBatch | jumlah, tanggal, lokasi, sumber | stok selalu berbentuk batch |
| MutasiStok | jenis `PAKAI`, `MASUK`, `KOREKSI`, `PINDAH`, `BUANG` | hanya bisa ditambah, disimpan 365 hari |

## Aturan data

1. Stok tampil adalah jumlah semua batch `AKTIF`.
2. Berat dan volume disimpan dengan 1 desimal; satuan hitung selalu bilangan bulat.
3. ID memakai ULID, waktu RFC3339 UTC, tanggal `YYYY-MM-DD`, uang integer rupiah.
4. Batas MVP: 400 bahan aktif dan 2.000 batch per rumah tangga.
5. Semua data disimpan di basis data `pedaree`; divisi lain tidak menulis ke sini.

## Catatan untuk dapur usaha

Pemilik data saat ini adalah `householdId`. Saat dapur resto dirancang, pemilik data perlu bisa berupa rumah tangga atau usaha. Ini catatan arah, bukan perubahan skema di v1.0.1.

## Batasan

Perubahan skema wajib lewat versi dokumen baru.
