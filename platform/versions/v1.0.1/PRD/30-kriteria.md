> Versi: v1.0.1 | Status: draft | Menggantikan: v1.0.0 `PRD/30-kriteria.md` (templat)

# PRD 30 — Kriteria Keberhasilan

## Cerita Pengguna dan Acceptance

- US-001 Sebagai pengelola dapur saya mencatat belanja dengan cepat. Acceptance: selesai maksimal 3 layar; tanggal kedaluwarsa terisi otomatis dari umur simpan dan bisa diubah; konversi tampil sebelum disimpan.
- US-002 Sebagai pengelola dapur saya memakai bahan yang paling cepat kedaluwarsa lebih dulu. Acceptance: pratinjau menampilkan batch yang akan terpotong; batch kedaluwarsa tidak bisa dipakai.
- US-003 Sebagai pengelola dapur saya diingatkan sebelum bahan rusak. Acceptance: status mengikuti ambang BR-201; maksimal 1 push per bahan per hari pada pukul 06.30 sampai 20.00 WIB.
- US-004 Sebagai pengelola dapur saya mencocokkan stok dengan kondisi fisik. Acceptance: setiap selisih membuat mutasi koreksi beralasan.
- US-005 Sebagai pengelola dapur saya mendapat anjuran belanja saat stok menipis. Acceptance: maksimal 1 sinyal per jenis per bahan per 24 jam; tidak ada pesanan otomatis.
- US-006 Sebagai pengelola dapur saya melihat jumlah bahan terbuang. Acceptance: dasbor menampilkan gram dan rupiah untuk bulan berjalan dan 2 bulan sebelumnya.

## Target bulan ke-3 (dari BR-303)

Stockout di bawah 8%, bahan terbuang di bawah 1.500 gram dan Rp50.000 per rumah tangga per bulan, minimal 60% sinyal menipis menjadi pesanan TitipO dalam 48 jam, dan minimal 50% batch SEGERA dipakai.

## Non-Goals

- Tanpa fitur dapur resto pada MVP: multi-staf, multi-cabang, dan batas jumlah lebih besar.
- Tanpa SMS, email, dan WhatsApp.

## Batasan

Target di atas berlaku untuk rumah tangga dan tidak boleh dipakai untuk menilai dapur usaha.
