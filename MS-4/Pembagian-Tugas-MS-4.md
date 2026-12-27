# Pembagian Tugas MS-4 — High-Fidelity Prototype

Pembagian ini mengikuti deliverables MS-4: rangkuman tools dan topik desain, material desain, laporan high-fidelity per individu (konsep interaksi dan perbandingan low-/high-fidelity per layar), serta slide penggunaan AI.

## 1. Rangkuman tools dan pendekatan desain

| Bagian | Penanggung jawab | Tugas |
|---|---|---|
| Project Overview | Selesai | Sudah tersedia; tidak perlu dikerjakan ulang. |
| Tools & Design Approach | Kevin | Buat ringkasan singkat tentang tool yang benar-benar dipakai untuk merancang dan membuat prototipe (nama, fungsi dalam pekerjaan, serta alasan pemilihannya). Jelaskan pendekatan kerja/desain yang digunakan dan bagaimana pendekatan itu mendukung prototipe. Batasi pada tool dan pendekatan yang digunakan tim; tidak perlu tutorial tool, perbandingan semua alternatif, atau klaim fitur yang tidak dipakai. |

## 2. Material desain

| Bagian | Penanggung jawab | Tugas |
|---|---|---|
| Visual Identity | Emil | Dokumentasikan arah identitas visual yang tampak pada produk: karakter/mood yang ingin dibangun, elemen identitas yang dipakai (misalnya logo atau perlakuan ikon/ilustrasi/foto bila ada), dan contoh penerapannya pada antarmuka. Jelaskan aturan konsistensi yang diperlukan. Jangan mengulang rincian kode warna (bagian Color Palette) atau membuat aset baru yang tidak digunakan prototipe. |
| Color Palette & Semantic Colors | Emil | Tampilkan warna utama dan pendukung yang benar-benar digunakan beserta nilai warnanya, peran tiap warna (latar, teks, aksen, dan sebagainya), serta pemetaan warna semantik untuk status seperti berhasil, peringatan, dan kesalahan jika status itu ada. Sertakan contoh penerapan dan pastikan teks/komponen penting tetap terbaca di atas warna latarnya. Hindari menambah warna tanpa fungsi atau mengulang pembahasan identitas visual. |
| Components & Variants | Vincent | Buat inventaris komponen yang dipakai pada prototipe, terutama komponen berulang lintas layar (misalnya tombol, field/form, navigasi, kartu/baris daftar, chip/badge, dialog/bottom sheet, notifikasi, dan indikator progres). Untuk setiap komponen, tampilkan nama, fungsi, anatomi/elemen penyusun, varian yang memang digunakan (misalnya tipe, ukuran, hierarki, atau ikon), serta aturan penggunaan dan contoh layar tempat komponen muncul. Gunakan satu spesifikasi bersama untuk komponen yang sama; jangan mendokumentasikan ulang setiap instance atau memasukkan komponen yang tidak muncul. State dan respons interaksi dijelaskan pada bagian Component States & Feedback. |
| Component States & Feedback | Vincent | Untuk komponen interaktif yang digunakan, dokumentasikan state yang relevan—misalnya default, fokus, ditekan, terpilih, nonaktif, memuat, dan validasi berhasil/gagal. Tunjukkan perubahan tampilan, kondisi/pemicu perpindahan state, serta umpan balik yang dilihat atau didengar pengguna (misalnya pesan validasi, indikator progres, atau konfirmasi) pada konteks layar terkait. Pilih state sesuai fungsi komponen; jangan mewajibkan semua state untuk setiap komponen, dan jangan membuat state/alur yang tidak didukung rancangan. |
| Typography | Selesai | Tidak dibagikan ulang. |
| Layout & Spacing | Selesai | Tidak dibagikan ulang. |

## 3. Laporan high-fidelity per layar

Untuk **setiap layar** yang menjadi tanggung jawabnya, pemilik menyusun dua bagian sesuai template:

- **Konsep Desain:** Cantumkan kode dan nama layar, informasi penting yang perlu dipahami pengguna, serta interaksi yang dapat dilakukan. Jelaskan heuristik usability dan UI/Mobile Guidelines/Material Design yang relevan dengan keputusan pada layar tersebut; hubungkan prinsip dengan keputusan desain, bukan hanya menyebut nama prinsip. Uraikan kontrol, respons sistem, serta task dan perpindahan ke/dari layar lain sejauh relevan. Untuk layar L3.x, jelaskan konteks dokter dan sesi praktik secara spesifik.
- **Pemetaan Desain:** Tampilkan layar low-fidelity dan high-fidelity yang bersesuaian secara berdampingan. Beri penanda atau uraian singkat pada perubahan utama, alasan perubahan, dan prinsip/kebutuhan pengguna yang mendasarinya. Pastikan perbandingan tetap dapat dibaca dan kode layar cocok pada kedua versi.

Cantumkan NIM dan nama pemilik pada setiap layar. Cakupan ini adalah konsep dan pemetaan layar yang ditugaskan kepada tiap anggota; komponen bersama dan material desain didokumentasikan pada bagian Material Desain agar tidak perlu dijelaskan ulang panjang pada setiap layar. Topik heuristik, guideline, task, dan flow/navigasi dimasukkan ke halaman Konsep Desain yang relevan, bukan menjadi slide lintas layar tersendiri.

| Kelompok layar | Penanggung jawab | Layar |
|---|---|---|
| P1 — User Goal 1 | Arin (13524039) | **L1.1** Info Lokasi Fasilitas Kesehatan; **L1.2** Detail Fasilitas; **L1.3** Detail Dokter; **L1.4** Pemesanan Jadwal Konsultasi; **L1.5** Konfirmasi Pemesanan Jadwal Konsultasi; **L1.6** Jadwal Konsultasi Pengguna. |
| P2 — User Goal 2 | Vincent (13524031) | **L2.1** Dashboard Jaminan Kesehatan; **L2.2** Rincian Cakupan Proteksi; **L2.3** Pemindaian Kartu (OCR); **L2.4** Verifikasi dan Validasi Jaminan Kesehatan; **L2.5** Diagram Alur dan Panduan Kesehatan. |
| P3 — User Goal 3 | Aufar (13524061) | **L3.1** Pilih Dokter dan Kondisi Antrean; **L3.2** Pantau Antrean Dokter Live; **L3.3** Waktu Berangkat dan Pengingat; **L3.4** Notifikasi Pengingat Giliran; **L3.5** Konfirmasi Kedatangan dengan QR. |
| P4 — User Goal 4 | Emil (13524043) | **L4.1** Pilihan Dokter Online; **L4.2** Profil Dokter Online; **L4.3** Konsultasi Online; **L4.4** Resep Digital; **L4.5** Pemesanan Obat; **L4.6** Pelacakan Kurir. |
| P5 — User Goal 5 | Kevin (13524019) | **L5.1** Pendaftaran dan Kebijakan Privasi; **L5.2** Manajemen Hak Akses; **L5.3** Riwayat Log Akses. |

## 4. Penggunaan AI

| Bagian | Penanggung jawab | Tugas |
|---|---|---|
| AI Usage Disclosure dan Lampiran Penggunaan AI | Emil | Susun slide penggunaan AI sesuai ketentuan MS-4 dan lampiran yang menjelaskan secara faktual: alat AI yang digunakan (atau tidak digunakan), oleh siapa, untuk bagian/tahap apa, kontribusi AI, serta batasan dan bagian yang tetap ditinjau/dikerjakan anggota. Kumpulkan keterangan langsung dari setiap anggota agar cakupan penggunaan tiap orang akurat. Jangan mengatribusikan penggunaan AI kepada anggota tanpa konfirmasi, mengklaim AI membuat hasil yang tidak dibuatnya, atau memasukkan informasi pribadi yang tidak diperlukan. |

## Catatan acuan layar

- Kode dan nama layar di atas mengikuti tabel pemetaan layar MS-2.
- Cakupan antrean L3.x adalah per dokter dan sesi praktik; fasilitas menjadi lokasi praktik. Jumlah antrean, posisi, dan estimasi tidak digabungkan antardokter atau antarsesi.
- Arah pemindaian QR pada L3.5 belum diputuskan dalam acuan; jangan mengubahnya berdasarkan asumsi.
- Redaksi task UT3.1–UT3.6 masih bersumber dari MS-1, sedangkan pemetaan layar dan cakupan terbaru mengikuti `MS-2/design-reference/Pemetaan-Layar.md`.
