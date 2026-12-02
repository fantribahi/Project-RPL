# Rancangan Arsitektur Sistem

## 1. Gambaran Umum

Sistem Informasi Kelurahan dengan Modul UMKM merupakan aplikasi berbasis web yang dirancang untuk membantu pengelolaan administrasi kelurahan, kampung, RW, RT, data warga, program kerja, aset, sarana umum, usulan Musrenbang, dan data UMKM.

Sistem menggunakan arsitektur tiga lapisan (Three-Tier Architecture), yaitu Presentation Layer, Application Layer, dan Data Layer.

## 2. Arsitektur Sistem

### 2.1 Presentation Layer (Frontend)

Presentation Layer merupakan bagian yang berinteraksi langsung dengan pengguna melalui browser.

Fungsi utamanya:
- Menampilkan halaman login dan dashboard.
- Menampilkan formulir pengelolaan data.
- Menampilkan informasi sesuai hak akses pengguna.
- Menyediakan antarmuka untuk melihat dan mengubah data.

Pengguna sistem terdiri dari:
- Admin
- Lurah/Petugas Kelurahan
- Pengurus Kampung
- Ketua RW
- Ketua RT
- Warga

### 2.2 Application Layer (Backend)

Application Layer bertugas memproses permintaan dari pengguna dan menjalankan aturan bisnis sistem.

Fungsi utamanya:
- Mengelola autentikasi dan otorisasi pengguna.
- Mengelola data wilayah, warga, dan UMKM.
- Mengelola program kerja dan status pelaksanaannya.
- Mengelola struktur organisasi dan periode kepengurusan.
- Mengelola aset dan sarana umum.
- Mengelola usulan Musrenbang.
- Memproses pengajuan dan persetujuan perubahan data warga.

### 2.3 Data Layer (Database)

Data Layer bertugas menyimpan dan menyediakan data yang dibutuhkan aplikasi.

Data utama yang dikelola meliputi:
- Data kelurahan, kampung, RW, dan RT.
- Data warga dan akun pengguna.
- Data UMKM.
- Data periode dan jabatan.
- Data struktur organisasi.
- Data program kerja.
- Data aset dan sarana umum.
- Data usulan Musrenbang.

## 3. Alur Kerja Sistem

1. Pengguna membuka aplikasi melalui browser.
2. Pengguna melakukan login menggunakan akun yang terdaftar.
3. Sistem memeriksa identitas dan hak akses pengguna.
4. Backend memproses permintaan sesuai peran pengguna.
5. Backend mengambil atau menyimpan data melalui database.
6. Hasil pemrosesan ditampilkan kembali kepada pengguna melalui frontend.

## 4. Keamanan dan Hak Akses

Sistem menerapkan pembatasan akses berdasarkan peran pengguna (Role-Based Access Control).

Ketentuan keamanan meliputi:
- Pengguna hanya dapat mengakses fitur sesuai perannya.
- Warga hanya dapat melihat data pribadinya dan informasi umum yang diizinkan.
- Ketua RT mengelola data warga dalam wilayah RT yang menjadi tanggung jawabnya.
- Perubahan data warga memerlukan persetujuan Ketua RT.
- Kata sandi disimpan dalam bentuk hash.
- NIK harus unik dan terdiri dari 16 digit.

## 5. Catatan Implementasi

Teknologi frontend, backend, dan database akan ditentukan berdasarkan kesepakatan kelompok dan kebutuhan implementasi.

Rancangan arsitektur ini menjadi dasar untuk pembuatan diagram komponen, perancangan database, dan perancangan antarmuka sistem.