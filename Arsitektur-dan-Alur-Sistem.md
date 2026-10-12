## 1. Gambaran Arsitektur

Sistem rekomendasi bantuan DTSEN terdiri atas pipeline pengolahan data dan aplikasi WebGIS. Pipeline Python bertanggung jawab membentuk fitur, indikator deprivasi, dan rekomendasi program bantuan, sedangkan WebGIS digunakan untuk menyajikan hasil pengolahan melalui antarmuka peta, tabel, dan ringkasan statistik.

Aplikasi WebGIS menggunakan frontend Vue.js dan backend Kotlin dengan framework Ktor. Frontend menangani interaksi pengguna, sedangkan backend menyediakan layanan data yang diperlukan oleh aplikasi.

## 2. Komponen Sistem

### 2.1 Pipeline Python

Pipeline Python menjalankan proses pengolahan data DTSEN, mulai dari pemuatan data hingga pembentukan hasil rekomendasi. Aturan pengolahan dan pemetaan bantuan menggunakan konfigurasi yang disiapkan dalam repository.

Repository: https://github.com/itsohayoe/python-dtsen

### 2.2 Frontend WebGIS

Frontend dikembangkan menggunakan Vue.js. Komponen ini menyediakan halaman Beranda, Peta Konsentrasi, Peta Rekomendasi, dan Tabel Rekomendasi serta menangani interaksi seperti pencarian dan penggunaan filter.

### 2.3 Backend WebGIS

Backend menggunakan Kotlin dan Ktor untuk menangani permintaan dari frontend serta mengambil dan menyajikan data sesuai implementasi aplikasi.

### 2.4 Basis Data

Basis data menyimpan data yang dibutuhkan oleh backend, termasuk hasil pengolahan yang digunakan untuk menyajikan statistik dan rekomendasi. Struktur tabel dan hubungan antartabel dijelaskan lebih lanjut pada halaman Struktur Data dan API.

## 3. Alur Data

Secara umum, alur pengolahan dan penyajian data terdiri atas tahapan berikut:

1. Data keluarga dan anggota keluarga disiapkan sebagai sumber pengolahan.
2. Pipeline Python membersihkan data dan membentuk fitur pada tingkat keluarga.
3. Pipeline membentuk indikator deprivasi berdasarkan konfigurasi aturan.
4. Mesin rekomendasi memetakan indikator ke program bantuan dan menghitung skor sesuai aturan.
5. Hasil pengolahan disimpan pada tabel keluaran yang digunakan sistem.
6. Backend menyediakan data yang diperlukan oleh frontend.
7. Frontend menampilkan hasil dalam bentuk statistik, peta, dan tabel.

Urutan operasional, nama skrip, dan hubungan tabel secara terperinci perlu disesuaikan dengan implementasi aktual.

## 4. Lingkungan Aplikasi

WebGIS Nasional menyajikan hasil pada cakupan nasional sesuai dataset yang tersedia. WebGIS Provinsi merupakan lingkungan demo yang menggunakan data lebih lengkap pada dua provinsi terpilih.

Perbedaan dataset dapat memengaruhi jumlah data, statistik, rekomendasi, dan visualisasi spasial. Karena itu, konfigurasi dan sumber data setiap lingkungan harus diperiksa secara terpisah.

## 5. Hal yang Perlu Diperhatikan saat Adaptasi

Tim yang akan mengadaptasi sistem perlu memeriksa konfigurasi koneksi basis data, alamat API, struktur tabel, aturan pemetaan program, dan sumber data spasial. Perubahan pada salah satu komponen perlu disertai pengujian terhadap komponen lain yang bergantung pada data tersebut.

Dokumentasi ini menjelaskan arsitektur konseptual. Diagram arsitektur final sebaiknya dibuat setelah hubungan layanan, basis data, dan deployment kedua lingkungan dikonfirmasi dari konfigurasi yang aktif.