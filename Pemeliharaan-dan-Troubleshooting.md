## 1. Tujuan

Halaman ini menjadi panduan awal untuk memeriksa masalah dan memelihara WebGIS DTSEN setelah aplikasi dijalankan atau diadaptasi ke lingkungan baru. Pemeriksaan dilakukan dengan menelusuri frontend, backend, basis data, dan konfigurasi layanan secara bertahap.

## 2. Data Tidak Muncul

Jika statistik, peta, atau tabel tidak menampilkan data, periksa apakah permintaan API berhasil, backend dapat mengakses basis data, dan tabel sumber berisi data yang sesuai.

Periksa pula filter yang sedang aktif dan cakupan dataset pada lingkungan aplikasi. Hasil kosong tidak selalu berarti terjadi kerusakan; kondisi tersebut dapat muncul karena tidak ada data yang sesuai dengan filter.

## 3. API Gagal Diakses

Periksa alamat backend yang dikonfigurasi pada frontend, status layanan backend, log aplikasi, serta konfigurasi jaringan yang relevan. Jika permintaan gagal, periksa status HTTP dan isi respons untuk membantu menemukan sumber masalah.

## 4. Koneksi Basis Data Gagal

Pastikan `DB_URL`, `DB_USER`, dan `DB_PASSWORD` tersedia serta sesuai dengan lingkungan tujuan. Periksa akses jaringan, status basis data, dan kesesuaian skema yang diharapkan backend.

Jangan mencatat atau membagikan kata sandi ketika melaporkan masalah koneksi.

## 5. Peta Tidak Tampil dengan Benar

Periksa permintaan data peta, format respons, kode wilayah, dan ketersediaan berkas spasial yang dibutuhkan. Jika data peta dimuat dari berkas statis, pastikan berkas tersebut tersedia pada lokasi yang diharapkan oleh aplikasi.

Perubahan struktur wilayah atau kode administrasi harus diuji agar tidak menyebabkan ketidaksesuaian antara data atribut dan geometri.

## 6. Filter atau Pencarian Tidak Sesuai

Periksa nilai parameter yang dikirim frontend, pemrosesan filter pada backend, dan hasil query basis data. Pastikan tipe data serta nama kolom sesuai dengan skema yang digunakan.

Setelah memperbaiki masalah, uji kembali filter secara terpisah dan kombinasikan beberapa filter untuk memastikan hasil tetap konsisten.

## 7. Pembaruan Sistem

Setiap perubahan pada source code, struktur basis data, endpoint, atau konfigurasi perlu diikuti pengujian terhadap fitur yang terdampak. Simpan catatan perubahan agar tim dapat menelusuri alasan dan dampak pembaruan.

## 8. Pemeriksaan Sebelum Serah Terima

Sebelum sistem diserahkan, pastikan source code tersedia, konfigurasi yang diperlukan telah didokumentasikan, kredensial disimpan dengan aman, aplikasi dapat diakses, dan fitur utama telah diuji.

Dokumentasikan pula masalah yang belum diselesaikan, batasan data, serta prosedur pemulihan yang benar-benar telah diuji pada lingkungan terkait.