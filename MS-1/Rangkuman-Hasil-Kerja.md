# Rangkuman Pembahasan MS-1 Requirement K1-03 ASRI

> Rangkuman ini mencakup materi utama PDF _MS1-Requirement-K1-03-ASRI_compressed.pdf_ (67 halaman): topik, riset pengguna, analisis masalah, user goals, proses dan persona, user tasks, tanggung jawab sistem, usability/UX goals, kebijakan AI, dan evidence gathering. Ketidaksesuaian sumber dicatat pada bagian akhir.

## 1. Topik dan arah solusi

Kelompok 3 mengangkat **timpangnya akses layanan kesehatan primer di Indonesia akibat keterbatasan fasilitas dan tenaga kesehatan**. Materi pembuka menyebut 27% penduduk dengan keluhan kesehatan tidak mendapat layanan yang dibutuhkan, rasio puskesmas 1,4 per 100.000 penduduk dibanding standar WHO minimal 2 per 100.000, kekurangan 29.179 dokter spesialis, dan jarak rata-rata 2,6 km dari tempat tinggal ke fasilitas kesehatan (faskes) terdekat. Angka dan atribusi ini adalah klaim yang ditampilkan PDF, bukan verifikasi independen.

Arah proyek ialah mengoptimalkan platform untuk mendukung akses universal terhadap layanan kesehatan primer berkualitas. Kaitannya dengan SDG 3 mencakup **Target 3.8** (cakupan kesehatan semesta/UHC dan akses layanan dasar terjangkau) serta **Target 3.d** (penguatan kapasitas sistem kesehatan untuk peringatan dini dan pengelolaan risiko). Informasi jadwal dan ketersediaan real-time serta pemantauan antrean dimaksudkan untuk membantu mengurangi penumpukan dan hambatan akses.

## 2. Sasaran pengguna dan riset

### Segmen sasaran

| Segmen                   | Karakteristik dalam dokumen                                                                                                                   |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **The Busy Student**     | Target utama; usia 18–24, mahasiswa/pelajar dengan jadwal padat, tech-savvy, mobilitas kampus/kos, mengutamakan efisiensi dan keterjangkauan. |
| **The Working Adult**    | Target kedua; usia 25–44, pekerja dengan jam kerja terikat yang membutuhkan kepastian jadwal dan layanan di luar jam kerja.                   |
| **The Family Caregiver** | Target ketiga; usia 25–54, pengurus keluarga yang membutuhkan kemudahan pengelolaan kesehatan dan rekam medis beberapa anggota.               |

Dokumen menyatakan segmen mencakup pria dan wanita. Minat, motivasi, frekuensi penggunaan, dan contoh faskes dibahas di halaman target pengguna (hlm. 4).

### Tujuan dan metode

Riset mengevaluasi aksesibilitas/transparansi informasi, efisiensi booking dan antrean digital, serta perilaku dan preferensi pengguna. Metodenya: (1) **secondary research** tentang inefisiensi layanan primer/SDG 3 dan observasi aplikasi kesehatan; (2) **survei Google Form kepada 59 responden** tentang demografi, pilihan/frekuensi berobat, kendala antrean, fitur prioritas, dan kenyamanan terhadap kerahasiaan rekam medis digital; (3) **wawancara mendalam dengan 6 pengguna terpilih** tentang pengalaman, ekspektasi alur, dan kekhawatiran terhadap aplikasi kesehatan digital.

### Temuan survei

- **Usia responden:** 18–24 tahun 52,5%; 25–34 tahun 16,9%; 35–44 tahun 16,9%; 45–54 tahun 11,9%; di atas 54 tahun 1,7%. Berdasarkan peran: pelajar/mahasiswa 50,8%; tenaga kesehatan 16,9%; orang tua/kepala keluarga 16,9%; pekerja/karyawan 15,3%.
- **Mahasiswa:** 40% punya jaminan dan tahu cara memakainya; 36,7% punya tetapi tidak tahu cara memakai; 20% tidak punya; 3,3% tidak tahu. Kendala yang ditampilkan: jam praktik bentrok kuliah 40%, malas mengurus administrasi 23,3%, kurang informasi operasional 13,3%, antrean menyebabkan bolos 10%, dan banyak tugas 3,3%.
- **Pekerja:** pilihan faskes mencakup dokter langganan, rumah sakit, klinik swasta, puskesmas, klinik perusahaan, dan praktik bidan. Bentuk jaminan: BPJS kantor 30%, asuransi pribadi 20%, tanpa jaminan 20%, BPJS mandiri 10%, asuransi swasta kantor 10%, dan hanya berobat untuk sakit kecil 10%. Kendala mencakup bentrok jam praktik, klaim asuransi, sulit menemukan faskes, antrean, dan keterbatasan waktu.
- **Pengurus keluarga:** 50% mengurus 2–3 anggota, 30% mengurus 4–5, dan 20% lebih dari 5. Anggota yang diurus meliputi anak, pasangan, diri sendiri, orang tua/lansia, dan lainnya. Kendala sakit mendadak meliputi tidak tahu jam operasional/urgensi, transportasi, dan tidak bisa mendampingi.
- **Pengalaman aplikasi kesehatan** (selain tenaga kesehatan): 46,9% pernah menggunakan sekali, 32,7% mencoba lalu berhenti, dan 20,4% belum pernah. Diagram alasan berhenti tidak memberi angka label yang cukup jelas untuk diringkas dengan andal.
- **Fitur:** kebutuhan yang didata meliputi booking online, jadwal dokter, live tracking antrean, pencarian faskes, pengantaran obat, pengingat kontrol, konsultasi online, pembayaran, rekam medis digital, rating, profil keluarga, dan edukasi. Tiga fitur unggulan yang ditampilkan: jadwal dokter/faskes real-time, booking online, serta tracking dan estimasi antrean. Diagram kesediaan membayar tidak mencantumkan angka yang cukup terbaca.
- **Tenaga kesehatan:** tempat kerja yang ditampilkan: puskesmas 30%, klinik swasta 30%, rumah sakit 20%, praktik mandiri 20%. Kanal jadwal pasien mencakup WhatsApp, datang langsung, informasi, telepon, situs web, dan aplikasi. Kendala antrean: konsultasi terpotong, pasien tanpa janji, lonjakan pasien, kurang SDM administrasi, dan sulit memberi update.

### Wawancara

Lima kesulitan yang disorot: reservasi dan antrean lama; sebagian pengguna lebih nyaman datang langsung; alur aplikasi kurang jelas; jadwal dokter tidak cocok; dan aplikasi terasa lambat.

## 3. Analisis masalah

| Kode   | Masalah                        | Dampak/implikasi                                                                                     |
| ------ | ------------------------------ | ---------------------------------------------------------------------------------------------------- |
| **M1** | Ketidakpastian antrean         | Waktu terbuang; dokter dapat tidak hadir atau jadwal batal setelah pasien tiba.                      |
| **M2** | Kebingungan administrasi BPJS  | Pengguna tidak memahami alur, menganggap rujukan berbelit, atau kesulitan pindah FKTP.               |
| **M3** | Bentrok dengan jadwal harian   | Jam operasional FKTP/praktik dokter berbenturan dengan kuliah atau kerja.                            |
| **M4** | Hambatan mobilisasi saat sakit | Pengguna yang tinggal sendiri kesulitan menuju faskes saat lemah atau tanpa transportasi/pendamping. |
| **M5** | Kekhawatiran kerahasiaan medis | Pengguna ragu pada keamanan data kesehatan digital.                                                  |

## 4. User goals

1. **UG1 — Pekerja/karyawan:** mencari dan memfilter faskes berdasarkan lokasi dan jam operasional (sore, malam, akhir pekan), agar dapat berobat tanpa mengambil cuti.
2. **UG2 — Mahasiswa sibuk:** memahami pendaftaran dan hak jaminan melalui penyajian visual ringkas dan intuitif, agar tidak bingung mengurus administrasi.
3. **UG3 — Mahasiswa sibuk:** memperoleh estimasi waktu panggil akurat dan memantau posisi antrean live, agar tidak menghabiskan waktu berjam-jam di faskes.
4. **UG4 — Mahasiswa sibuk:** berkonsultasi awal online dan terhubung dengan pengantaran obat resep, agar tetap mendapat layanan saat terlalu sakit untuk keluar.
5. **UG5 — Pengurus keluarga:** memperoleh kejelasan perlindungan dan enkripsi rekam medis digital, agar kerahasiaan data keluarga terjaga.

## 5. Proses pengguna sebelum aplikasi

PDF menyajikan empat user process diagram dengan swimlane:

- **Mahasiswa:** menyadari sakit dan memilih waktu; mencari faskes lewat Maps, media sosial, atau teman; datang tanpa kepastian dokter, kuota, dan antrean; menunggu tanpa estimasi; lalu menebus obat dan membayar/menggunakan jaminan. Teman/apoteker memberi saran lisan; petugas mendaftarkan dan memberi nomor manual; dokter memeriksa dan memberi resep.
- **Pekerja:** keluhan muncul saat kerja; menahan sakit atau meminta izin; mencari faskes yang buka setelah kerja; dapat menemukan faskes tutup atau jadwal keliru; antre hingga memotong istirahat/waktu pulang; lalu mengurus obat, klaim/reimburse, dan laporan kantor. Atasan menilai izin, petugas mendaftarkan, dokter dapat menerbitkan surat sakit.
- **Pengurus keluarga:** mengingat imunisasi/kontrol dan keluhan; memilih faskes serta menilai urgensi; menyiapkan kartu BPJS dan berkas fisik; mendampingi antre; mencatat kontrol manual. Anggota menyampaikan keluhan, petugas mencari berkas terpisah, tenaga kesehatan memeriksa dan menjadwalkan kontrol.
- **Tenaga kesehatan:** menyusun jadwal/cuti; memanggil dan memeriksa pasien serta mencatat rekam medis kertas/semi-digital; mengurus laporan dan administrasi. Staf menyebarkan perubahan lewat papan, telepon, WhatsApp, atau media sosial; pasien bertanya lewat kanal tersebut atau datang tanpa janji; petugas mendaftarkan dan menjawab pertanyaan antrean.

## 6. Persona dan skenario

- **Justin — mahasiswa, 20 tahun:** literasi digital tinggi, jadwal kuliah/proyek/panitia padat, tidur tidak teratur. Ingin memantau antrean akurat dan datang tepat waktu, serta berkonsultasi dan menerima obat di kos. Pain point: menunggu, administrasi jaminan yang kaku, dan sulit bepergian saat sakit. Menyukai antarmuka langsung, minimalis, dan dark mode.
- **Kevin — karyawan swasta, 28 tahun:** bekerja 08.00–17.00 dengan jadwal kaku. Ingin menemukan faskes yang buka sore/malam/akhir pekan, menyaring lokasi/rute, dan membuat reservasi tanpa mengorbankan pekerjaan; menggunakan waktu istirahat untuk merencanakan kunjungan.
- **Ibu Maya — pengurus keluarga, 35 tahun:** mengurus imunisasi anak dan kontrol diabetes mertua. Ingin memusatkan rekam medis dan mendapat jaminan perlindungan data. Khawatir kebocoran/penyalahgunaan dan antarmuka rumit; membutuhkan multi-profil, penjelasan privasi awam, serta beranda sederhana.

Skenario yang ditampilkan: Justin mengambil antrean saat menjelang ujian, memantau ETA sambil mengerjakan tugas, lalu berangkat saat tersisa dua pasien; saat demam di kos, ia berkonsultasi jarak jauh dan menerima obat. Kevin mencari klinik di rute pulang yang buka setelah pukul 18.00 saat migrain. Ibu Maya mendigitalkan berkas keluarga setelah mempelajari penjelasan enkripsi dan privasi.

## 7. User tasks dan proses terkait

| Goal / PIC         | Proses                                                                              | User tasks                                                                                                                                                                                                                                                              |
| ------------------ | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **UG1 / 13524049** | Cari faskes, tinjau jadwal, filter jam                                              | **UT1.1** cari faskes menurut radius kantor/rumah; **UT1.2** lihat rute/peta; **UT1.3** pilih dokter dan jadwal real-time; **UT1.4** periksa pembayaran/penjaminan; **UT1.5** filter jam operasional.                                                                   |
| **UG2 / 13524031** | Cek hak jaminan, verifikasi, panduan kedatangan                                     | **UT2.1** lihat status aktif dan benefit; **UT2.2** unggah/pilih dan verifikasi BPJS/polis melalui kamera; **UT2.3** akses roadmap visual dari loket hingga obat.                                                                                                       |
| **UG3 / 13524061** | P07 ambil antrean digital; P08 pantau/ETA; P09 pengingat; P10 verifikasi kedatangan | **UT3.1** ambil nomor dari mana pun; **UT3.2** lihat kondisi antrean sebelum mengambil nomor; **UT3.3** pantau posisi live; **UT3.4** lihat ETA untuk menentukan waktu berangkat; **UT3.5** terima/tanggapi pengingat; **UT3.6** pindai QR untuk konfirmasi kedatangan. |
| **UG4 / 13524043** | Pilih/inisiasi konsultasi; konsultasi/resep; bayar/lacak obat                       | **UT4.1** cari dokter online, lihat biaya, mulai konsultasi dari kos; **UT4.2** sampaikan keluhan dan terima resep digital; **UT4.3** konfirmasi alamat, bayar cashless, lacak kurir.                                                                                   |
| **UG5 / 13524019** | Persetujuan privasi; hak akses; audit                                               | **UT5.1** baca kebijakan enkripsi dan setujui pendaftaran keluarga; **UT5.2** atur/cabut akses rekam medis; **UT5.3** pantau log akses.                                                                                                                                 |

Interaksi dan metafora yang dijelaskan: UT1 memakai radar/radius, peta, matriks jadwal, kartu jaminan, dan filter; UT2 memakai kartu/domp(et) jaminan digital, OCR, dan roadmap; UT3 memakai mesin karcis, papan antrean, pelacak seperti ojek online, ETA, pager restoran, dan QR seperti boarding pass; UT4 memakai direktori dokter, ruang komunikasi virtual, checkout dan pelacakan kiriman; UT5 memakai informed consent, kunci/brankas akses, serta buku tamu audit.

## 8. Tanggung jawab sistem / fungsionalitas

Daftar ini adalah kebutuhan yang dirumuskan dalam MS-1, bukan bukti bahwa fitur sudah dibangun.

### F1 — Find and Select Primary Healthcare Facility (PIC 13524049)

- **F1.1–F1.2:** deteksi lokasi/radius pencarian 1–5 km; katalog faskes terdekat diurutkan berdasarkan jarak.
- **F1.3–F1.4:** peta interaktif dengan pin/rute; kalkulasi jarak, ETA, dan trafik real-time.
- **F1.5–F1.6:** profil faskes, dokter, jadwal dan sisa kuota real-time; pemesanan/penguncian slot konsultasi.
- **F1.7–F1.8:** direktori penjaminan (BPJS, asuransi, umum) dan verifikasi status aktif.
- **F1.9–F1.10:** kontrol filter jam operasional dan pembaruan daftar menurut filter.

### F2 — Manage Health Coverage and Workflow (PIC 13524031)

- **F2.1–F2.2:** dashboard status jaminan dan rincian cakupan tindakan dibanding pembayaran mandiri.
- **F2.3–F2.4:** OCR kartu melalui kamera, validasi berkas, dan tampilan status.
- **F2.5–F2.6:** roadmap alur faskes dan panduan langkah pasien di lokasi.

### F3 — Track Clinic Queue Status (PIC 13524061)

- **F3.1–F3.2:** pilih faskes/poli; terbitkan, simpan, dan tampilkan nomor antrean digital.
- **F3.3–F3.4:** tampilkan jumlah menunggu, nomor dilayani, sisa kuota; sinkronkan data antrean berkala dengan faskes.
- **F3.5:** pelacak posisi live yang memperbarui nomor dipanggil dan selisih posisi otomatis tanpa muat ulang.
- **F3.6:** ringkasan daftar antrean aktif pengguna.
- **F3.5 (kode terduplikasi):** estimasi waktu panggil berdasar posisi dan rata-rata durasi layanan.
- **F3.8:** bandingkan ETA panggilan dengan waktu perjalanan.
- **F3.9–F3.10:** atur ambang pengingat (misalnya tersisa dua nomor); kirim push notification dengan pilihan membuka detail atau menunda.
- **F3.7 dan F3.12:** pindai QR untuk konfirmasi kedatangan, catat ke sistem faskes, dan tampilkan keberhasilan tanpa lapor ulang ke loket.

### F4 — Online Medical Consultation & Medicine Delivery (PIC 13524043)

- **F4.1–F4.2:** direktori dokter online, spesialisasi/tarif, dan gateway ruang konsultasi.
- **F4.3–F4.4:** chat/video real-time serta resep elektronik setelah konsultasi.
- **F4.5–F4.6:** konfirmasi alamat/pembayaran cashless dan pelacakan kurir real-time.

### F5 — Manage Family Medical Data Privacy (PIC 13524019)

- **F5.1–F5.2:** ringkasan enkripsi sebelum pendaftaran dan pencatatan persetujuan privasi aktif.
- **F5.3–F5.4:** direktori pihak yang mendapat izin dan pencabutan akses instan.
- **F5.5–F5.6:** audit log akses medis kronologis, dengan filter tanggal dan profil keluarga.

## 9. Usability goals dan UX goals

| Masalah | Goal | Usability goal    | UX goal         | Arah yang dijelaskan                                                             |
| ------- | ---- | ----------------- | --------------- | -------------------------------------------------------------------------------- |
| M1      | UG1  | **Efficiency**    | **Satisfying**  | Filter jadwal membantu pekerja menghindari cuti dan memberi kepuasan.            |
| M2      | UG2  | **Learnability**  | **Reassuring**  | Roadmap visual memudahkan pemahaman BPJS dan memberi kepastian.                  |
| M3      | UG3  | **Effectiveness** | **Relieving**   | Tracking/ETA mendukung kedatangan tepat waktu dan mengurangi stres menunggu.     |
| M4      | UG4  | **Utility**       | **Helpful**     | Telemedisin hingga obat membantu pasien yang sulit keluar kamar.                 |
| M5      | UG5  | **Safety**        | **Trustworthy** | Kontrol akses dan audit dimaksudkan mengurangi risiko dan membangun kepercayaan. |

## 10. Kebijakan AI dan evidence gathering

AI diizinkan untuk **media pembelajaran** (eksplorasi teori/konsep dasar IMK) dan **penataan format** (tata bahasa serta format laporan/presentasi). Batas kelompok: autentisitas persona harus berasal dari data kuesioner aktual dan rumusan masalah/proses bisnis dirancang tanpa intervensi AI. Halaman terakhir memuat **Evidence Gathering**, berupa dokumentasi visual kegiatan pengumpulan bukti/wawancara.

## 11. Catatan ketidaksesuaian sumber

1. **Angka 27% pada pembuka:** teks menyebut 27% penduduk berkeluhan kesehatan _tidak mendapat_ layanan, tetapi diagram pai menandai 27% sebagai **terlayani** dan 73% sebagai **tidak terlayani**. Kedua versi dicatat; angka yang dimaksud perlu dikonfirmasi kepada penyusun.
2. **UT3.5:** tabel User Task hlm. 35 menempatkan **UT1.5** (filter jam) di bawah UG3/P09. Deskripsi hlm. 49 dan pemetaan fungsi hlm. 61 menyebut **UT3.5** sebagai menerima/menanggapi pengingat. Ringkasan menggunakan UT3.5 untuk pengingat berdasarkan uraian itu, tetapi mencatat salah label pada tabel.
3. **Kode F3:** F3.5 dipakai dua kali (pelacak posisi live dan ETA); F3.7 muncul untuk QR, dilanjutkan F3.8–F3.10 lalu F3.12. Penomoran dipertahankan sesuai sumber dan perlu direkonsiliasi.
4. **Label wawancara:** slide metode hlm. 6 melabeli survei dan wawancara mendalam sebagai **Quantitative Research**, sedangkan uraian menyebut wawancara mendalam. Ketidaksesuaian label dicatat, bukan diasumsikan sebagai perubahan metode.
5. **Pemetaan usability/UX UG3:** tabel hlm. 64–65 mengaitkan UG3 dengan **F3.1–F3.9**, tidak mencakup beberapa fungsi pengingat/konfirmasi dan tidak menyelesaikan duplikasi F3.5.
6. **Ejaan:** PDF memiliki variasi/kemungkinan salah ketik seperti “swata”, “pengelolaaan”, dan “kuris”. Narasi dirapikan, tetapi ketidaksesuaian substantif dan kode sumber tetap dicatat.

## 12. Kesimpulan

MS-1 bergerak dari isu akses layanan primer, melalui riset dan lima masalah, menuju lima user goals serta 20 user tasks yang dipetakan pada tanggung jawab sistem F1–F5. Cakupan solusi: pencarian/jadwal faskes, jaminan dan alur kunjungan, antrean digital, konsultasi dan pengantaran obat, serta privasi rekam medis keluarga. Setiap goal dipasangkan dengan usability dan pengalaman yang diharapkan. Dokumen juga membatasi penggunaan AI pada pembelajaran dan pemformatan.

## Sumber

- `MS-1/MS1-Requirement-K1-03-ASRI_compressed.pdf`, 67 halaman: topik/riset hlm. 1–21; goals/proses/persona/skenario hlm. 22–33; user task hlm. 34–56; fungsi hlm. 57–63; usability/UX hlm. 64–65; kebijakan AI hlm. 66; evidence gathering hlm. 67.
- Rincian pekerjaan UG3/PIC 13524061 yang sebelumnya ada pada berkas ini telah digantikan oleh rangkuman lengkap MS-1; detail spesifik wireframe UG3 perlu dirujuk ke dokumen kerja Figma/MS-2 terkait.
