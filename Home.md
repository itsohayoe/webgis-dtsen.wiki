# Dokumentasi WebGIS DTSEN

## 1. Gambaran Umum

WebGIS DTSEN merupakan aplikasi visualisasi dan eksplorasi data untuk mendukung analisis konsentrasi wilayah serta rekomendasi program bantuan berdasarkan profil deprivasi multidimensi keluarga. Sistem dikembangkan menggunakan frontend Vue.js dan backend Kotlin dengan basis data PostgreSQL.

## 2. Akses Aplikasi

- **WebGIS Nasional:** https://webgis-dtsen-nasional.vercel.app/
- **WebGIS Provinsi:** https://webgis-dtsen-provinsi.vercel.app/

Aplikasi nasional dan aplikasi provinsi merupakan deployment dengan cakupan dataset berbeda. Pengguna perlu memperhatikan cakupan data pada masing-masing aplikasi saat melakukan eksplorasi hasil.

## 3. Source Code

- **Repository Python:** https://github.com/itsohayoe/python-dtsen
- **Repository WebGIS:** https://github.com/itsohayoe/webgis-dtsen

Repository Python berisi komponen pengolahan data, pembentukan indikator deprivasi, dan mesin rekomendasi bantuan. Repository WebGIS berisi kode backend untuk penyediaan layanan data serta frontend untuk visualisasi dan interaksi pengguna.

## 4. Fitur Utama

- **Beranda:** menyajikan ringkasan informasi dan statistik sistem.
- **Peta Konsentrasi:** menampilkan konsentrasi wilayah berdasarkan hasil analisis yang diterapkan.
- **Peta Rekomendasi:** menyediakan visualisasi wilayah dan informasi rekomendasi bantuan.
- **Tabel Rekomendasi:** menyajikan hasil rekomendasi dalam bentuk tabel untuk mendukung penelusuran informasi.

## 5. Teknologi

- Frontend: Vue.js dan Vite.
- Backend: Kotlin dan Ktor.
- Basis data: PostgreSQL.
- Deployment frontend: Vercel.

## 6. Dokumentasi Lanjutan

Halaman Wiki ini menjadi titik awal dokumentasi teknis WebGIS DTSEN. Informasi tentang arsitektur, konfigurasi lingkungan, struktur database, penggunaan aplikasi, serta panduan deployment akan dijelaskan pada halaman dokumentasi terkait.

## 7. Catatan

Konfigurasi koneksi database dan kredensial harus disediakan melalui environment variables. Jangan memasukkan password, token, atau data individu yang bersifat sensitif ke dalam dokumentasi publik.