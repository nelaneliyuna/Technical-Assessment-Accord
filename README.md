# Aplikasi Pinjaman Online - Test Application Design

Jawaban test assessment Solution Analyst: rancangan mobile apps pinjaman online untuk PT. XYZ.

Aplikasi ini punya satu alur utama: user registrasi, login, mengajukan pinjaman, menunggu keputusan, lalu membayar cicilan sampai lunas. Satu user hanya boleh punya satu pinjaman berjalan, maksimal Rp12.000.000 dengan tenor maksimal 12 bulan.

## Asumsi
- Nomor telepon diverifikasi dengan OTP, karena nomor ini dipakai untuk notifikasi.
- Foto selfie dan KTP dicek oleh vendor e-KYC. User baru bisa meminjam setelah lolos.
- Keputusan diterima atau ditolak dibuat otomatis berdasarkan credit scoring dari vendor.
- Pinjaman minimal Rp500.000, kelipatan Rp100.000, tenor 1 sampai 12 bulan.
- Bunga flat 2% per bulan hanya sebagai contoh. Nilainya disimpan sebagai konfigurasi dan harus mengikuti aturan OJK yang berlaku.
- Dana dicairkan ke rekening bank user, dan cicilan dibayar lewat virtual account (VA).
- Jika ditolak, hasilnya tampil di aplikasi dan user boleh mengajukan lagi.

Denda keterlambatan, lupa password, pelunasan dipercepat, dan back office belum masuk rancangan ini.
