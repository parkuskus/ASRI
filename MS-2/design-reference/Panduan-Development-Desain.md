# Panduan Development Desain — UG3

Dokumen ini merangkum aset di `MS-2/design-reference/` menjadi arahan implementasi untuk lima layar UG3. Tujuannya menjaga konsistensi warna, tipografi, dan kepadatan. Arahan terbaru menjadikan dokter per sesi praktik sebagai unit pemilihan dan antrean; faskes tetap dicantumkan sebagai lokasi praktik.

## 1. Arah visual

- **Karakter:** antarmuka layanan kesehatan yang bersih, tenang, mudah dipindai, dan tetap terasa ramah.
- **Dasar:** antarmuka monokromatik berbasis Neutral; gunakan perbedaan terang-gelap untuk hierarki.
- **Aksen aktif:** Neutral 500 (`#6B7280`) untuk aksi utama, kontrol terpilih, dan aksen. Jangan pakai teal/oranye atau warna semantik pada wireframe aktif.
- **Status:** tetap dibedakan lewat teks, ikon, dan posisi; status tertunda/berhasil/error menggunakan permukaan netral, bukan warna hue berbeda.
- **Referensi inspirasi:** `References.png` adalah kumpulan contoh UI kesehatan yang beragam. Ambil prinsip hierarki dan keterbacaan; jangan menyalin warna, susunan layar, atau foto dari kolase sebagai spesifikasi UG3.
- **Grid:** gunakan kelipatan 4 px untuk jarak dan ukuran. Jarak huruf pada sampel tipografi adalah 0%.

## 2. Tipografi

`Heading.png` dan `Paragraphs.png` memberi skala ukuran, bobot visual, line-height, dan letter-spacing. Nama keluarga font tidak dicantumkan. Sampel heading dan judul wireframe yang sudah ada paling mendekati Poppins; karena font itu tersedia di Figma dan sudah dipakai pada judul layar, panduan ini menetapkan **Poppins untuk seluruh teks UG3** agar tidak bercampur dengan Inter. Ini keputusan implementasi berdasarkan sampel, bukan nama font yang dinyatakan eksplisit oleh sumber.

### Skala heading

| Peran | Ukuran | Line-height | Bobot |
|---|---:|---|---|
| H1 | 22 px | Auto | Bold |
| H2 | 20 px | Auto | Bold |
| H3 | 18 px | Auto | Bold |
| H4 | 16 px | Auto | Bold |
| H5 | 14 px | Auto | Bold |

### Skala paragraf

| Peran | Ukuran | Line-height | Bobot |
|---|---:|---:|---|
| P1 | 18 px | 28 px | Regular |
| P2 | 16 px | 28 px | Regular |
| P3 | 14 px | 28 px | Regular |
| P4 | 12 px | 28 px | Regular |
| P5 | 10 px | 28 px | Regular |

Gunakan peran berdasarkan fungsi: judul layar memakai H1; judul bagian memakai H3/H4; isi utama P2/P3; keterangan P4; label padat P5. Angka antrean atau waktu boleh lebih besar sebagai data utama, tetapi tetap memakai Poppins. Pertahankan line-height Auto pada heading. Pada layar ponsel yang padat, line-height paragraf boleh disesuaikan agar konten muat; jangan mengecilkan teks sampai sulit dibaca.

## 3. Warna

### Neutrals

| Token | Hex | Penggunaan |
|---:|---|---|
| 50 | `#F9FAFB` | Latar layar / permukaan paling terang |
| 100 | `#F3F4F6` | Permukaan sekunder |
| 200 | `#E5E7EB` | Isi komponen netral / pemisah halus |
| 300 | `#D1D5DB` | Border dan separator |
| 400 | `#9CA3AF` | Ikon atau teks nonutama |
| 500 | `#6B7280` | Metadata |
| 600 | `#4B5563` | Teks pendukung |
| 700 | `#374151` | Teks utama sekunder |
| 800 | `#1F2937` | Teks utama kuat |
| 900 | `#111827` | Teks paling kuat / kontras tinggi |

### Palet semantik dan aksen

Warna di bawah dibaca dari bidang swatch pada `Colors.png`. Kolom Primary dan Secondary memiliki ketidaksesuaian dengan kode hex yang tercetak; nilai swatch dipakai sementara agar hasil mengikuti warna visual referensi. Lihat catatan sumber di bagian 5.

| Token | 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 |
|---|---|---|---|---|---|---|---|---|---|---|
| **Primary** | `#E9FAF8` | `#D3F4F1` | `#A8E9E2` | `#7CDED4` | `#51D3C5` | `#25C8B7` | `#1EA092` | `#16786E` | `#0F5049` | `#072825` |
| **Secondary** | `#FBF2EA` | `#F7E5D5` | `#F0CBAC` | `#E8B282` | `#E19859` | `#D97E2F` | `#AE6526` | `#824C1C` | `#573213` | `#2B1909` |
| **Success** | `#F0FDF4` | `#DCFCE7` | `#BBF7D0` | `#86EFAC` | `#4ADE80` | `#22C55E` | `#16A34A` | `#15803D` | `#166534` | `#14532D` |
| **Warning** | `#FFFBEB` | `#FEF3C7` | `#FDE68A` | `#FBD34D` | `#FBBF24` | `#F59E0B` | `#D97706` | `#B45309` | `#92400E` | `#78350F` |
| **Error** | `#FEF2F2` | `#FEE2E2` | `#FECACA` | `#FCA5A5` | `#F87171` | `#EF4444` | `#DC2626` | `#B91C1C` | `#991B1B` | `#7F1D1D` |

**Pemetaan ke komponen UG3:**

- Canvas dan kartu biasa: Neutrals 50–200; teks dan border: Neutrals 300–900 sesuai kontras.
- **Override warna aktif:** tombol utama, tautan penting, border pilihan, dan pilihan terpilih memakai Neutral 500 (`#6B7280`) dengan teks putih pada isian gelap.
- Pengingat data antrean tertunda, konfirmasi kedatangan, dan error QR memakai latar/border netral. Pertahankan label status, ikon, alasan, dan tindakan pemulihan; jangan mengandalkan warna saja.
- Palet Primary/Secondary/Success/Warning/Error di atas tetap didokumentasikan sebagai isi `Colors.png`, tetapi tidak dipakai pada desain UG3 saat ini karena arahan terbaru memilih Neutral 500.
- Gunakan `#FFFFFF` atau `#000000` dari palet Base hanya bila peran visual memerlukannya; jangan menambahkan warna di luar token.

## 4. Alur dan cakupan UG3

Acuan ID/nama layar adalah `Pemetaan-Layar.md` dan `Deskripsi-Layar-PIC-13524061.md`, bukan label yang berbeda pada diagram navigasi.

| ID | Nama kanonis | Keterlacakan |
|---|---|---|
| L3.1 | Pilih Dokter dan Kondisi Antrean | UT3.1, UT3.2 |
| L3.2 | Pantau Antrean Dokter Live | UT3.3 |
| L3.3 | Waktu Berangkat dan Pengingat | UT3.4 |
| L3.4 | Notifikasi Pengingat Giliran | UT3.5 |
| L3.5 | Konfirmasi Kedatangan dengan QR | UT3.6 |

Alur kerja: **L3.1 → L3.2 → L3.3**. Notifikasi dari L3.4 membuka detail di L3.2. Dari L3.2 pengguna menuju L3.5 untuk konfirmasi QR, lalu kembali ke L3.2.

Pada setiap layar tampilkan nama dokter, jadwal/sesi, pasien yang terkait, serta faskes sebagai lokasi praktik sesuai kebutuhan ruang. Nomor dilayani, kuota, posisi, dan ETA **tidak boleh mencampur antrean dokter atau sesi yang berbeda**. Gambar rujukan baru menampilkan QR pasien untuk diperiksa di lokasi, tetapi UT3.6 masih mengharuskan pasien memindai QR di faskes; jangan mengubah arah pemindaian tanpa keputusan tim. Gunakan struktur informasi dan hierarki kartu janji temu dari gambar sebagai inspirasi, **bukan** warna hijau, foto, NIK, atau kode QR-nya.

## 5. Catatan sumber dan asumsi

1. `Colors.png` mencetak kode Primary dan Secondary yang tidak sesuai dengan warna swatch; sejumlah kode tampak berulang di kedua palet. Nilai swatch pada tabel Primary/Secondary disampel dari bagian tengah swatch. Beberapa swatch Neutrals juga tampak tidak persis sama dengan kode yang tercetak; untuk Neutrals, Success, Warning, dan Error panduan mengikuti kode hex tertulis. Konfirmasi token resmi sebelum implementasi produksi.
2. Font family tidak ditulis di `Heading.png`/`Paragraphs.png`. Poppins dipilih sebagai interpretasi visual; ganti hanya bila ada keputusan font resmi lain.
3. `Diagram Navigasi Layar.jpg` menamai L3.1 sebagai “Kondisi Antrean”, menamai L3.2 sebagai “Waktu Berangkat dan Pengingat”, menampilkan nama L3.3 yang sama, dan tidak memperlihatkan L3.5. Diagram itu perlu diselaraskan terpisah; panduan ini tidak mengubah alur kanonis.
4. `References.png` adalah kolase inspirasi, bukan spesifikasi komponen atau aturan penggunaan aset.
5. Arahan warna terbaru memilih Neutral 500 (`#6B7280`) sebagai aksen monokromatik aktif; ini menggantikan penerapan teal dan warna status sebelumnya tanpa menghapus inventaris palet sumber di dokumen ini.
6. Unit antrean berubah dari faskes/poli ke dokter per sesi pada MS-2. MS-1 tetap menjadi sumber rumusan awal; perubahan dan konflik arah QR dibahas di `Deskripsi-Layar-PIC-13524061.md`.

## 6. Checklist implementasi

- Terapkan satu keluarga Poppins dan skala heading/paragraf di atas secara konsisten.
- Gunakan warna dari token bernama; jangan memakai hex ad hoc.
- Pastikan teks penting tetap terbaca pada permukaan berwarna dan status selalu punya label/ikon selain warna.
- Pertahankan struktur, navigasi, isi, dan keadaan penting UG3 saat menerapkan visual.
- Periksa semua lima layar setelah perubahan untuk memastikan tidak ada teks terpotong, elemen bertumpuk, atau status semantik yang hilang.
