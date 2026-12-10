# pertemuan-13
# P13 - Denda Keterlambatan dan Riwayat Transaksi dengan MVC 
 
## A. Dokumentasi Persiapan Baseline P12 
 
### A.1. Workspace dan Artefak P12 
 
Artefak P12 telah disalin ke workspace `dpwl-nim\` sebagai dasar pengembangan P13. Pengembangan 
dilakukan secara kumulatif dengan mempertahankan struktur aplikasi dan fitur dari pertemuan 
sebelumnya. 
 
### A.2. Struktur Aplikasi dan Basis Data 
 
Struktur aplikasi homemade MVC dan konfigurasi basis data MySQL telah diperiksa. Tabel yang 
digunakan dalam proses denda dan riwayat transaksi meliputi `t_sewa`, `t_pilih`, `t_mobil`, 
`t_bayar`, `t_penyewa`, `t_kembali`, dan `t_denda`. 
 
Hasil pemeriksaan konfigurasi dan koneksi basis data:
- Status pemeriksaan: Berhasil, konfigurasi dan koneksi basis data berjalan dengan baik.
- Temuan: Tidak ditemukan kendala pada struktur aplikasi maupun konfigurasi basis data.
- Perbaikan: Tidak diperlukan perbaikan karena seluruh pemeriksaan berjalan normal. 

### A.3. Pemeriksaan Fitur Pengembalian P12 
Fitur pengembalian kendaraan P12 diperiksa melalui aplikasi. Pemeriksaan mencakup daftar transaksi, 
detail pengembalian, informasi penyewa dan kendaraan, pembayaran pelunasan, pencatatan waktu aktual, 
kondisi pengembalian, serta pencegahan pemrosesan pengembalian berulang. 
Hasil pemeriksaan:
- Status pengujian: Berhasil, fitur pengembalian kendaraan berjalan dengan baik.
- Temuan: Tidak ditemukan kendala pada proses pengembalian kendaraan.
- Perbaikan: Tidak diperlukan perbaikan karena seluruh fitur berjalan sesuai fungsinya.
Data pengembalian pada tabel `t_kembali` digunakan sebagai salah satu sumber data dalam pengembangan 
fitur denda P13. 