# Konsep Desain - M. Aufar Rizqi K. (13524061)

Draft isi slide **Konsep Desain** untuk layar L3.1–L3.5. Isi mengikuti tampilan Hi-Fi pada folder ini dan struktur contoh MS-4. Setiap prinsip dijelaskan melalui penerapannya pada layar, bukan hanya disebutkan.

## L3.1 - Pilih Dokter dan Kondisi Antrean

### Informasi Penting
Layar menampilkan **identitas dokter**, spesialisasi, faskes, serta **hari dan jam sesi praktik** yang dipilih. Pengguna dapat melihat kondisi antrean dokter pada sesi tersebut, yaitu **jumlah pasien menunggu**, **sisa kuota**, dan **waktu pembaruan**, serta **nama pasien** yang akan mengambil antrean. Tindakan utama adalah mengambil **nomor antrean digital**. Jumlah pasien dan kuota yang ditampilkan hanya berlaku untuk dokter dan sesi tersebut.

### Usability Heuristics
- **Visibility of system status** - jumlah pasien, kuota, dan waktu pembaruan ditampilkan sebelum pengguna mengambil nomor sehingga kondisi antrean dapat dinilai.
- **Match between system and the real world** - identitas dokter, poli, faskes, dan jadwal praktik disajikan dengan istilah yang akrab bagi pasien.
- **Error prevention** - ringkasan dokter/sesi dan pasien ditampilkan kembali sebelum tombol “Ambil Nomor Antrean” untuk mengurangi risiko mengambil antrean yang keliru.

### UI/Mobile Guidelines
Urutkan informasi dari dokter dan sesi, kondisi antrean, ringkasan, lalu tindakan utama. Bedakan jumlah pasien dan sisa kuota dengan label teks, serta tampilkan waktu pembaruan.

### Tombol Navigasi
Panah kembali meninggalkan layar tanpa mengambil nomor. **Ambil Nomor Antrean** mengambil nomor untuk dokter dan sesi terpilih, lalu membuka pemantauan antrean. Navigasi bawah tetap tersedia dengan Riwayat aktif.

### Metafora
Layar memadukan **papan informasi antrean klinik** dengan **tiket digital**. Kartu menunjukkan kondisi antrean, sementara nomor yang diambil berlaku untuk satu dokter dan sesi praktik.

## L3.2 - Pantau Antrean Live

### Informasi Penting
Layar menampilkan **identitas dokter**, faskes, hari, dan sesi praktik yang terkait dengan tiket. **Nomor antrean pengguna A-031** berstatus **Menunggu**. Nomor yang sedang dipanggil adalah **A-024**, dengan **6 nomor di depan pengguna**. **Waktu pembaruan terakhir** membantu pengguna menilai kebaruan informasi. Dari layar ini, pengguna dapat mengatur pengingat waktu berangkat atau melanjutkan ke konfirmasi kedatangan.

### Usability Heuristics
- **Visibility of system status** - nomor aktif, posisi pengguna, status tiket, dan waktu pembaruan memperlihatkan progres antrean.
- **Match between system and the real world** - urutan nomor antrean dan status “Menunggu” mencerminkan cara antrean klinik dipahami pasien.
- **Recognition rather than recall** - konteks dokter dan sesi tetap terlihat sehingga pengguna tidak perlu mengingat tiket atau jadwal dari layar sebelumnya.

### UI/Mobile Guidelines
Tonjolkan nomor antrean pengguna, lalu tampilkan nomor yang dipanggil, jumlah nomor di depan, dan waktu pembaruan. Sertai warna status dengan label teks dan bedakan tombol utama **Ingatkan Waktu Berangkat** dari **Konfirmasi Kedatangan**.

### Tombol Navigasi
Panah kembali menuju layar sebelumnya. **Ingatkan Waktu Berangkat** membuka L3.3, sedangkan **Konfirmasi Kedatangan** membuka pemindaian QR di L3.5. Navigasi bawah tetap tersedia dengan Riwayat aktif.

### Metafora
Nomor besar menjadi **tiket antrean digital** pengguna. Nomor yang dipanggil dan jumlah nomor di depan berfungsi seperti papan panggilan klinik.

## L3.3 - Waktu Berangkat dan Pengingat

### Informasi Penting
Layar menampilkan **identitas dokter**, faskes, dan sesi praktik yang dituju, disertai **perkiraan waktu dipanggil 14.45 WIB**, **waktu tempuh 20 menit**, dan **saran waktu berangkat 14.20 WIB**. Estimasi dapat berubah mengikuti kondisi antrean. Pengguna memilih kapan pengingat giliran muncul, yaitu saat tersisa **1, 2, atau 3 nomor**, kemudian menyimpan pilihannya.

### Usability Heuristics
- **Visibility of system status** - estimasi panggilan, waktu tempuh, dan waktu berangkat ditampilkan terpisah agar dasar rekomendasi terlihat.
- **User control and freedom** - pengguna memilih sendiri kapan pengingat muncul, yaitu 1, 2, atau 3 nomor sebelum giliran.
- **Match between system and the real world** - estimasi waktu dan durasi perjalanan membantu pengguna menghubungkan progres antrean dengan persiapan berangkat.

### UI/Mobile Guidelines
Tonjolkan estimasi waktu dipanggil dan kelompokkan dengan waktu tempuh serta saran berangkat. Tandai estimasi sebagai perkiraan, buat pilihan 1, 2, atau 3 nomor mudah dibedakan, dan letakkan **Simpan Pengingat** dengan jelas.

### Tombol Navigasi
Panah kembali menuju pemantauan antrean L3.2. Pilihan **1 nomor**, **2 nomor**, atau **3 nomor** menetapkan ambang pengingat, lalu **Simpan Pengingat** menyimpan pilihan untuk tiket dan sesi tersebut.

### Metafora
Layar memakai metafora **jam keberangkatan perjalanan**. Waktu panggilan menjadi acuan, waktu tempuh menunjukkan durasi, dan saran berangkat membantu pengguna merencanakan perjalanan ke faskes.

## L3.4 - Notifikasi Giliran

### Informasi Penting
Notifikasi memberi tahu bahwa **giliran pengguna semakin dekat**. Untuk memastikan konteksnya, layar menampilkan **identitas dokter dan faskes**, **nomor antrean pengguna A-031**, serta informasi bahwa masih ada **2 nomor sebelum gilirannya**. Pengguna dapat membuka detail antrean atau menunda pengingat.

### Usability Heuristics
- **Visibility of system status** - notifikasi menyebutkan alasan pengingat dan jarak pengguna dari giliran secara konkret.
- **Recognition rather than recall** - nomor tiket dan konteks dokter/faskes ditampilkan langsung di notifikasi.
- **User control and freedom** - pengguna dapat membuka detail atau menunda pengingat, bukan hanya menerima pemberitahuan tanpa pilihan.

### UI/Mobile Guidelines
Tonjolkan pesan **Giliranmu semakin dekat** dan jumlah nomor tersisa, dengan identitas dokter dan faskes sebagai konteks. Gunakan teks bersama warna peringatan, lalu bedakan aksi **Lihat Detail Antrean** dan **Tunda Pengingat**.

### Tombol Navigasi
Panah kembali menutup notifikasi. **Lihat Detail Antrean** membuka L3.2, sedangkan **Tunda Pengingat** menunda pemberitahuan tanpa mengubah nomor atau status antrean.

### Metafora
Notifikasi terasa seperti **panggilan petugas antrean** bahwa giliran pengguna hampir tiba. Tanda seru menarik perhatian dan jumlah nomor tersisa memberi konteks.

## L3.5 - Konfirmasi Kedatangan dengan QR

### Informasi Penting
Layar menampilkan **identitas dokter**, faskes, dan sesi praktik yang perlu dicocokkan dengan tiket pengguna. Instruksi pada prototipe saat ini meminta pengguna **memindai QR resmi yang disediakan di lokasi praktik**. QR akan dicocokkan dengan **dokter, sesi, dan nomor antrean** agar kedatangan tercatat pada tiket yang benar. Setelah pemindaian, pengguna perlu mendapat status yang jelas apakah kedatangan berhasil dicatat atau perlu tindakan ulang.

### Usability Heuristics
- **Error prevention** - pencocokan QR dengan dokter, sesi, dan nomor antrean membantu mencegah check-in pada antrean yang salah.
- **Visibility of system status** - area kamera dan instruksi pemindaian memperlihatkan tindakan yang harus dilakukan. Setelah proses, tampilkan status berhasil atau gagal dengan jelas.
- **Match between system and the real world** - instruksi mengaitkan pemindaian dengan QR resmi yang tersedia di lokasi praktik.

### UI/Mobile Guidelines
Letakkan instruksi singkat di dekat area pemindai dan minta izin kamera saat digunakan. Beri umpan balik untuk pemindaian, QR tidak valid atau tidak cocok, dan check-in berhasil. Tampilkan keberhasilan hanya setelah verifikasi.

### Tombol Navigasi
Panah kembali keluar tanpa mencatat kedatangan. Area pemindai memulai kamera sesuai instruksi pada desain, sedangkan **Kembali ke Antrean** membuka L3.2.

### Metafora
Alur ini memakai metafora **meja check-in klinik**. Pemindaian QR mencatat kedatangan dan menghubungkan pasien dengan tiket, dokter, serta sesi praktik yang tepat.

> **Catatan verifikasi** - mockup L3.5 saat ini mengarahkan kamera ke QR resmi faskes. Arah QR masih ditandai belum diputuskan dalam acuan tim. Pastikan keputusan final sebelum menganggap instruksi tersebut sebagai kebutuhan yang sudah dikonfirmasi. Jangan mengubah arah berdasarkan asumsi.
