# Materi slide laporan high-fidelity UG3

**M. Aufar Rizqi K. (13524061)**

Setiap layar memiliki tiga slide sesuai contoh. Bagian pertama memuat gambar perbandingan, task, heuristik, guideline, dan inventaris komponen. Bagian kedua memuat anotasi fungsi komponen pada gambar high fidelity. Bagian ketiga memuat gambar keadaan layar dan arah interaksi. Nama layar mengikuti pemetaan MS-2, sedangkan nama berkas gambar mengikuti ekspor yang tersedia.

## L3.1 Pilih Dokter dan Kondisi Antrean

### Pengubahan Low Fidelity menjadi High Fidelity

| Low Fidelity                                                                                   | High Fi![alt text](image.png)delity                                                            |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| ![L3.1 low fidelity](../../MS-2/layar/L3.1%20-%20Pilih%20Dokter%20dan%20Kondisi%20Antrean.png) | ![L3.1 high fidelity](L3.1%20Pilih%20Dokter%20dan%20Kondisi%20Antrean%20%E2%80%94%20Happy.png) |

**UT3.1 dan UT3.2**. Mengambil nomor antrean pemeriksaan dari lokasi mana pun setelah melihat kondisi antrean dokter dan sesi praktik yang akan didatangi.

**Perubahan utama**. Kontrol memilih atau mengubah dokter, pasien, dan sesi pada low fidelity diganti dengan ringkasan **janji temu aktif** pada high fidelity. Kartu kondisi menonjolkan **6 pasien menunggu** dan **12 slot tersisa**. Nomor sedang dilayani yang ada pada low fidelity tidak tampil pada high fidelity layar ini.

#### Usability Heuristics

- **Visibility of system status**: Jumlah pasien menunggu, sisa kuota, dan waktu pembaruan membantu pengguna menilai kondisi sebelum mengambil nomor.
- **Error prevention**: Identitas pasien serta ringkasan dokter dan sesi muncul sebelum tombol pengambilan nomor.
- **Recognition rather than recall**: Dokter, faskes, dan jadwal tetap terlihat saat pengguna memastikan janji yang dipilih.

#### UI/Mobile Guideline

- Urutan satu kolom dari **dokter dan pasien** ke **kondisi antrean** dan aksi.
- Label kartu membedakan **pasien menunggu** dan **sisa kuota**.
- Tombol **Ambil Nomor Antrean** lebar dan mudah dijangkau.

#### Komponen

Doctor Session Card · Patient Summary · Queue Metric Cards · Queue Pickup Summary · Primary CTA · Bottom Navigation

### Komponen Layar

![Komponen L3.1 pada layar high fidelity](L3.1%20Pilih%20Dokter%20dan%20Kondisi%20Antrean%20%E2%80%94%20Happy.png)

1. **Doctor Session Card** menunjukkan dokter, poli, faskes, dan jadwal praktik sebagai satu konteks antrean.
2. **Patient Summary** menampilkan pasien yang akan mengambil nomor agar pengguna dapat memeriksa identitasnya.
3. **Queue Metric Cards** memisahkan pasien menunggu dan sisa kuota untuk dokter serta sesi yang ditampilkan.
4. **Queue Pickup Summary** mengulang poli, lokasi, dan jam sebelum tindakan diambil.
5. **Primary CTA — Ambil Nomor Antrean** menjadi jalur utama menuju tiket antrean.
6. **Bottom Navigation** mempertahankan akses ke bagian lain dengan Riwayat sebagai tab aktif.

**Keadaan alternatif**. [Layar tanpa janji temu aktif](L3.1%20%20Tidak%20Ada%20Janji%20Temu%20Aktif%20%E2%80%94%20Empty.png) memakai **Empty State Card** dan tombol **Buat Janji**.

### Flow Spesifik

| Keadaan awal                                                                                           | Aksi pengguna             | Keadaan berikutnya                                                                  |
| ------------------------------------------------------------------------------------------------------ | ------------------------- | ----------------------------------------------------------------------------------- |
| ![Janji temu aktif pada L3.1](L3.1%20Pilih%20Dokter%20dan%20Kondisi%20Antrean%20%E2%80%94%20Happy.png) | **Ambil Nomor Antrean** → | ![Pantau antrean pada L3.2](L3.2%20Pantau%20Antrean%20Live%20%E2%80%94%20Happy.png) |
| ![Tidak ada janji temu aktif](L3.1%20%20Tidak%20Ada%20Janji%20Temu%20Aktif%20%E2%80%94%20Empty.png)    | **Buat Janji** →          | Alur pembuatan janji, di luar layar L3                                              |

**Keterangan panah**. Nomor diambil untuk **dokter dan sesi praktik pada janji aktif**. Keadaan kosong tidak menawarkan pengambilan nomor.

## L3.2 Pantau Antrean Dokter Live

### Pengubahan Low Fidelity menjadi High Fidelity

| Low Fidelity                                                                           | High Fidelity                                                                 |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| ![L3.2 low fidelity](../../MS-2/layar/L3.2%20-%20Pantau%20Antrean%20Dokter%20Live.png) | ![L3.2 high fidelity](L3.2%20Pantau%20Antrean%20Live%20%E2%80%94%20Happy.png) |

**UT3.3**. Memantau posisi nomor antrean secara live untuk dokter dan sesi praktik yang sama dengan tiket pengguna.

**Perubahan utama**. Nomor **A-031** dibuat paling dominan sebagai tiket pengguna. **A-024 sedang dipanggil**, **6 nomor di depan**, dan waktu pembaruan tetap terpisah agar status mudah dibaca. Contoh pesan data tertunda dari low fidelity tidak tampak pada ekspor high fidelity yang tersedia.

#### Usability Heuristics

- **Visibility of system status**: Nomor tiket, status Menunggu, nomor dipanggil, posisi, dan waktu pembaruan memperlihatkan progres antrean.
- **Match between system and the real world**: Nomor tiket dan panggilan mengikuti cara pasien membaca antrean di klinik.
- **Recognition rather than recall**: Kartu dokter dan sesi memastikan pengguna tahu antrean mana yang sedang dipantau.

#### UI/Mobile Guideline

- **Nomor tiket** paling besar sebagai fokus layar.
- Label **Sedang Dipanggil** dan **Nomor di Depan** memperjelas angka.
- Tombol pengingat dan konfirmasi kedatangan dibedakan menurut fungsi.

#### Komponen

Doctor Session Card · Queue Ticket Card · Queue Status Cards · Last Updated Label · Primary CTA · Secondary CTA · Bottom Navigation

### Komponen Layar

![Komponen L3.2 pada layar high fidelity](L3.2%20Pantau%20Antrean%20Live%20%E2%80%94%20Happy.png)

1. **Doctor Session Card** mempertahankan identitas dokter, faskes, dan sesi yang terkait dengan tiket.
2. **Queue Ticket Card** menonjolkan **A-031** dan status **Menunggu** agar tiket pengguna segera dikenali.
3. **Queue Status Cards** membedakan **A-024** yang sedang dipanggil dari **6 nomor** yang masih di depan.
4. **Last Updated Label** menunjukkan kapan data antrean terakhir diperbarui.
5. **Primary CTA — Ingatkan Waktu Berangkat** membuka pengaturan estimasi dan pengingat.
6. **Secondary CTA — Konfirmasi Kedatangan** membuka layar QR untuk tiket ini.

### Flow Spesifik

| Keadaan awal                                                                          | Aksi pengguna                  | Keadaan berikutnya                                                                                      |
| ------------------------------------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------- |
| ![Tiket dan posisi pada L3.2](L3.2%20Pantau%20Antrean%20Live%20%E2%80%94%20Happy.png) | **Ingatkan Waktu Berangkat** → | ![Estimasi dan pengingat pada L3.3](L3.3%20Waktu%20Berangkat%20%26%20Pengingat%20%E2%80%94%20Happy.png) |
| ![Tiket dan posisi pada L3.2](L3.2%20Pantau%20Antrean%20Live%20%E2%80%94%20Happy.png) | **Konfirmasi Kedatangan** →    | ![Pemindaian QR pada L3.5](L3.5%20QR%20Check-In%20Resmi%20Faskes%20%E2%80%94%20Happy%20%281%29.png)     |

**Keterangan panah**. Kedua jalur menggunakan tiket dokter dan sesi yang sedang dipantau. Label waktu pembaruan membantu pengguna menilai kebaruan angka yang terlihat.

## L3.3 Waktu Berangkat dan Pengingat

### Pengubahan Low Fidelity menjadi High Fidelity

| Low Fidelity                                                                                        | High Fidelity                                                                             |
| --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| ![L3.3 low fidelity](../../MS-2/layar/L3.3%20-%20Waktu%20Berangkat%20dan%20Pengingat%20%282%29.png) | ![L3.3 high fidelity](L3.3%20Waktu%20Berangkat%20%26%20Pengingat%20%E2%80%94%20Happy.png) |

**UT3.4**. Melihat estimasi waktu panggil untuk menentukan waktu berangkat. Pilihan ambang pengingat pada layar ini mendukung pengingat giliran pada **UT3.5**.

**Perubahan utama**. Penjelasan angka yang panjang pada low fidelity dipadatkan menjadi kartu **perkiraan panggilan 14.45 WIB**, **waktu tempuh 20 menit**, dan **berangkat 14.20 WIB**. Pilihan pengingat disajikan sebagai tiga opsi yang terlihat sekaligus.

#### Usability Heuristics

- **Visibility of system status**: Ketiga waktu ditampilkan terpisah dan estimasi diberi keterangan bahwa antrean dapat berubah.
- **User control and freedom**: Pengguna dapat memilih ambang pengingat saat tersisa 1, 2, atau 3 nomor.
- **Error prevention**: Overlay estimasi tidak tersedia tidak menyajikan waktu keberangkatan yang belum dapat dihitung sebagai kepastian.

#### UI/Mobile Guideline

- **Estimasi panggilan** lebih menonjol daripada waktu tempuh dan berangkat.
- Pilihan pengingat menandai opsi terpilih dengan jelas.
- Tombol **Simpan Pengingat** muncul setelah pilihan.

#### Komponen

Doctor Session Card · Call Time Card · Travel Time Card · Departure Time Card · Reminder Selector · Primary CTA · Feedback Overlay

### Komponen Layar

![Komponen L3.3 pada layar high fidelity](L3.3%20Waktu%20Berangkat%20%26%20Pengingat%20%E2%80%94%20Happy.png)

1. **Doctor Session Card** mengaitkan estimasi dengan dokter, faskes, dan sesi praktik tertentu.
2. **Call Time Card** menonjolkan perkiraan waktu dipanggil, bukan jam praktik atau waktu berangkat.
3. **Travel Time Card** memperlihatkan durasi perjalanan yang digunakan pada contoh layar.
4. **Departure Time Card** menampilkan saran jam berangkat sebagai hasil yang perlu dibaca bersama estimasi panggilan.
5. **Reminder Selector** memberi pilihan 1, 2, atau 3 nomor sebelum giliran, dengan **1 nomor** tampak terpilih pada layar utama.
6. **Primary CTA — Simpan Pengingat** menyimpan ambang yang dipilih pengguna.
7. **Feedback Overlay** mengonfirmasi pengingat tersimpan atau menjelaskan saat estimasi perjalanan belum tersedia.

### Flow Spesifik

| Keadaan awal                                                                                | Aksi atau kondisi                         | Keadaan berikutnya                                                                                               |
| ------------------------------------------------------------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| ![Pengaturan pada L3.3](L3.3%20Waktu%20Berangkat%20%26%20Pengingat%20%E2%80%94%20Happy.png) | Pilih ambang, lalu **Simpan Pengingat** → | ![Overlay pengingat tersimpan](L3.3%20%20Overlay%20%E2%80%94%20Pengingat%20Tersimpan.png)                        |
| ![Pengaturan pada L3.3](L3.3%20Waktu%20Berangkat%20%26%20Pengingat%20%E2%80%94%20Happy.png) | Estimasi perjalanan belum tersedia →      | ![Overlay estimasi belum tersedia](L3.3%20%20Overlay%20%E2%80%94%20Estimasi%20Perjalanan%20Tidak%20Tersedia.png) |

**Keterangan panah**. Kedua overlay menyebut pengingat saat tersisa **2 nomor**, sedangkan layar utama menandai **1 nomor**. Contoh gambar belum membuktikan bahwa ketiganya berasal dari satu urutan interaksi yang konsisten. Tombol **Lihat Pengingat** dan **Kembali ke Pengingat** terlihat pada overlay, tetapi layar tujuannya tidak tersedia.

## L3.4 Notifikasi Pengingat Giliran

### Pengubahan Low Fidelity menjadi High Fidelity

| Low Fidelity                                                                           | High Fidelity                                                              |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| ![L3.4 low fidelity](../../MS-2/layar/L3.4%20-%20Notifikasi%20Pengingat%20Giliran.png) | ![L3.4 high fidelity](L3.4%20Notifikasi%20Giliran%20%E2%80%94%20Happy.png) |

**UT3.5**. Menerima dan menanggapi notifikasi pengingat giliran ketika antrean pengguna semakin dekat.

**Perubahan utama**. Rincian simulasi pada low fidelity dipadatkan menjadi pesan **Giliranmu semakin dekat**, tiket **A-031**, dan **2 nomor lagi sebelum giliranmu**. Dokter dan faskes tetap terlihat, tetapi tanggal sesi dan waktu notifikasi tidak tampak pada high fidelity.

#### Usability Heuristics

- **Visibility of system status**: Pesan utama dan jarak dua nomor menunjukkan alasan pemberitahuan.
- **Recognition rather than recall**: Nomor tiket, dokter, dan faskes tampil langsung di panel pengingat.
- **User control and freedom**: Pengguna dapat melihat detail antrean atau menunda pengingat.

#### UI/Mobile Guideline

- **Pesan singkat**, nomor tiket besar, dan posisi mudah dipindai.
- Label **2 nomor lagi** menyampaikan urgensi tanpa bergantung pada warna.
- **Lihat Detail Antrean** lebih menonjol daripada **Tunda Pengingat**.

#### Komponen

Reminder Panel · Queue Number Display · Remaining Position Notice · Primary CTA · Secondary CTA · Snooze Feedback Overlay

### Komponen Layar

![Komponen L3.4 pada layar high fidelity](L3.4%20Notifikasi%20Giliran%20%E2%80%94%20Happy.png)

1. **Reminder Panel** mengelompokkan pesan giliran, dokter, dan faskes dalam satu area perhatian.
2. **Queue Number Display** menunjukkan **A-031** sebagai nomor yang menerima pengingat.
3. **Remaining Position Notice** menerangkan bahwa masih ada **2 nomor** sebelum giliran pengguna.
4. **Primary CTA — Lihat Detail Antrean** mengantar pengguna kembali ke posisi tiket.
5. **Secondary CTA — Tunda Pengingat** menawarkan penundaan tanpa menghapus tiket.
6. **Snooze Feedback Overlay** menegaskan pengingat ditunda **5 menit** dan menyediakan jalan kembali ke antrean.

### Flow Spesifik

| Keadaan awal                                                                | Aksi pengguna              | Keadaan berikutnya                                                                                                  |
| --------------------------------------------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| ![Pengingat pada L3.4](L3.4%20Notifikasi%20Giliran%20%E2%80%94%20Happy.png) | **Lihat Detail Antrean** → | ![Pemantauan pada L3.2](L3.2%20Pantau%20Antrean%20Live%20%E2%80%94%20Happy.png)                                     |
| ![Pengingat pada L3.4](L3.4%20Notifikasi%20Giliran%20%E2%80%94%20Happy.png) | **Tunda Pengingat** →      | ![Overlay ditunda 5 menit](L3.4%20%20Overlay%20%E2%80%94%20Pengingat%20Ditunda.png) → **Kembali ke antrean** → L3.2 |

**Keterangan panah**. Menunda pengingat mengubah waktu pemberitahuan berikutnya, bukan nomor atau posisi antrean pengguna.

## L3.5 Konfirmasi Kedatangan dengan QR

### Pengubahan Low Fidelity menjadi High Fidelity

| Low Fidelity                                                                                | High Fidelity                                                                                  |
| ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| ![L3.5 low fidelity](../../MS-2/layar/L3.5%20-%20Konfirmasi%20Kedatangan%20dengan%20QR.png) | ![L3.5 high fidelity](L3.5%20QR%20Check-In%20Resmi%20Faskes%20%E2%80%94%20Happy%20%281%29.png) |

**UT3.6**. Memindai kode QR untuk konfirmasi kedatangan pada antrean dokter dan sesi praktik yang terkait dengan tiket pengguna.

**Perubahan utama**. Area kamera pada low fidelity dikembangkan menjadi area pemindai yang lebih menonjol dengan instruksi dekat kamera. Kartu konteks dan pesan pencocokan kode menekankan bahwa verifikasi berkaitan dengan **dokter, sesi, dan nomor antrean**, bukan seluruh antrean faskes.

#### Usability Heuristics

- **Recognition rather than recall**: Dokter, faskes, dan sesi tetap terlihat saat pengguna melihat instruksi pemindaian.
- **Error prevention**: Pesan pencocokan mengingatkan bahwa QR harus sesuai dengan tiket dokter dan sesi terkait.
- **Visibility of system status**: Overlay **Memverifikasi QR** memperlihatkan proses berlangsung sebelum ada hasil akhir.

#### UI/Mobile Guideline

- Instruksi singkat berada dekat **area pemindai**.
- Area pemindai terpisah dari informasi dokter dan sesi.
- **Kembali ke Antrean** menyediakan jalan keluar dari pemindaian.

#### Komponen

Doctor Session Card · Scanner Area · QR Matching Notice · Secondary CTA · Validation Overlay

### Komponen Layar

![Komponen L3.5 pada layar high fidelity](L3.5%20QR%20Check-In%20Resmi%20Faskes%20%E2%80%94%20Happy%20%281%29.png)

1. **Doctor Session Card** menunjukkan antrean yang akan menerima catatan kedatangan.
2. **Scanner Area** memperlihatkan area kamera dan instruksi memindai QR pada tampilan prototipe.
3. **QR Matching Notice** menjelaskan pencocokan kode dengan dokter, sesi, dan nomor antrean.
4. **Secondary CTA — Kembali ke Antrean** mengembalikan pengguna ke L3.2 tanpa mengklaim kedatangan tercatat.
5. **Validation Overlay** menampilkan status **Memverifikasi QR** dan tombol **Lanjutkan simulasi**.

### Flow Spesifik

| Keadaan awal                                                                                     | Aksi atau kondisi          | Keadaan berikutnya                                                                         |
| ------------------------------------------------------------------------------------------------ | -------------------------- | ------------------------------------------------------------------------------------------ |
| ![Pemindaian pada L3.5](L3.5%20QR%20Check-In%20Resmi%20Faskes%20%E2%80%94%20Happy%20%281%29.png) | QR terbaca pada simulasi → | ![Overlay memverifikasi QR](L3.5%20%20Overlay%20%E2%80%94%20Sedang%20Memvalidasi%20QR.png) |
| ![Pemindaian pada L3.5](L3.5%20QR%20Check-In%20Resmi%20Faskes%20%E2%80%94%20Happy%20%281%29.png) | **Kembali ke Antrean** →   | ![Pemantauan pada L3.2](L3.2%20Pantau%20Antrean%20Live%20%E2%80%94%20Happy.png)            |

**Keterangan panah**. Ekspor hanya memperlihatkan proses validasi, **bukan hasil berhasil atau gagal**. Arah QR pada referensi masih belum diputuskan. Instruksi kamera pengguna memindai QR di lokasi adalah **tampilan prototipe saat ini**, bukan keputusan final tim.
