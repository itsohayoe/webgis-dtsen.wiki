# WebGIS DTSEN

## 1. Gambaran Umum

WebGIS DTSEN merupakan aplikasi berbasis web yang dikembangkan untuk menyajikan hasil pengolahan data DTSEN dalam bentuk visualisasi spasial dan informasi rekomendasi bantuan sosial. Sistem ini membantu pengguna memahami persebaran keluarga berdasarkan profil deprivasi multidimensi, melihat konsentrasi wilayah dengan karakteristik tertentu, serta menelusuri rekomendasi program bantuan berdasarkan kondisi keluarga.

Sistem menyediakan beberapa fitur utama, meliputi **Beranda**, **Peta Konsentrasi**, **Peta Rekomendasi**, dan **Tabel Rekomendasi**. Beranda menyajikan ringkasan statistik hasil pengolahan data, Peta Konsentrasi membantu pengguna mengamati pola konsentrasi secara spasial, sedangkan Peta Rekomendasi dan Tabel Rekomendasi digunakan untuk menelusuri informasi rekomendasi bantuan pada tingkat wilayah maupun keluarga sesuai fitur yang tersedia.

## 2. Akses Aplikasi

Sistem tersedia dalam dua lingkungan aplikasi yang memiliki tujuan penggunaan berbeda.

### 2.1 WebGIS Nasional

**URL:** https://webgis-dtsen-nasional.vercel.app/

WebGIS Nasional merupakan aplikasi yang ditujukan untuk menyajikan hasil pengolahan data pada cakupan nasional. Aplikasi ini digunakan untuk melihat ringkasan hasil pengolahan, persebaran konsentrasi wilayah, serta informasi rekomendasi bantuan berdasarkan data yang tersedia pada lingkungan nasional.

### 2.2 WebGIS Provinsi (Demo)

**URL:** https://webgis-dtsen-provinsi.vercel.app/

WebGIS Provinsi merupakan lingkungan demonstrasi yang menggunakan data lebih lengkap pada dua provinsi terpilih. Lingkungan ini disiapkan agar pengguna dapat mengamati hasil pengolahan secara lebih terperinci dan memahami hubungan antara kondisi keluarga, rekomendasi bantuan, serta pola konsentrasi pada peta.

Cakupan dua provinsi memungkinkan demonstrasi dilakukan dengan data yang lebih lengkap pada wilayah yang dicakup, sehingga hasil visualisasi dan perbandingan antarkawasan dapat diamati secara lebih jelas. Sebagai contoh, Peta Konsentrasi dapat digunakan untuk membandingkan pola konsentrasi antardaerah dalam cakupan data demo. Hasil pengamatan pada aplikasi ini tetap terbatas pada dua provinsi yang disertakan dan tidak dapat langsung dianggap mewakili kondisi seluruh Indonesia.

**Catatan cakupan:** WebGIS Nasional dan WebGIS Provinsi memiliki cakupan serta kelengkapan data yang berbeda. Oleh karena itu, angka statistik, jumlah rekomendasi, dan pola spasial dari kedua aplikasi tidak boleh dibandingkan secara langsung tanpa mempertimbangkan perbedaan data yang digunakan.

## 3. Repository Source Code

Source code sistem dipisahkan menjadi dua repository berdasarkan tanggung jawab pengolahan data dan penyajian aplikasi.

- **Pipeline Python DTSEN:** https://github.com/itsohayoe/python-dtsen  
  Berisi proses pengolahan data, pembentukan fitur dan indikator deprivasi, serta perhitungan rekomendasi bantuan berdasarkan konfigurasi dan aturan yang ditetapkan.

- **WebGIS DTSEN:** https://github.com/itsohayoe/webgis-dtsen  
  Berisi aplikasi WebGIS, termasuk frontend untuk visualisasi dan backend untuk menyediakan data kepada aplikasi.

## 4. Batasan Penggunaan dan Interpretasi

1. Hasil rekomendasi merupakan keluaran sistem berdasarkan indikator deprivasi dan aturan pemetaan program bantuan yang diterapkan. Hasil tersebut berfungsi sebagai bahan pendukung analisis, bukan keputusan final penetapan penerima bantuan.
2. Sistem berfokus pada pemetaan profil deprivasi keluarga ke program bantuan yang relevan, bukan untuk menggantikan mekanisme penentuan prioritas atau penetapan penerima bantuan oleh instansi berwenang.
3. Kelengkapan hasil analisis bergantung pada ketersediaan data dan nilai indikator. Nilai yang tidak tersedia perlu dibedakan dari kondisi yang secara eksplisit menunjukkan tidak terpenuhinya suatu indikator.
4. Visualisasi spasial dan statistik hanya menggambarkan data yang tersedia pada masing-masing lingkungan aplikasi. Pengguna perlu memperhatikan cakupan wilayah, kelengkapan data, serta tingkat agregasi sebelum menarik kesimpulan.
5. WebGIS Provinsi digunakan untuk demonstrasi dengan cakupan dua provinsi. Hasil demonstrasi tidak boleh digeneralisasi menjadi gambaran nasional tanpa pengujian dan data yang mendukung.

## 5. Dokumentasi Teknis

Wiki ini menjadi pusat dokumentasi teknis untuk membantu proses penggunaan, pengembangan, dan pemeliharaan sistem. Dokumentasi selanjutnya mencakup:

- Arsitektur sistem dan hubungan antarkomponen.
- Alur pengolahan data DTSEN.
- Pembentukan indikator deprivasi dan logika rekomendasi bantuan.
- Struktur basis data dan konfigurasi sistem.
- Panduan instalasi, deployment, dan penggunaan aplikasi.
- Pemeliharaan sistem serta hal-hal yang perlu diperhatikan saat memperbarui data atau konfigurasi.