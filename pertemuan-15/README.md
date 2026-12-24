# pertemuan-15# P15 - Laporan Lanjutan, Pencetakan, dan Penguatan Arsitektur MVC

## A. Validasi Baseline P14

| Komponen | Hasil Pemeriksaan | Status |
| ------------------------- | ----------------- | ------ |
| Sumber artefak P14 | Artefak P14 tersedia dan digunakan sebagai dasar pengembangan P15. | Berhasil |
| Workspace dan konfigurasi | Workspace, konfigurasi aplikasi, dan pengaturan proyek telah diperiksa dan sesuai. | Berhasil |
| Struktur aplikasi dan MVC | Struktur folder, pemisahan Model, View, dan Controller, serta komponen pendukung aplikasi tersedia dan berjalan dengan baik. | Berhasil |
| Koneksi basis data | Koneksi basis data berhasil dan aplikasi dapat mengakses tabel yang dibutuhkan. | Berhasil |
| Route Laporan Sewa | Route laporan sewa tersedia dan dapat diakses dengan baik. | Berhasil |
| Controller Laporan Sewa | Controller laporan sewa tersedia dan dapat menjalankan proses pengolahan serta menampilkan laporan. | Berhasil |
| Model pengolahan laporan | Model pengolahan laporan tersedia dan dapat mengambil serta mengolah data transaksi sesuai kebutuhan. | Berhasil |
| View Laporan Sewa | View laporan sewa berhasil ditampilkan, termasuk filter periode, rekapitulasi, dan tabel rincian transaksi. | Berhasil |
| Fitur P1–P14 | Seluruh fitur dari P1 sampai P14 tetap tersedia dan dapat digunakan tanpa kendala. | Berhasil |
| Pengujian kondisi awal | Pengujian kondisi awal aplikasi telah dilakukan dan tidak ditemukan kesalahan maupun kendala. | Berhasil |

**Temuan dan perbaikan:**
- Tidak ditemukan kendala pada proses pemeriksaan baseline P14.
- Tidak diperlukan perbaikan karena seluruh komponen aplikasi telah berjalan sesuai fungsinya.
- Seluruh fitur dan konfigurasi siap digunakan sebagai dasar pengembangan P15.

**Status Baseline P14:** Siap Digunakan

**Catatan:**
- Baseline P14 dinyatakan siap digunakan sebagai dasar pengembangan P15.
- Struktur aplikasi, konfigurasi, koneksi basis data, dan fitur sebelumnya tetap dipertahankan.
- Pengembangan P15 dapat dilanjutkan tanpa mengubah fitur P1–P14 yang telah berjalan dengan baik.

## B. Analisis Kebutuhan Laporan Lanjutan dan Pencetakan

### B.1. Kebutuhan Laporan Lanjutan

Pengembangan P15 melanjutkan fitur Laporan Sewa P14 dengan mempertahankan penyaringan berdasarkan periode.

Informasi yang disajikan meliputi:

1. Periode laporan.
2. Rincian transaksi penyewaan.
3. Jumlah transaksi.
4. Total pembayaran sewa.
5. Total denda.

### B.2. Kebutuhan Keluaran Cetak

Keluaran cetak dikembangkan dengan ketentuan:

1. Menggunakan parameter periode yang sama dengan laporan pada layar.
2. Menampilkan rincian dan rekapitulasi laporan.
3. Menggunakan CSS `@media print`.
4. Menggunakan JavaScript `window.print()`.
5. Menyembunyikan elemen antarmuka yang tidak diperlukan.
6. Mempertahankan pengendalian akses admin.

### B.3. Pemetaan Kebutuhan ke Komponen MVC

| Komponen | Tanggung Jawab |
|---|---|
| Model | Mengambil dan mengolah data Laporan Sewa. |
| Controller | Mengelola akses, parameter, data, dan alur penyajian. |
| View | Menampilkan laporan dan keluaran siap cetak. |

### B.4. Komponen yang Digunakan

| Komponen | File/Method | Rencana Penggunaan |
|---|---|---|
| Model | `Dasbor_model::getLaporanTransaksi()` | Digunakan kembali. |
| Controller | `Laporan_controller::sewa()` | Dipertahankan dan disesuaikan jika diperlukan. |
| Controller | `Laporan_controller::cetakSewa()` | Menangani keluaran cetak. |
| Controller | `Laporan_controller::ambilDataLaporanSewa()` | Menyiapkan data laporan dan rekapitulasi. |
| View | `admin/laporan_sewa.php` | Menampilkan laporan dan tombol cetak. |
| View | `admin/laporan_sewa_cetak.php` | Menampilkan keluaran siap cetak. |
| Route | `admin/laporan/sewa/cetak` | Mengakses method keluaran cetak. |

### B.5. Ketentuan Pengembangan

- Menggunakan kembali Model laporan P14.
- Mempertahankan fitur P1–P14 yang masih digunakan.
- Menggunakan parameter dan kriteria laporan yang konsisten.
- Mempertahankan pengendalian akses admin.
- Tidak menambahkan fitur laporan lain di luar ruang lingkup P15.
- Tidak mengubah struktur basis data tanpa kebutuhan yang terbukti.

**Catatan:** Implementasi dan hasil pengujian akan dicatat pada bagian berikutnya sesuai tahapan pengembangan P15.

## C. Pengolahan Data Laporan untuk Keluaran Cetak

### C.1. Model yang Digunakan

Model pengolahan laporan menggunakan berkas:

`application/models/Dasbor_model.php`

Method yang digunakan:

`getLaporanTransaksi($tanggalMulai, $tanggalSelesai)`

Method tersebut digunakan kembali untuk memperoleh data laporan Sewa berdasarkan periode transaksi.

### C.2. Teknik Pengolahan Data

Pengolahan data laporan menerapkan:

1. MySQLi untuk koneksi dan interaksi dengan basis data.
2. Prepared statement untuk pemrosesan parameter periode.
3. INNER JOIN untuk menghubungkan transaksi dengan data penyewa.
4. Subquery untuk menghitung jumlah kendaraan, pembayaran valid, dan denda.
5. COUNT() dan SUM() untuk penghitungan data.
6. Filtering berdasarkan tanggal mulai transaksi.

Berarti bagian C.3 dapat diisi seperti berikut:

### **C.3. Hasil Pemeriksaan**

- **Periode yang diperiksa:** 9 Desember 2026 sampai dengan 10 Desember 2026.
- **Kondisi data:** Data transaksi tersedia.
- **Kesesuaian data transaksi:** Data transaksi yang ditampilkan pada dasbor dan laporan sesuai dengan periode yang dipilih.
- **Kesesuaian jumlah kendaraan:** Jumlah kendaraan yang ditampilkan sesuai dengan data transaksi yang diuji.
- **Kesesuaian pembayaran dan denda:** Ringkasan pembayaran valid dan total denda ditampilkan sesuai hasil pemeriksaan.
- **Temuan atau perbaikan:** Belum ditemukan kendala selama pemeriksaan.

### C.4. Kesimpulan
Model laporan Sewa dapat digunakan kembali untuk menyediakan data pada halaman laporan dan keluaran cetak.

## **D. Pengembangan Controller Laporan dan Keluaran Cetak**

### **D.1. Berkas dan Method**

Berkas yang dikembangkan:

`application/controllers/Laporan_controller.php`

Method yang digunakan:

- `sewa()` untuk menampilkan halaman laporan.
- `cetakSewa()` untuk menampilkan keluaran siap cetak.
- `ambilDataLaporanSewa()` untuk menyiapkan filter, data, dan rekapitulasi.
- `validasiTanggal()` untuk memvalidasi parameter tanggal.
- `wajibMetode()` untuk membatasi metode HTTP.

### **D.2. Pengendalian Permintaan**

Controller menerapkan:

- Pemeriksaan hak akses admin.
- Pembatasan metode HTTP GET.
- Validasi format dan validitas tanggal.
- Pemeriksaan urutan tanggal mulai dan tanggal selesai.
- Penanganan kesalahan pengambilan data laporan.

### **D.3. Pengolahan dan Penyajian Data**

Data laporan diperoleh melalui:

`Dasbor_model::getLaporanTransaksi()`

Rekapitulasi yang disiapkan Controller meliputi:

- Total pembayaran sewa.
- Total denda.

Data yang sama digunakan untuk halaman laporan dan keluaran cetak.

### **D.4. Hasil Pengujian**

| Pengujian                          | Hasil    |
| ---------------------------------- | -------- |
| Halaman Laporan Sewa               | Berhasil |
| Filter periode                     | Berhasil |
| Validasi tanggal                   | Berhasil |
| Periode tanpa transaksi            | Berhasil |
| Pengendalian akses halaman laporan | Berhasil |
| Kesesuaian data dan rekapitulasi   | Berhasil |

**Temuan atau perbaikan:**

Tidak ditemukan kendala selama pengujian. Seluruh pengujian berjalan sesuai hasil yang diharapkan.

### **D.5. Kesimpulan**

Controller telah berhasil mengelola permintaan laporan dan keluaran cetak dengan menggunakan sumber data serta parameter periode yang sama. Validasi tanggal, pengendalian akses, pengolahan data, dan rekapitulasi berjalan sesuai hasil pengujian.

Berikut isian E.3 berdasarkan hasil pengujian navigasi dan fitur sebelumnya. Untuk pemeriksaan route secara langsung, pastikan hasilnya memang sudah kamu cek.

### **E.3. Pemeriksaan Route dan Navigasi**

| No. | Aspek Pemeriksaan                   | Hasil Aktual                                                                   | Status |
| --- | ----------------------------------- | ------------------------------------------------------------------------------ | ------ |
| 1   | Pemetaan route laporan              | Route `admin/laporan/sewa` diarahkan ke `Laporan_controller/sewa`.             | Sesuai |
| 2   | Pemanggilan method `sewa()`         | URL laporan berhasil memanggil method `sewa()` pada Controller.                | Sesuai |
| 3   | Tautan menu Laporan                 | Menu Laporan berhasil mengarahkan pengguna ke halaman Laporan Sewa.            | Sesuai |
| 4   | Tautan menu Dasbor Analitik         | Menu Dasbor Analitik berhasil mengarahkan pengguna ke halaman dasbor.          | Sesuai |
| 5   | Keberlanjutan route dan menu P1–P14 | Menu dan fitur sebelumnya tetap dapat diakses setelah integrasi modul laporan. | Sesuai |
| 6   | Pengendalian akses admin            | Akses halaman administrasi mengikuti mekanisme autentikasi admin.              | Sesuai |

**Catatan temuan dan perbaikan:**

- Route laporan dan navigasi menu telah terintegrasi dengan Controller yang sesuai.
- Menu Dasbor Analitik dan Laporan dapat diakses.
- Menu dan fitur sebelumnya tetap dipertahankan.
- Tidak ditemukan kendala selama pemeriksaan.

Status Pemeriksaan E.3: Sesuai

### F.3. Hasil Pengujian

Pengujian dilakukan melalui halaman Laporan Sewa dan halaman keluaran cetak.

| No. | Skenario | Hasil Aktual | Status |
|---|---|---|---|
| 1 | Tombol Cetak Laporan | Berhasil membuka halaman keluaran cetak pada tab baru. | Berhasil |
| 2 | Penerusan parameter periode | Tanggal mulai dan tanggal selesai diteruskan sesuai filter laporan. | Berhasil |
| 3 | Kesesuaian rekapitulasi | Total pembayaran sewa valid, total denda, dan jumlah transaksi ditampilkan sesuai data laporan. | Berhasil |
| 4 | Kesesuaian rincian transaksi | Rincian transaksi ditampilkan sesuai periode yang dipilih. | Berhasil |
| 5 | Penanganan data kosong | Pesan informasi ditampilkan ketika tidak terdapat transaksi pada periode yang dipilih. | Berhasil |
| 6 | Tampilan pratinjau cetak | Tampilan keluaran cetak berhasil ditampilkan dengan tata letak dan garis tabel yang rapi. | Berhasil |
| 7 | Penyimpanan PDF | Laporan berhasil disimpan dalam format PDF melalui fasilitas pencetakan browser. | Berhasil |
| 8 | Pengendalian akses route cetak | Route cetak mengikuti pengendalian akses admin. | Berhasil |

Temuan atau perbaikan:

Perapian garis tabel dilakukan melalui CSS dengan mengatur border, padding, dan posisi isi sel. Seluruh skenario pengujian berhasil dan tidak ditemukan kendala.

### F.4. Kesimpulan

View laporan dan keluaran cetak telah berhasil menyajikan data berdasarkan periode yang dipilih dengan rekapitulasi dan rincian transaksi yang konsisten. Seluruh skenario pengujian berhasil dilakukan.

## Penguatan Arsitektur MVC
## G. Pemahaman Arsitektur Homemade MVC

### G.1. Alur Pemrosesan Aplikasi

Alur pemrosesan permintaan aplikasi dimulai ketika pengguna mengakses URL melalui browser.

1. **Front Controller (`index.php`)** menerima seluruh permintaan yang masuk ke aplikasi.
2. **Router (`application/config/routes.php`)** menentukan controller dan method berdasarkan route yang diakses.
3. **Controller** menerima permintaan, melakukan pemeriksaan akses dan metode HTTP, serta mengatur proses aplikasi.
4. **Model** menjalankan proses pengambilan, pengolahan, dan penyimpanan data menggunakan query basis data.
5. **Basis Data MySQL** menyimpan data transaksi, penyewa, kendaraan, pembayaran, pengembalian, dan denda.
6. **View** menampilkan hasil pemrosesan data kepada pengguna melalui halaman aplikasi.

Pada fitur P15, alur tersebut diterapkan pada proses penampilan laporan transaksi dan keluaran cetak laporan.

### G.2. Pemisahan Tanggung Jawab

Pemisahan tanggung jawab komponen Homemade MVC berdasarkan implementasi aplikasi:

1. **Front Controller**  
   Berkas `index.php` menjadi pintu masuk utama aplikasi, memuat konfigurasi, helper, dan komponen inti sebelum permintaan diproses.

2. **Router**  
   Berkas `application/config/routes.php` mengatur pemetaan URL ke controller dan method yang sesuai.

3. **Controller**  
   Bertanggung jawab menangani permintaan pengguna, melakukan validasi dan pemeriksaan akses, memanggil model, serta menentukan view yang ditampilkan.

4. **Model**  
   Bertanggung jawab mengelola proses pengolahan data dan komunikasi dengan basis data menggunakan query MySQLi.

5. **View**  
   Bertanggung jawab menampilkan data dan antarmuka aplikasi. Pada P15, view digunakan untuk menampilkan laporan transaksi dan keluaran cetak laporan.

### G.3. Pemetaan Homemade MVC dengan Framework Web

Pemetaan komponen Homemade MVC dengan CodeIgniter 3 secara konseptual:

| Komponen Homemade MVC | Padanan CodeIgniter 3 | Fungsi |
|---|---|---|
| `index.php` | `index.php` | Titik masuk aplikasi |
| Router (`routes.php`) | `application/config/routes.php` | Mengatur pemetaan URL |
| Controller | `application/controllers/` | Menangani permintaan aplikasi |
| Model | `application/models/` | Mengelola data dan basis data |
| View | `application/views/` | Menampilkan antarmuka aplikasi |
| Konfigurasi aplikasi | `application/config/` | Mengatur konfigurasi aplikasi |

Pemetaan tersebut menunjukkan bahwa Homemade MVC memiliki konsep dasar yang serupa dengan CodeIgniter 3, meskipun implementasi dan fasilitas internalnya berbeda.

### G.4. Kesimpulan

Melalui pengembangan P15, pemahaman mengenai arsitektur Homemade MVC semakin diperkuat, terutama mengenai alur pemrosesan permintaan dan pemisahan tanggung jawab antara Front Controller, Router, Controller, Model, dan View.

Pemahaman tersebut menjadi dasar untuk mempelajari framework web seperti CodeIgniter 3 karena memiliki konsep arsitektur MVC yang serupa, tetapi menyediakan struktur dan fasilitas pengembangan yang lebih terorganisasi.