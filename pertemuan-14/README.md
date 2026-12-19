# pertemuan-14
### **A. Validasi Baseline P13**

| Komponen                    | Hasil Pemeriksaan                                                                               | Status            |
| --------------------------- | ----------------------------------------------------------------------------------------------- | ----------------- |
| Sumber artefak P13          | Artefak proyek P13 tersedia dan digunakan sebagai dasar pengembangan P14.                       | Tidak Ada Kendala |
| Workspace dan konfigurasi   | Workspace, konfigurasi aplikasi, dan pengaturan proyek telah sesuai.                            | Tidak Ada Kendala |
| Struktur aplikasi dan MVC   | Struktur folder model, controller, dan view tersusun dengan baik sesuai pola MVC.               | Tidak Ada Kendala |
| Koneksi basis data          | Koneksi aplikasi ke basis data MySQL berhasil.                                                  | Tidak Ada Kendala |
| Tabel dan relasi basis data | Seluruh tabel dan relasi basis data yang dibutuhkan tersedia dan sesuai.                        | Tidak Ada Kendala |
| Fitur P1–P13                | Seluruh fitur dari tahap P1 sampai P13 tersedia dan dapat digunakan sebagai dasar pengembangan. | Tidak Ada Kendala |

**Temuan dan perbaikan:**

- Tidak ditemukan kendala pada baseline P13.
- Struktur aplikasi dan konfigurasi sudah sesuai.
- Koneksi dan struktur basis data siap digunakan.
- Fitur P1–P13 dapat dilanjutkan ke tahap pengembangan berikutnya.

**Status Baseline P13:** Siap Digunakan

**Catatan:** Proyek P13 telah memenuhi kebutuhan baseline untuk melanjutkan pengembangan P14, yaitu Dasbor Analitik dan Laporan Transaksi Berbasis MVC.

## B. Analisis Kebutuhan Dasbor Analitik dan Laporan Transaksi 
### B.1. Kebutuhan Dasbor 
Dasbor menyajikan enam indikator utama: 
1. Total transaksi penyewaan. 
2. Total kendaraan yang disewa. 
3. Total pembayaran terverifikasi. 
4. Total nominal pembayaran terverifikasi. 
5. Total transaksi selesai. 
6. Total denda tercatat. 
Visualisasi menggunakan **Doughnut Chart** untuk menampilkan jumlah transaksi berdasarkan status. 
### B.2. Kebutuhan Pengolahan Data 
Berikut isian README bagian B dengan keterangan **tidak ada kendala dan siap digunakan**, sesuai pengembangan P14.

### **B. Analisis Kebutuhan Dasbor dan Laporan**

Pengolahan data menggunakan tabel transaksi, penyewa, kendaraan, pembayaran, pengembalian, dan denda sesuai relasi basis data aplikasi.

Dasar periode disesuaikan dengan jenis informasi:

- Transaksi dan kendaraan: `t_sewa.tgl_mulai`.
- Transaksi selesai dan denda: `t_kembali.tgl_wkt_blk`.
- Pembayaran: `t_bayar.tgl_wkt_byr`.

Pengolahan menggunakan JOIN, prepared statement, dan fungsi agregasi dengan memperhatikan kemungkinan penggandaan hasil akibat relasi antartabel.

### **B.3. Kebutuhan Laporan**

Laporan menyajikan informasi transaksi, penyewa, kendaraan, status transaksi, pembayaran, dan denda sesuai ketersediaan data.

Penyaringan dilakukan berdasarkan periode yang dipilih. Hasil rincian dan rekapitulasi disesuaikan dengan data sumber sehingga informasi yang ditampilkan konsisten.

**Hasil pemeriksaan:**

- Kebutuhan informasi laporan telah ditentukan.
- Data yang diperlukan tersedia pada tabel basis data.
- Filter periode dan penyajian rekapitulasi dapat digunakan sesuai kebutuhan.

**Status:** Tidak Ada Kendala.

### **B.4. Pembagian Tanggung Jawab MVC**

- **Model:** Mengambil dan mengolah data dasbor serta laporan.
- **Controller:** Mengendalikan akses, memvalidasi parameter, dan menyiapkan data untuk View.
- **View:** Menyajikan indikator, grafik donat, filter periode, dan laporan transaksi.

**Hasil pemeriksaan:** Pembagian tanggung jawab Model, Controller, dan View telah ditentukan sesuai pola MVC.

**Status:** Tidak Ada Kendala.

### **B.5. Catatan Analisis**

- **Temuan atau keputusan khusus:** Tidak ditemukan kendala dalam analisis kebutuhan dasbor dan laporan transaksi.
- **Hal yang perlu diperhatikan saat implementasi:** Pengolahan data harus memperhatikan relasi antartabel agar tidak terjadi penggandaan data pada hasil rekapitulasi. Filter periode harus diterapkan sesuai jenis informasi yang ditampilkan.

**Status Analisis:** Selesai

**Kesimpulan:** Analisis kebutuhan Dasbor Analitik dan Laporan Transaksi telah selesai. Seluruh kebutuhan dan pembagian tanggung jawab MVC siap digunakan sebagai dasar implementasi P14.

## C. Implementasi Model Dasbor Analitik dan Laporan Transaksi 
 
### C.1. Implementasi Model Dasbor 
 
Model Dasbor diimplementasikan pada `application/models/Dasbor_model.php` menggunakan PHP dan MySQLi 
prepared statement. 
 
Model ini menyediakan method untuk: 
 - `getRingkasan()` mengambil enam indikator dasbor berdasarkan periode dan kriteria pada kueri. - `getTransaksiPerStatus()` menghitung transaksi berdasarkan status penyewaan. - `getTransaksiPerPeriode()` mengelompokkan transaksi berdasarkan bulan tanggal mulai sewa. - `getPembayaranPerPeriode()` mengelompokkan pembayaran valid berdasarkan bulan waktu pembayaran. - `getLaporanTransaksi()` mengambil laporan transaksi beserta jumlah kendaraan, total pembayaran 
valid, dan total denda. 
 
Method `ambilSatuBaris()` dan `ambilSemuaBaris()` digunakan untuk menjalankan prepared statement dan 
mengembalikan hasil kueri dalam bentuk array. 
Pengolahan data menggunakan subquery dan fungsi agregasi. Pada laporan transaksi, agregasi 
kendaraan, pembayaran, dan denda dilakukan secara terpisah agar relasi one-to-many tidak 
menggandakan nilai agregat per transaksi. 
 
Periode transaksi, kendaraan, transaksi selesai, dan denda mengikuti `t_sewa.tgl_mulai`. Periode 
pembayaran mengikuti `t_bayar.tgl_wkt_byr` dengan status pembayaran `valid`. 

### D.1. Pengembangan Controller Admin 
 
Controller Dasbor dikembangkan pada `application/controllers/Admin.php` dengan mengintegrasikan 
`Dasbor_model.php`. 
 
Pengembangan meliputi: 
 - Penerapan autentikasi admin melalui `require_admin_login()`. - Penentuan periode bawaan dari awal bulan sampai tanggal hari ini. - Pengambilan parameter `tanggal_mulai` dan `tanggal_selesai`. - Validasi format dan validitas tanggal serta urutan periode. - Pemanggilan method Model untuk mengambil ringkasan indikator, transaksi berdasarkan status dan 
periode, serta pembayaran berdasarkan periode. - Pengiriman data dan pesan kesalahan ke View `admin/index`. - Pembatasan metode permintaan menggunakan method `wajibMetode()`. 
 
Validasi tanggal dilakukan melalui method `validasiTanggal()` dengan format `YYYY-MM-DD` dan zona 
waktu `Asia/Jakarta`

### D.2. Implementasi Controller Laporan Transaksi 
 
Controller Laporan dibuat pada `application/controllers/Laporan_controller.php` untuk menangani 
halaman laporan transaksi. 
 
Implementasi meliputi: 
 - Integrasi dengan `Dasbor_model.php`. - Penerapan autentikasi admin melalui `require_admin_login()`. - Pembatasan permintaan menggunakan metode HTTP `GET`. - Penentuan periode bawaan dari awal bulan sampai tanggal hari ini. - Pengambilan dan validasi parameter `tanggal_mulai` dan `tanggal_selesai`. - Pemanggilan method `getLaporanTransaksi()` untuk mengambil data laporan. - Penghitungan rekapitulasi pembayaran dan denda dari baris laporan yang sama. - Pengiriman data laporan, filter, rekapitulasi, dan pesan kesalahan ke View `admin/laporan_sewa`. - Penanganan kesalahan pengambilan data dari Model. 
 
Validasi periode memastikan tanggal menggunakan format `YYYY-MM-DD`, merupakan tanggal kalender yang 
valid, dan tanggal mulai tidak melebihi tanggal selesai. 

### E.1. Penambahan Route Laporan Transaksi 
 
Route laporan transaksi ditambahkan pada `application/config/routes.php` dengan pemetaan: 
 - URL: `admin/laporan/sewa` - Controller: `Laporan_controller` - Method: `sewa()` 
 
Route tersebut digunakan untuk mengakses halaman laporan transaksi melalui Controller Laporan. Route 
yang telah tersedia dari P1–P13 tetap dipertahankan.

### E.2. Penambahan Menu Laporan Transaksi 
 
Navigasi admin dikembangkan pada `application/views/templates/sidebar.php`. 
 
Perubahan meliputi: 
 - Mengubah label Dashboard menjadi Dasbor Analitik. - Menambahkan menu Laporan dengan submenu Laporan Sewa. - Menghubungkan submenu dengan route `admin/laporan/sewa`. - Menampilkan penanda aktif pada menu sesuai route yang sedang dibuka. - Mempertahankan menu administrasi yang telah tersedia pada P1–P13. 
 
Navigasi menggunakan struktur menu AdminLTE 2.4.18 dan URL yang dibentuk melalui `site_url()`.

### E.3. Pemeriksaan Route dan Navigasi 
 
Pemeriksaan dilakukan untuk memastikan route laporan telah diarahkan ke Controller yang sesuai dan 
navigasi P14 telah terintegrasi dengan struktur menu aplikasi. 
 
Aspek pemeriksaan meliputi: 
 
1. Route `admin/laporan/sewa` diarahkan ke `Laporan_controller/sewa`. 
2. Pemanggilan URL laporan mencapai proses pada method `sewa()`. 
3. Menu Laporan memiliki tautan menuju route `admin/laporan/sewa`. 
4. Menu Dasbor Analitik memiliki tautan menuju route dashboard. 
5. Route dan menu administrasi P1–P13 tetap dipertahankan. 


### **E.3. Pemeriksaan Route dan Integrasi Menu Laporan**
6. Pengendalian akses admin tetap mengikuti mekanisme autentikasi aplikasi. 
 
Pada tahap ini, pesan View tidak ditemukan dapat diterima apabila menunjukkan bahwa Controller telah 
mencapai proses pemanggilan View laporan. Kondisi tersebut belum menunjukkan bahwa halaman laporan 
berhasil ditampilkan. Pengujian tampilan dilanjutkan setelah View dibuat pada tahap F.

| No. | Aspek Pemeriksaan                   | Hasil Aktual                                                               | Status |
| --- | ----------------------------------- | -------------------------------------------------------------------------- | ------ |
| 1   | Pemetaan route laporan              | Route `admin/laporan/sewa` telah dipetakan sesuai kebutuhan P14.           | Sesuai |
| 2   | Pemanggilan method `sewa()`         | Controller berhasil diarahkan ke method `sewa()`.                          | Sesuai |
| 3   | Tautan menu Laporan                 | Menu Laporan dan submenu Laporan Sewa tersedia pada sidebar admin.         | Sesuai |
| 4   | Tautan menu Dasbor Analitik         | Menu Dasbor Analitik tersedia dan mengarah ke halaman admin.               | Sesuai |
| 5   | Keberlanjutan route dan menu P1–P13 | Route dan menu fitur P1–P13 tetap dipertahankan.                           | Sesuai |
| 6   | Pengendalian akses admin            | Pengendalian akses tetap menggunakan mekanisme autentikasi admin aplikasi. | Sesuai |

**Catatan temuan dan perbaikan:**

- Tidak ditemukan kendala pada pemetaan route dan integrasi menu.
- Tautan Dasbor Analitik dan Laporan Sewa telah disesuaikan.
- Route dan menu P1–P13 tetap dipertahankan.
- Pengendalian akses admin tetap mengikuti mekanisme autentikasi aplikasi.
- Tampilan laporan akan diperiksa lebih lanjut setelah View dibuat pada tahap F.

**Status Pemeriksaan E.3:** Sesuai

**Catatan:** Pemeriksaan integrasi route dan menu telah sesuai. Pengujian tampilan dan isi laporan dilanjutkan pada tahap F setelah View laporan tersedia.

### **F.1. Pengembangan View Dasbor Admin**

View dasbor admin dikembangkan pada `application/views/admin/index.php`.

Hasil implementasi meliputi:

1. Enam indikator utama dasbor.
2. Filter periode berdasarkan tanggal mulai dan tanggal selesai.
3. Informasi periode yang dipilih.
4. Satu grafik Doughnut berdasarkan status transaksi.
5. Keterangan status dan jumlah transaksi.
6. Integrasi Chart.js menggunakan aset lokal AdminLTE 2.4.18.
7. Penanganan kondisi data kosong.

**Catatan temuan dan perbaikan:**

- View dasbor admin telah disesuaikan dengan kebutuhan P14.
- Integrasi template AdminLTE tetap dipertahankan.
- Tidak ditemukan kendala pada penyesuaian struktur View.
- Data indikator dan grafik mengikuti hasil pengolahan dari Model dan Controller.

**Status Implementasi:** Selesai

*Catatan: Gunakan status Selesai apabila kode sudah disimpan dan halaman Dasbor Analitik berhasil diuji.*

### **F.2. Pengembangan View Laporan Transaksi**

View laporan transaksi dibuat pada `application/views/admin/laporan_sewa.php`.

Hasil implementasi meliputi:

1. Filter laporan berdasarkan tanggal mulai dan tanggal selesai.
2. Informasi periode laporan.
3. Rekapitulasi total pembayaran valid dan total denda.
4. Tabel rincian transaksi dan identitas penyewa.
5. Informasi periode sewa, kendaraan, dan status transaksi.
6. Total pembayaran valid dan total denda per transaksi.
7. Penanganan kondisi laporan tanpa data.

**Catatan temuan dan perbaikan:**

- View laporan transaksi berhasil dibuat sesuai kebutuhan P14.
- Struktur tampilan menggunakan template AdminLTE.
- Filter periode dan tabel laporan telah disiapkan.
- Tidak ada kendala pada implementasi View.

**Status Implementasi:** Selesai

*Catatan: Status Selesai digunakan setelah halaman Laporan Sewa berhasil diuji.*

Berikut F.3 yang sudah dilengkapi seluruhnya berdasarkan hasil pengujian yang telah kamu konfirmasi.

### **F.3. Pengujian View Dasbor dan Laporan Sewa**

| No. | Skenario                                        | Hasil Aktual                                                                                                                                | Status   |
| --- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| 1   | Menampilkan dasbor analitik                     | Halaman dasbor analitik berhasil ditampilkan dengan enam indikator ringkasan transaksi.                                                     | Berhasil |
| 2   | Filter periode dasbor                           | Indikator dan grafik berhasil berubah sesuai periode tanggal yang dipilih.                                                                  | Berhasil |
| 3   | Menampilkan grafik transaksi berdasarkan status | Grafik Doughnut berhasil menampilkan data transaksi berdasarkan status beserta keterangannya.                                               | Berhasil |
| 4   | Menampilkan halaman Laporan Sewa                | Halaman Laporan Sewa berhasil dibuka dan menampilkan filter periode, ringkasan, serta tabel laporan.                                        | Berhasil |
| 5   | Filter periode laporan                          | Data laporan berhasil ditampilkan sesuai tanggal mulai dan tanggal selesai yang dipilih.                                                    | Berhasil |
| 6   | Menampilkan ringkasan pembayaran dan denda      | Total pembayaran valid dan total denda berhasil ditampilkan sesuai data transaksi.                                                          | Berhasil |
| 7   | Menampilkan tabel laporan transaksi             | Tabel berhasil menampilkan rincian transaksi, identitas penyewa, periode sewa, jumlah kendaraan, status, pembayaran valid, dan total denda. | Berhasil |
| 8   | Pengujian regresi menu dan fitur P1–P13         | Menu dan fitur sebelumnya tetap dapat diakses dan berjalan tanpa error setelah penambahan modul P14.                                        | Berhasil |

**Catatan pengujian:**

- **Tanggal pengujian:** 19 Desember 2026.
- **Data uji:** Data transaksi penyewaan dengan periode yang memiliki transaksi dan periode tanpa transaksi.
- **Temuan:** Seluruh skenario pengujian dasbor analitik, filter periode, grafik transaksi, Laporan Sewa, ringkasan pembayaran dan denda, tabel laporan, serta pengujian regresi menu dan fitur P1–P13 berjalan sesuai hasil yang diharapkan.
- **Perbaikan:** Tidak ada perbaikan yang diperlukan berdasarkan hasil pengujian.

