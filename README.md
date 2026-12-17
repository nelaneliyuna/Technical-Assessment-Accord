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

## High Level Design (Task no 1)
1. [High Level Design](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/1%20HLD.png)

## Screen Flow (Task no 2)
1. [Overview](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/2%20Screen%20Flow%20-%20Overview.png)
2. [Registrasi](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/2%20Screen%20Flow%20-%20Registrasi.png)
3. [Login dan Hasil Cek KTP](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/2%20Screen%20Flow%20-%20Login%20dan%20Hasil%20Cek%20KTP.png)
4. [Pengajuan Pinjaman](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/2%20Screen%20Flow%20-%20Pengajuan%20Pinjaman.png)
5. [Pembayaran Cicilan](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/2%20Screen%20Flow%20-%20Pembayaran%20Cicilan.png)

## ERD
1. [Conceptual](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/2%20ERD%20Conceptual.png)
2. [Logical](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/2%20ERD%20Logical.png)

## Endpoint (API List) (Task no 3)
1. [Endpoint List](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/3%20Daftar%20Endpoint.png)
2. [Error Code](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/3%20Daftar%20Endpoint%20-%20Error%20Code.png)
3. [Example of Request and Response](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/3%20Daftar%20Endpoint%20-%20Request%20%26%20Response.png)
4. [Flow POST /loans](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/3%20Flow%20POST%20%3Aloans.png)
5. [Sequence Diagram Registrasi](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/3%20Sequence%20Diagram%20-%20Registrasi.png)
6. [Sequence Diagram Login](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/3%20Sequence%20Diagram%20-%20Login.png)
7. [Sequence Diagram Pengajuan Pinjaman](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/3%20Sequence%20Diagram%20-%20Pengajuan%20Pinjaman.png)
8. [Sequence Diagram Pembayaran Cicilan](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/3%20Sequence%20Diagram%20-%20Pembayaran%20Cicilan.png)

## Screen Behavior (Task no 4)
1. [Registrasi dan Login](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/4%20Screen%20Behavior%20-%20Registrasi%20dan%20Login.png)
2. [Home sampai Pelunasan](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/4%20Screen%20Behavior%20-%20Home%20sampai%20Pelunasan.png)
3. [Kondisi Home](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/4%20Screen%20Behavior%20-%20Kondisi%20Home.png)
4. [Kondisi Lain](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/4%20Screen%20Behavior%20-%20Kondisi%20Lain.png)
5. [Perilaku Umum](https://github.com/nelaneliyuna/Technical-Assessment-Accord/blob/main/4%20Screen%20Behavior%20-%20Perilaku%20Umum.png)

## Kecocokan dengan User Story

| User story | Layar | API |
| --- | --- | --- |
| Registrasi dengan data diri, email, nomor telepon, foto, dan KTP | S3, S4, S5 | `/auth/register`, `/auth/verify-otp` |
| Login dengan password atau biometric | S2 | `/auth/login`, `/auth/biometric/login` |
| Melihat sisa hutang dan tagihan bulanan | S6, S10, S11 | `/dashboard`, `/loans/{id}/instalments` |
| Meminjam maksimal Rp12.000.000 dengan tenor maksimal 1 tahun | S7, S8 | `/loans/simulation`, `/loans` |
| Pengajuan diterima atau ditolak | S9 | `/loans/{id}` |
| Notifikasi email dan nomor telepon jika diterima | - | Dikirim oleh Modul Notifikasi |
| Tidak bisa meminjam jika masih diproses atau belum lunas | S6 | `/loans` membalas error 409 |