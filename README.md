# Aplikasi Pinjaman Online - Test Application Design

Jawaban test assessment Solution Analyst: rancangan mobile apps pinjaman online untuk PT. XYZ.

Aplikasi ini punya satu alur utama: user registrasi, login, mengajukan pinjaman, menunggu keputusan, lalu membayar cicilan sampai lunas. Satu user hanya boleh punya satu pinjaman berjalan, maksimal Rp12.000.000 dengan tenor maksimal 12 bulan.

## Daftar Isi
- [Asumsi](#asumsi)
- [In Scope](#in-scope)
- [Out of Scope](#out-of-scope)
- [Task 1: High Level Design](#task-1-high-level-design)
- [Task 2: Screen Flow dan ERD](#task-2-screen-flow-dan-erd)
- [Task 3: Detail Design API](#task-3-detail-design-api)
- [Task 4: Screen Behavior](#task-4-screen-behavior)
- [Kecocokan dengan User Story](#kecocokan-dengan-user-story)

## Asumsi
- Nomor telepon diverifikasi dengan OTP, karena nomor ini dipakai untuk notifikasi.
- Foto selfie dan KTP dicek oleh vendor e-KYC. User baru bisa meminjam setelah lolos.
- Keputusan diterima atau ditolak dibuat otomatis berdasarkan credit scoring dari vendor.
- Pinjaman minimal Rp500.000, kelipatan Rp100.000, tenor 1 sampai 12 bulan.
- Bunga flat 2% per bulan hanya sebagai contoh. Nilainya disimpan sebagai konfigurasi dan harus mengikuti aturan OJK yang berlaku.
- Dana dicairkan ke rekening bank user, dan cicilan dibayar lewat virtual account (VA).
- Jika ditolak, hasilnya tampil di aplikasi dan user boleh mengajukan lagi.

## In Scope
- Registrasi dengan data diri, email, nomor telepon, foto, dan KTP, termasuk verifikasi OTP dan e-KYC.
- Login dengan password atau biometric.
- Melihat sisa hutang dan tagihan bulanan.
- Simulasi dan pengajuan pinjaman, maksimal Rp12.000.000 dengan tenor maksimal 12 bulan.
- Keputusan pinjaman diterima atau ditolak.
- Notifikasi email dan SMS jika pinjaman diterima.
- Pencairan dana dan pembayaran cicilan sampai lunas.
- Pembatasan satu pinjaman berjalan per user.

## Out of Scope
- Denda keterlambatan dan penagihan.
- Lupa password.
- Pelunasan dipercepat.
- Back office, termasuk persetujuan pinjaman secara manual.

## High Level Design (Task no 1)

## Screen Flow (Task no 2)

## ERD
1. Conceptual
2. Logical

## Endpoint (API List) (Task no 3)
1. Endpoint List
2. Error Code
3. Example of Request and Response
4. Flow /POST Loans
5. Sequence Diagrams Registrasi
6. Sequence Diagrams Login
7. Sequence Diagram Pengajuan Pinjaman
8. Sequence Diagram Pembayaran Cicilan

##
