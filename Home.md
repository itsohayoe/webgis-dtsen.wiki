# WebGIS DTSEN

## 1. Gambaran Umum

WebGIS DTSEN merupakan aplikasi berbasis web untuk menyajikan hasil pengolahan data sosial ekonomi keluarga dalam bentuk ringkasan statistik, visualisasi spasial, dan informasi rekomendasi program bantuan. Sistem dikembangkan untuk membantu pengguna meninjau profil deprivasi multidimensi keluarga serta memahami persebaran hasil rekomendasi berdasarkan data yang tersedia.

Fitur utama aplikasi meliputi Beranda, Peta Konsentrasi, Peta Rekomendasi, dan Tabel Rekomendasi. Setiap fitur memiliki fungsi berbeda, mulai dari menyajikan ringkasan hasil pengolahan hingga membantu penelusuran informasi pada tingkat wilayah dan keluarga.

## 2. Akses Aplikasi

### 2.1 WebGIS Nasional

URL: https://webgis-dtsen-nasional.vercel.app/

Aplikasi ini digunakan untuk menyajikan hasil pengolahan pada cakupan nasional sesuai data yang tersedia pada lingkungan nasional.

### 2.2 WebGIS Provinsi (Demo)

URL: https://webgis-dtsen-provinsi.vercel.app/

Aplikasi ini merupakan lingkungan demonstrasi yang menggunakan data lebih lengkap pada dua provinsi terpilih. Lingkungan demo membantu pengguna mengamati hasil pengolahan dan pola spasial secara lebih terperinci, termasuk membandingkan konsentrasi antardaerah yang tercakup dalam data.

Kelengkapan data pada dua provinsi tidak otomatis berarti semua variabel atau seluruh keluarga memiliki data lengkap. Hasil demo hanya menggambarkan cakupan dataset yang digunakan dan tidak dapat langsung dianggap mewakili kondisi nasional.

## 3. Repository Source Code

- Pipeline pengolahan data: https://github.com/itsohayoe/python-dtsen
- Aplikasi WebGIS: https://github.com/itsohayoe/webgis-dtsen

Repository Python berisi proses pengolahan data dan pembentukan rekomendasi bantuan, sedangkan repository WebGIS berisi kode aplikasi untuk menyajikan hasil pengolahan.

## 4. Batasan Penggunaan

Hasil rekomendasi merupakan keluaran sistem berdasarkan indikator dan aturan pemetaan program bantuan yang diterapkan. Hasil tersebut berfungsi sebagai bahan pendukung analisis, bukan keputusan final penetapan penerima bantuan.

Perbedaan cakupan dan kelengkapan data antara lingkungan nasional dan demo provinsi perlu diperhatikan ketika membaca statistik, jumlah rekomendasi, maupun pola pada peta. Pengguna tidak boleh membandingkan hasil kedua lingkungan seolah-olah keduanya menggunakan dataset yang identik.

## 5. Dokumentasi Teknis

Wiki ini mendokumentasikan arsitektur aplikasi, panduan penggunaan, fungsi fitur, struktur data dan API, instalasi, konfigurasi, deployment, serta pemeliharaan sistem. Dokumentasi disiapkan untuk membantu tim memahami implementasi yang tersedia dan mengadaptasi sistem ke lingkungan kerja yang berbeda.