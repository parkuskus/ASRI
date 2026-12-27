# Pemetaan Layar

Daftar layar dipetakan ke *essential use case* dan *user goal* dari Milestone 1. Untuk User Goal 3, pemetaan juga mencantumkan *user task* agar cakupan layar dapat ditelusuri.

## User Goal 1 — Find and Select Primary Healthcare Facility

**PIC:** 13524039  
**User goal:** Sebagai pekerja, saya ingin mencari dan memfilter fasilitas kesehatan berdasarkan lokasi serta jam operasional (sore, malam, atau akhir pekan), agar saya bisa berobat dengan jadwal yang tertata tanpa harus mengambil cuti kerja.

| ID layar | Nama layar |
|---|---|
| L1.1 | Info Lokasi Fasilitas Kesehatan |
| L1.2 | Detail Fasilitas |
| L1.3 | Detail Dokter |
| L1.4 | Pemesanan Jadwal Konsultasi |
| L1.5 | Konfirmasi Pemesanan Jadwal Konsultasi |
| L1.6 | Jadwal Konsultasi Pengguna |

## User Goal 2 — Manage Health Coverage and Workflow

**PIC:** 13524031  
**User goal:** Sebagai mahasiswa sibuk, saya ingin alur pendaftaran dan informasi hak jaminan kesehatan (BPJS atau asuransi) disajikan secara visual yang ringkas dan intuitif, agar saya tidak merasa bingung atau enggan mengurus administrasi sebelum berobat.

| ID layar | Nama layar |
|---|---|
| L2.1 | Dashboard Jaminan Kesehatan |
| L2.2 | Rincian Cakupan Proteksi |
| L2.3 | Pemindaian Kartu (OCR) |
| L2.4 | Verifikasi dan Validasi Jaminan Kesehatan |
| L2.5 | Diagram Alur dan Panduan Kesehatan |

## User Goal 3 — Track Clinic Queue Status

**PIC:** 13524061  
**User goal:** Sebagai mahasiswa sibuk, saya ingin mendapatkan estimasi waktu panggil antrean yang akurat serta pemantauan posisi antrean secara live, agar saya tidak perlu membuang waktu menunggu berjam-jam di lokasi fasilitas kesehatan.

| User task (MS-1) | ID layar | Nama layar | Cakupan utama |
|---|---|---|---|
| UT3.1 — Mengambil nomor antrean pemeriksaan dari lokasi mana pun | L3.1 | Pilih Dokter dan Kondisi Antrean | Memilih dokter dan sesi praktik, melihat kondisi antrean dokter, lalu mengambil nomor digital untuk dokter/sesi tersebut. Faskes merupakan lokasi praktik. |
| UT3.2 — Melihat kondisi antrean saat ini sebelum memutuskan mengambil nomor | L3.1 | Pilih Dokter dan Kondisi Antrean | Melihat jumlah pasien menunggu, nomor yang sedang dilayani, dan sisa kuota **dokter/sesi yang dipilih**. |
| UT3.3 — Memantau posisi nomor antrean secara live | L3.2 | Pantau Antrean Dokter Live | Melihat nomor yang dipanggil oleh dokter tersebut, posisi pengguna, dan nomor aktif pada sesi yang sama. |
| UT3.4 — Melihat estimasi waktu panggil untuk menentukan waktu berangkat | L3.3 | Waktu Berangkat dan Pengingat | Membandingkan estimasi panggilan dokter dengan waktu tempuh ke tempat praktiknya. |
| UT3.5 — Menerima dan menanggapi notifikasi pengingat giliran | L3.4 | Notifikasi Pengingat Giliran | Menerima pengingat dengan konteks dokter/tiket, membuka detail, atau menundanya. |
| UT3.6 — Memindai kode QR untuk konfirmasi kedatangan | L3.5 | Konfirmasi Kedatangan dengan QR | Memindai QR di faskes dan memastikan kedatangan tercatat pada dokter, sesi, dan tiket yang benar. Arah QR pada gambar contoh berbeda; perlu keputusan tim. |

> **Perubahan MS-2:** pemilihan dan antrean kini berpusat pada dokter per sesi praktik sesuai arahan terbaru. Redaksi task UT3.1–UT3.6 di kolom kiri tetap berasal dari MS-1; jangan menganggap dokumen sumber MS-1 sudah direvisi.

## User Goal 4 — Online Medical Consultation & Medicine Delivery

**PIC:** 13524043  
**User goal:** Sebagai mahasiswa sibuk, saya ingin memiliki opsi konsultasi awal secara online yang terhubung langsung dengan layanan pengantaran obat resep agar saya tetap bisa berobat tanpa perlu memaksakan diri keluar dari kamar atau kos saat sakit.

| ID layar | Nama layar |
|---|---|
| L4.1 | Pilihan Dokter Online |
| L4.2 | Profil Dokter Online |
| L4.3 | Konsultasi Online |
| L4.4 | Resep Digital |
| L4.5 | Pemesanan Obat |
| L4.6 | Pelacakan Kurir |

## User Goal 5 — Manage Family Medical Data Privacy

**PIC:** 13524019  
**User goal:** Sebagai pengurus keluarga, saya ingin mendapatkan kejelasan mengenai jaminan perlindungan dan enkripsi rekam medis digital, agar saya merasa tenang bahwa kerahasiaan data seluruh anggota keluarga terjaga dengan aman.

| ID layar | Nama layar |
|---|---|
| L5.1 | Pendaftaran dan Kebijakan Privasi |
| L5.2 | Manajemen Hak Akses |
| L5.3 | Riwayat Log Akses |
