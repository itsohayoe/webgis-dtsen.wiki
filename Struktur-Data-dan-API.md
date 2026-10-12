## 1. Tujuan

Halaman ini mendokumentasikan struktur data, koneksi basis data, dan endpoint API yang digunakan oleh WebGIS DTSEN. Dokumentasi ditujukan untuk membantu tim memahami sumber data aplikasi serta menyesuaikan integrasi ketika sistem diadaptasi ke lingkungan DTSEN yang berbeda.

## 2. Arsitektur Integrasi Data

Backend WebGIS dikembangkan menggunakan Kotlin dengan framework Ktor, sedangkan frontend menggunakan Vue.js. Backend menerima permintaan dari frontend, mengambil data melalui repository dan service, lalu mengembalikan hasil kepada frontend dalam format JSON.

Pada implementasi backend, endpoint aplikasi dikelompokkan di bawah prefix `/api`. Backend juga menyediakan endpoint akar `/` untuk pemeriksaan sederhana bahwa layanan aktif.

## 3. Konfigurasi Koneksi Basis Data

Koneksi basis data diatur melalui konfigurasi backend. Variabel lingkungan yang digunakan meliputi:

- `DB_URL`: alamat koneksi JDBC ke basis data.
- `DB_USER`: nama pengguna basis data.
- `DB_PASSWORD`: kata sandi basis data.

Ketiga variabel tersebut harus diatur pada lingkungan eksekusi backend. Nilai kredensial tidak boleh ditulis langsung ke source code atau dokumentasi publik.

## 4. Struktur Data

Kelompok tabel yang digunakan dalam alur pengolahan DTSEN mencakup:

- `dtsen.dataset_keluarga`: data keluarga.
- `dtsen.dataset_anggota_keluarga`: data anggota keluarga.
- `dtsen.dataset_feature`: fitur hasil pengolahan pada tingkat keluarga.
- `dtsen.data_deprivasi`: status indikator deprivasi.
- `dtsen.data_rekomendasi`: hasil rekomendasi program bantuan.
- `dtsen.ref_wilayah`: referensi kode dan nama wilayah administratif.

Backend yang diperiksa menggunakan tabel `data_rekomendasi`, `data_deprivasi`, `dataset_feature`, dan `ref_wilayah` pada sejumlah query. Tidak semua tabel sumber pipeline dibaca langsung oleh backend WebGIS.

Struktur kolom, tipe data, indeks, dan relasi setiap tabel harus disesuaikan dengan skema basis data pada lingkungan yang digunakan.

## 5. Daftar Endpoint API

Semua endpoint berikut menggunakan metode HTTP GET pada implementasi backend yang diperiksa.

### 5.1 Pemeriksaan Layanan

**Endpoint:** `/`

Fungsi: memeriksa apakah backend aktif.

Respons teks yang diberikan oleh implementasi adalah `Backend DTSEN aktif`.

### 5.2 Ringkasan Statistik

**Endpoint:** `/api/summary`

Fungsi: mengambil ringkasan statistik berdasarkan cakupan wilayah dan filter yang didukung.

Parameter opsional:

- `kode_provinsi`: kode provinsi.
- `kode_kabkot`: kode kabupaten atau kota.
- `kode_kecamatan`: kode kecamatan.
- `kode_kelurahan_desa`: kode kelurahan atau desa.
- `desil`: satu atau beberapa nilai desil.
- `prioritas`: satu atau beberapa nilai prioritas.

Parameter berulang seperti `desil` dan `prioritas` dibaca sebagai beberapa nilai query. Format respons mengikuti objek hasil yang dikembalikan oleh `SummaryService`.

### 5.3 Data Wilayah untuk Visualisasi

**Endpoint:** `/api/areas`

Fungsi: mengambil data agregasi wilayah untuk kebutuhan visualisasi aplikasi.

Parameter opsional:

- `level`: tingkat wilayah; nilai bawaan `kabupaten`.
- `kode_provinsi`: kode provinsi.
- `kode_kabkot`: kode kabupaten atau kota.
- `kode_kecamatan`: kode kecamatan.
- `kode_kelurahan_desa`: kode kelurahan atau desa.
- `desil`: satu atau beberapa nilai desil.
- `prioritas`: satu atau beberapa nilai prioritas.
- `asesmen`: satu atau beberapa nilai asesmen.

Respons mengikuti struktur data yang dikembalikan oleh `AreaService`. Definisi agregasi dan perilaku filter perlu diperiksa pada service dan repository terkait.

### 5.4 Data Konsentrasi Wilayah

**Endpoint:** `/api/concentration`

Fungsi: mengambil hasil analisis konsentrasi wilayah berdasarkan parameter analisis yang dipilih.

Parameter opsional:

- `level`: tingkat wilayah; nilai bawaan `kabupaten`.
- `kode_provinsi`: kode provinsi.
- `kode_kabkot`: kode kabupaten atau kota.
- `kode_kecamatan`: kode kecamatan.
- `kode_kelurahan_desa`: kode kelurahan atau desa.
- `type`: jenis analisis; nilai bawaan `bantuan`.
- `program`: program bantuan; nilai bawaan `pbi_jk`.
- `dimension`: dimensi analisis; nilai bawaan `kesehatan`.
- `reference`: acuan perhitungan; nilai bawaan `nasional`.
- `acuan`: alias alternatif untuk parameter `reference`.

Jika `reference` dan `acuan` sama-sama tidak diberikan, backend menggunakan nilai `nasional`. Jika `reference` tersedia, nilai tersebut diprioritaskan dibandingkan `acuan`.

### 5.5 Data Rekomendasi Bantuan

**Endpoint:** `/api/recommendations`

Fungsi: mengambil daftar rekomendasi bantuan beserta informasi yang dibutuhkan untuk penelusuran dan penyaringan data.

Parameter opsional:

- `kode_provinsi`: kode provinsi.
- `kode_kabkot`: kode kabupaten atau kota.
- `kode_kecamatan`: kode kecamatan.
- `kode_kelurahan_desa`: kode kelurahan atau desa.
- `keyword`: kata kunci pencarian.
- `search_by`: jenis pencarian; nilai bawaan `wilayah`.
- `wilayah_level`: tingkat wilayah; nilai bawaan `kabupaten`.
- `page`: nomor halaman; nilai bawaan `1`.
- `size`: jumlah data per halaman; nilai bawaan `50`.
- `desil`: satu atau beberapa nilai desil.
- `program`: satu atau beberapa program bantuan.
- `status`: satu atau beberapa nilai status program.
- `prioritas`: satu atau beberapa nilai prioritas.
- `asesmen`: satu atau beberapa nilai asesmen.
- `statusData`: satu atau beberapa nilai filter status data.

Parameter `search_by` juga menerima alias `searchBy`, sedangkan `wilayah_level` menerima alias `wilayahLevel`. Jika parameter utama tersedia, nilainya digunakan terlebih dahulu.

Backend membatasi nomor halaman agar tidak kurang dari satu dan ukuran halaman pada rentang 10 sampai 500. Struktur respons mengikuti objek hasil paginasi yang dikembalikan oleh `RecomService`.

### 5.6 Referensi Wilayah Provinsi

**Endpoint:** `/api/regions/provinsi`

Fungsi: mengambil daftar provinsi yang tersedia pada referensi wilayah.

Endpoint ini tidak memerlukan parameter query. Respons berisi daftar pilihan wilayah sesuai struktur objek yang dikembalikan oleh `RegionService`.

### 5.7 Referensi Wilayah Kabupaten atau Kota

**Endpoint:** `/api/regions/kabupaten`

Parameter:

- `kode_provinsi`: kode provinsi yang menjadi acuan.

Fungsi: mengambil daftar kabupaten atau kota berdasarkan provinsi yang dipilih. Jika `kode_provinsi` tidak diberikan atau kosong, implementasi mengembalikan daftar kosong.

### 5.8 Referensi Wilayah Kecamatan

**Endpoint:** `/api/regions/kecamatan`

Parameter:

- `kode_kabkot`: kode kabupaten atau kota yang menjadi acuan.

Fungsi: mengambil daftar kecamatan berdasarkan kabupaten atau kota yang dipilih. Jika `kode_kabkot` tidak diberikan atau kosong, implementasi mengembalikan daftar kosong.

### 5.9 Referensi Wilayah Desa

**Endpoint:** `/api/regions/desa`

Parameter:

- `kode_kecamatan`: kode kecamatan yang menjadi acuan.

Fungsi: mengambil daftar kelurahan atau desa berdasarkan kecamatan yang dipilih. Jika `kode_kecamatan` tidak diberikan atau kosong, implementasi mengembalikan daftar kosong.

## 6. Format Respons API

Backend memasang fasilitas serialisasi JSON melalui konfigurasi Ktor. Respons setiap endpoint mengikuti DTO atau objek hasil yang dikembalikan oleh service terkait.

Untuk dokumentasi integrasi yang lebih terperinci, struktur field respons perlu dicocokkan dengan DTO dan service masing-masing. Dokumentasi juga perlu mencantumkan contoh respons aktual setelah respons endpoint diuji pada lingkungan berjalan.

## 7. Hubungan Endpoint dengan Fitur WebGIS

Endpoint `/api/summary` digunakan untuk kebutuhan ringkasan statistik. Endpoint `/api/areas` menyediakan data agregasi wilayah, sedangkan `/api/concentration` menyediakan hasil analisis konsentrasi.

Endpoint `/api/recommendations` menyediakan data rekomendasi bantuan untuk penelusuran dan penyaringan. Kelompok endpoint `/api/regions/*` menyediakan referensi wilayah administratif yang dapat digunakan untuk membentuk pilihan wilayah pada antarmuka.

Pemetaan endpoint terhadap komponen frontend secara terperinci perlu diperiksa pada kode pemanggil API di frontend agar setiap halaman dan layanan yang menggunakannya dapat diidentifikasi.

## 8. Penyesuaian saat Adaptasi

Ketika sistem diadaptasi ke lingkungan DTSEN lain, tim perlu memeriksa alamat backend, konfigurasi koneksi basis data, struktur tabel, kode wilayah, nilai desil, parameter filter, dan format respons API.

Perubahan pada skema basis data dapat memerlukan penyesuaian query repository. Perubahan DTO atau format respons juga dapat memerlukan penyesuaian pada frontend yang menggunakan data tersebut.

Setelah perubahan dilakukan, uji setiap endpoint dan fitur terkait untuk memastikan data yang dikembalikan sesuai dengan kebutuhan aplikasi.

## 9. Keamanan

Kredensial basis data, token, dan informasi rahasia layanan tidak boleh dimasukkan ke dokumentasi publik atau source code yang dibagikan. Gunakan environment variables pada lingkungan deployment dan batasi akses basis data sesuai kebijakan pengelola.

Pastikan pula aplikasi yang diadaptasi mengarah ke sumber data yang benar dan tidak menggunakan kredensial atau dataset dari lingkungan lain tanpa izin.