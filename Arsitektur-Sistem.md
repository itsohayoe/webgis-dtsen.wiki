# Arsitektur Sistem

## 1. Gambaran Arsitektur

WebGIS DTSEN dikembangkan sebagai aplikasi berbasis web yang menghubungkan proses pengolahan data, penyimpanan hasil pengolahan, dan penyajian informasi melalui antarmuka peta serta tabel. Sistem terdiri atas pipeline pengolahan data berbasis Python dan aplikasi WebGIS yang menggunakan frontend Vue.js serta backend Kotlin dengan Ktor.

Pipeline Python bertanggung jawab mengolah data DTSEN, membentuk fitur dan indikator deprivasi, serta menghasilkan rekomendasi program bantuan berdasarkan aturan dan konfigurasi yang ditetapkan. Aplikasi WebGIS digunakan untuk menyajikan hasil pengolahan tersebut agar pengguna dapat meninjau ringkasan statistik, pola konsentrasi wilayah, dan informasi rekomendasi bantuan melalui antarmuka yang tersedia.

## 2. Komponen Sistem

### 2.1 Pipeline Pengolahan Data

Pipeline pengolahan data dikembangkan menggunakan Python. Komponen ini mencakup pemuatan data, pembersihan data, pembentukan fitur, agregasi informasi anggota keluarga ke tingkat keluarga, perhitungan indikator deprivasi, serta pembentukan rekomendasi program bantuan.

Aturan pembentukan indikator dan pemetaan rekomendasi disimpan dalam konfigurasi agar dapat disesuaikan ketika terdapat perubahan aturan atau metadata. Nilai yang tidak tersedia tetap perlu ditangani sesuai aturan pengolahan, bukan otomatis dianggap sebagai nilai nol.

Source code: https://github.com/itsohayoe/python-dtsen

### 2.2 Aplikasi WebGIS

Aplikasi WebGIS terdiri atas frontend dan backend. Frontend menggunakan Vue.js untuk menyediakan antarmuka pengguna, termasuk halaman ringkasan, peta konsentrasi, peta rekomendasi, dan tabel rekomendasi.

Backend menggunakan Kotlin dengan Ktor untuk menangani permintaan dari frontend dan menyediakan data yang dibutuhkan oleh fitur aplikasi. Pemisahan frontend dan backend membantu menjaga agar penyajian informasi dan pengelolaan permintaan data memiliki tanggung jawab yang terstruktur.

Source code: https://github.com/itsohayoe/webgis-dtsen

### 2.3 Basis Data

Basis data menyimpan data dan hasil pengolahan yang dibutuhkan oleh sistem. Pipeline pengolahan dan backend WebGIS menggunakan basis data sesuai konfigurasi lingkungan masing-masing.

Detail struktur tabel, hubungan antartabel, serta konfigurasi koneksi akan dijelaskan pada halaman Wiki **Database dan Konfigurasi**.

## 3. Alur Kerja Sistem

Secara umum, alur kerja sistem terdiri atas tahapan berikut:

1. Data DTSEN dimuat dari sumber data yang telah disiapkan.
2. Pipeline Python membersihkan data dan membentuk fitur pada tingkat keluarga.
3. Sistem menghitung indikator deprivasi berdasarkan aturan yang dikonfigurasi.
4. Mesin rekomendasi memetakan profil deprivasi ke program bantuan yang relevan.
5. Hasil pengolahan disimpan pada basis data yang digunakan oleh aplikasi.
6. Backend menyediakan data yang diperlukan oleh frontend WebGIS.
7. Pengguna mengakses ringkasan statistik, visualisasi spasial, dan informasi rekomendasi melalui aplikasi.

## 4. Lingkungan Aplikasi

Sistem memiliki dua lingkungan WebGIS yang ditujukan untuk kebutuhan berbeda:

- **WebGIS Nasional:** https://webgis-dtsen-nasional.vercel.app/
- **WebGIS Provinsi (Demo):** https://webgis-dtsen-provinsi.vercel.app/

WebGIS Nasional digunakan untuk menyajikan hasil pengolahan pada cakupan nasional, sedangkan WebGIS Provinsi digunakan untuk demonstrasi dengan data lebih lengkap pada dua provinsi terpilih. Perbedaan cakupan dan kelengkapan data perlu diperhatikan saat menafsirkan statistik maupun hasil visualisasi dari kedua aplikasi.

## 5. Catatan Pemeliharaan

Perubahan pada struktur data, metadata, aturan indikator, atau pemetaan program bantuan perlu disertai pemeriksaan terhadap pipeline dan hasil rekomendasi. Perubahan pada backend atau frontend juga perlu diuji agar tidak mengganggu penyajian data pada WebGIS.

Informasi lebih terperinci mengenai eksekusi pipeline, konfigurasi basis data, dan proses deployment akan dijelaskan pada halaman dokumentasi terkait.