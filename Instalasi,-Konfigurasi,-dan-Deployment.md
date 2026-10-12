## 1. Tujuan

Halaman ini menjelaskan komponen yang perlu disiapkan untuk menjalankan dan menerbitkan WebGIS DTSEN. Petunjuk ini menjadi dasar bagi tim yang akan memindahkan aplikasi ke lingkungan pengembangan atau hosting yang dikelola sendiri.

## 2. Komponen yang Dibutuhkan

Sistem WebGIS terdiri atas frontend Vue.js, backend Kotlin dengan Ktor, dan basis data PostgreSQL pada lingkungan deployment yang digunakan. Pipeline Python didokumentasikan secara terpisah pada repository `python-dtsen`.

Versi perangkat lunak, dependensi, dan perintah eksekusi harus mengikuti file konfigurasi proyek yang tersedia dalam repository.

## 3. Menyiapkan Source Code

Source code aplikasi tersedia pada:

https://github.com/itsohayoe/webgis-dtsen

Unduh atau klon repository ke lingkungan pengembangan. Sebelum menjalankan aplikasi, periksa struktur folder, petunjuk pada README, file konfigurasi dependensi, serta konfigurasi frontend dan backend.

## 4. Konfigurasi Backend

Backend memerlukan konfigurasi koneksi basis data dan alamat layanan yang digunakan. Variabel koneksi basis data yang diterapkan pada konfigurasi backend meliputi `DB_URL`, `DB_USER`, dan `DB_PASSWORD`.

Isi setiap variabel dengan nilai lingkungan tujuan melalui pengaturan environment variables. Jangan memasukkan kredensial produksi ke dalam repository atau dokumentasi publik.

## 5. Konfigurasi Frontend

Frontend perlu diarahkan ke alamat backend yang sesuai dengan lingkungan deployment. Periksa file konfigurasi dan penggunaan environment variables pada source code frontend untuk mengetahui cara pengaturan alamat API.

Ketika memindahkan aplikasi, pastikan frontend tidak masih mengarah ke alamat backend lingkungan lama.

## 6. Deployment

Pada lingkungan yang saat ini digunakan, frontend dipublikasikan melalui Vercel, sedangkan backend berjalan pada layanan Railway. URL aplikasi yang tersedia adalah:

- WebGIS Nasional: https://webgis-dtsen-nasional.vercel.app/
- WebGIS Provinsi (Demo): https://webgis-dtsen-provinsi.vercel.app/

URL tersebut merupakan alamat aplikasi yang digunakan saat dokumentasi disusun. Status aktif layanan, konfigurasi proyek hosting, dan sumber data yang terhubung perlu diperiksa sebelum digunakan sebagai acuan deployment baru.

## 7. Adaptasi ke Lingkungan Baru

Sebelum deployment pada lingkungan DTSEN, tim perlu menyiapkan basis data, mengatur environment variables, mengonfigurasi alamat API, serta memastikan data yang diperlukan tersedia. Selanjutnya, lakukan build dan pengujian frontend serta backend berdasarkan petunjuk pada file konfigurasi proyek.

Proses deployment final harus dilengkapi dengan perintah build dan start yang aktual, pengaturan domain, konfigurasi CORS bila diperlukan, serta langkah pengujian setelah aplikasi diterbitkan.

## 8. Pengujian Setelah Deployment

Setelah aplikasi berjalan, periksa akses halaman, koneksi frontend ke backend, pemuatan statistik, tampilan peta, pencarian, filter, dan tabel rekomendasi. Periksa log layanan apabila terdapat data yang tidak muncul atau permintaan API gagal.

Pastikan aplikasi terhubung ke basis data yang benar dan tidak menampilkan data dari lingkungan lain secara tidak sengaja.