## 1. Ringkasan Statistik

Ringkasan statistik digunakan untuk melihat gambaran umum data keluarga dan rekomendasi bantuan. Definisi setiap angka harus mengikuti perhitungan pada backend dan frontend yang digunakan.

Ketika memeriksa hasil, pastikan pengguna memahami apakah angka menunjukkan jumlah keluarga, jumlah rekomendasi, atau agregasi lain.

## 2. Filter Wilayah

Filter wilayah membatasi data berdasarkan tingkatan administratif yang didukung aplikasi. Ketersediaan pilihan wilayah mengikuti struktur data dan kemampuan agregasi pada lingkungan terkait.

Ketika mengadaptasi sistem, periksa apakah kode wilayah dan tingkat administrasi pada dataset baru sesuai dengan kebutuhan filter dan pemetaan pada aplikasi.

## 3. Filter Desil

Filter desil digunakan untuk menampilkan data berdasarkan kelompok desil yang dipilih. Pengguna perlu memperhatikan apakah filter menerima satu pilihan atau beberapa pilihan sekaligus, sesuai implementasi yang tersedia.

Tim yang mengadaptasi sistem perlu memastikan tipe data, nilai desil, dan cara penyaringan konsisten antara basis data, backend, dan frontend.

## 4. Filter Prioritas

Filter prioritas digunakan untuk menyaring hasil berdasarkan kelompok prioritas yang tersedia dalam sistem. Definisi dan aturan pembentukan kelompok prioritas harus mengacu pada implementasi mesin rekomendasi.

Kelompok prioritas dalam aplikasi tidak boleh dianggap sebagai keputusan resmi penerima bantuan tanpa proses verifikasi sesuai ketentuan yang berlaku.

## 5. Filter Asesmen

Filter asesmen digunakan untuk menyaring data berdasarkan pilihan asesmen yang tersedia pada aplikasi. Makna setiap pilihan dan pengaruhnya terhadap data yang ditampilkan harus didokumentasikan berdasarkan implementasi aktual.

## 6. Pencarian

Pencarian membantu pengguna menemukan informasi yang sesuai dengan kata kunci. Kolom yang dapat dicari, cara pencocokan, dan batasan pencarian harus mengikuti kode frontend dan backend.

Ketika mengadaptasi sistem, periksa kembali perilaku pencarian setelah perubahan nama kolom atau struktur data.

## 7. Peta dan Tabel

Peta menyajikan informasi secara spasial, sedangkan tabel membantu penelusuran data secara terstruktur. Keduanya dapat menggunakan data yang sama atau sumber agregasi berbeda, bergantung pada implementasi setiap fitur.

Perubahan struktur data harus diuji pada peta dan tabel agar tidak menyebabkan hasil kosong, perbedaan jumlah yang tidak wajar, atau kegagalan pemuatan informasi.

## 8. Hal yang Perlu Diperiksa saat Adaptasi

Sebelum aplikasi digunakan dengan dataset baru, periksa kesesuaian kode wilayah, nilai desil, definisi prioritas, parameter pencarian, dan hubungan filter dengan endpoint backend.

Daftar kolom pencarian, aturan filter, dan rumus ringkasan statistik perlu dilengkapi berdasarkan source code agar dokumentasi ini mencerminkan perilaku sistem secara tepat.