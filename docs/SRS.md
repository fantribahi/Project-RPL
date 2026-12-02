# Dokumen Kebutuhan Sistem (SRS) 
Analisis Kebutuhan Sistem Informasi Kelurahan (dengan Modul UMKM)
Final Project Rekayasa Perangkat Lunak (RPL) – Tahap Requirements

1. Pendahuluan
1.1 Latar Belakang
Kelurahan membawahi beberapa kampung, dan tiap kampung terdiri atas beberapa RW dan RT. Pengelolaan program kerja, struktur organisasi, aset, sarana umum, usulan pembangunan, dan data warga umumnya masih dilakukan terpisah-pisah (buku, lembar kerja, atau berkas lepas). Akibatnya data sulit dicari, mudah hilang, tidak seragam antar kampung, dan sulit direkap untuk pelaporan.

Sistem informasi terpadu diperlukan agar seluruh data tersebut tersimpan terpusat, terstruktur menurut hierarki wilayah, dan dapat diakses sesuai peran masing-masing pengguna. Sistem ini juga mencakup pengelolaan data UMKM (usaha mikro, kecil, dan menengah) milik warga.

1.2 Tujuan Dokumen
Dokumen ini memuat hasil analisis kebutuhan: masalah yang dihadapi, pengguna sistem, data yang dikelola, kebutuhan fungsional dan non-fungsional, serta aturan bisnis. Dokumen ini menjadi dasar tahap Design (rancangan database dan antarmuka) dan Construction (pemrograman).

1.3 Ruang Lingkup
Sistem mencakup pengelolaan data pada tingkat kelurahan dan kampung, meliputi:

Program kerja beserta status pelaksanaannya
Struktur organisasi per periode kepengurusan
Aset kelurahan beserta sumber perolehannya
Sarana umum kampung
Usulan musrenbang dari tiap RW
Data warga berdasarkan RT dan RW
Data UMKM milik warga
2. Deskripsi Permasalahan
2.1 Struktur Wilayah
Satu kelurahan memiliki 3 kampung.
Tiap kampung terdiri atas beberapa RW.
Tiap RW terdiri atas beberapa RT.
Warga tercatat pada satu RT (dan otomatis pada RW dan kampung induknya).
Hierarki: Kelurahan → Kampung → RW → RT → Warga

2.2 Kebutuhan Tingkat Kelurahan
Menyusun program kerja, lalu menandai statusnya: terlaksana, tidak terlaksana, atau dibatalkan.
Mencantumkan struktur organisasi untuk setiap periode kepengurusan.
Mencatat aset yang dimiliki beserta sumber asetnya: dibeli, hibah, swadaya, atau lainnya.
2.3 Kebutuhan Tingkat Kampung
Menyusun program kerja kampung dan menandai statusnya (terlaksana, tidak terlaksana, dibatalkan).
Menyusun struktur organisasi kampung untuk setiap periode kepengurusan.
Mencatat sarana umum yang dimiliki kampung.
Mencatat usulan tiap RW untuk musrenbang.
Mencatat warga melalui RT dan RW masing-masing.
2.4 Kebutuhan UMKM
Mencatat usaha UMKM milik warga (nama usaha, jenis, alamat, kontak).
Menghubungkan usaha dengan pemiliknya yang terdaftar sebagai warga.
Merekap UMKM per kampung, RW, RT, dan jenis usaha.
3. Pengguna Sistem (Aktor)
Aktor	Deskripsi	Hak akses utama
Admin	Pengelola sistem	Mengelola akun pengguna dan data master (kampung, RW, RT, periode)
Lurah / Petugas kelurahan	Pengurus tingkat kelurahan	Program kerja, struktur organisasi, dan aset kelurahan; melihat rekap seluruh kampung
Pengurus kampung	Pengurus tingkat kampung	Program kerja, struktur organisasi, sarana umum, usulan musrenbang, dan data warga di kampungnya; rekap UMKM kampung
Ketua RW	Pengurus RW	Mengajukan usulan musrenbang RW; melihat data warga RW-nya
Ketua RT	Pengurus RT	Mencatat dan memperbarui data warga dan UMKM di RT-nya
Warga	Penduduk yang terdaftar di sistem dan memakai aplikasi	Akses terbatas: melihat dan mengajukan perbaikan data dirinya, melihat informasi umum (program kerja, struktur organisasi, sarana umum, UMKM), dan mengelola UMKM miliknya sendiri; tidak dapat melihat data pribadi warga lain
Catatan: modul praktikum menyebut peran admin, lurah, rt, dan rw. Peran pengurus kampung dapat digabung dengan admin atau dibuat terpisah, sesuai kesepakatan kelompok.

4. Kebutuhan Data
4.1 Data Wilayah
Data	Isi utama
Kelurahan	Nama kelurahan
Kampung	Nama kampung (3 kampung), kelurahan induk
RW	Nomor RW, kampung induk
RT	Nomor RT, RW induk
4.2 Data Kepengurusan
Data	Isi utama
Periode kepengurusan	Nama periode, tahun mulai, tahun selesai
Jabatan	Nama jabatan (ketua, sekretaris, bendahara, dan sebagainya), tingkat (kelurahan atau kampung)
Struktur organisasi	Periode, tingkat, unit (kelurahan atau kampung), jabatan, nama pejabat, atasan langsung
4.3 Data Program Kerja
Data	Isi utama
Program kerja	Nama program, deskripsi, tahun, tingkat (kelurahan atau kampung), unit pemilik, perkiraan waktu, penanggung jawab
Status	Terlaksana, tidak terlaksana, atau dibatalkan (disertai tanggal dan keterangan atau alasan)
4.4 Data Aset dan Sarana
Data	Isi utama
Aset kelurahan	Nama aset, kategori, jumlah, kondisi, tahun perolehan, sumber (dibeli, hibah, swadaya, lainnya), keterangan
Sarana umum kampung	Nama sarana (misalnya balai warga, pos ronda, lapangan), kampung, lokasi, kondisi, keterangan
4.5 Data Musrenbang
Data	Isi utama
Usulan musrenbang	Tahun, kampung, RW pengusul, judul usulan, uraian, perkiraan biaya (opsional), prioritas, status usulan
4.6 Data Warga
Data	Isi utama
Warga	NIK, nama, jenis kelamin, tempat dan tanggal lahir, alamat, RT, RW, kampung, pekerjaan, status (aktif, pindah, meninggal)
Catatan: nomor KK dapat ditambahkan jika kelompok memutuskan perlu mencatat keluarga. Ini pernah muncul sebagai contoh diskusi di modul praktikum.

4.7 Data UMKM
Data	Isi utama
UMKM	Nama usaha, jenis usaha atau sektor, deskripsi produk atau jasa, alamat usaha, kontak, tahun berdiri, skala (mikro, kecil, menengah), status (aktif atau tidak aktif)
Pemilik	Dihubungkan ke data warga (pemilik harus warga terdaftar), sehingga RT, RW, dan kampung otomatis terbaca
4.8 Data Pengguna
Data	Isi utama
Pengguna	Username, password (disimpan terenkripsi), peran, unit wilayah yang dikelola; akun warga terhubung ke satu data warga
5. Kebutuhan Fungsional
Kode: KF = kebutuhan fungsional. Prioritas: T tinggi, S sedang, R rendah.

5.1 Autentikasi dan Pengguna
Kode	Kebutuhan	Prioritas
KF-01	Sistem menyediakan login multi-peran (admin, lurah, pengurus kampung, RW, RT, warga)	T
KF-02	Sistem membatasi menu dan data sesuai peran dan wilayah pengguna	T
KF-03	Admin dapat menambah, mengubah, dan menonaktifkan akun pengguna	T
KF-04	Pengguna dapat mengganti password	S
5.2 Data Wilayah
Kode	Kebutuhan	Prioritas
KF-05	Admin dapat mengelola data kampung, RW, dan RT beserta hubungan induk-anaknya	T
5.3 Program Kerja
Kode	Kebutuhan	Prioritas
KF-06	Pengurus dapat menambah, mengubah, melihat, dan menghapus program kerja (tingkat kelurahan dan kampung)	T
KF-07	Pengurus dapat menetapkan status program: terlaksana, tidak terlaksana, atau dibatalkan, disertai keterangan	T
KF-08	Sistem menampilkan rekap program kerja per status, per tahun, dan per unit	S
5.4 Struktur Organisasi
Kode	Kebutuhan	Prioritas
KF-09	Pengurus dapat mengelola periode kepengurusan	T
KF-10	Pengurus dapat menyusun struktur organisasi per periode (jabatan dan nama pejabat) untuk kelurahan dan tiap kampung	T
KF-11	Sistem dapat menampilkan struktur organisasi dari periode-periode sebelumnya	S
5.5 Aset dan Sarana Umum
Kode	Kebutuhan	Prioritas
KF-12	Petugas kelurahan dapat mengelola data aset beserta sumber perolehannya (dibeli, hibah, swadaya, lainnya)	T
KF-13	Pengurus kampung dapat mengelola data sarana umum kampung	T
KF-14	Sistem menampilkan rekap aset berdasarkan sumber dan kondisi	S
5.6 Usulan Musrenbang
Kode	Kebutuhan	Prioritas
KF-15	Ketua RW atau pengurus kampung dapat mencatat usulan musrenbang untuk setiap RW	T
KF-16	Pengurus kampung dapat melihat seluruh usulan RW dalam satu kampung dan menandai prioritas	S
5.7 Data Warga
Kode	Kebutuhan	Prioritas
KF-17	Ketua RT dapat menambah, mengubah, melihat, dan menghapus data warga di RT-nya	T
KF-18	Sistem memvalidasi NIK (16 digit angka) dan mencegah NIK ganda	T
KF-19	Pengurus dapat mencari dan menyaring warga berdasarkan nama, NIK, RT, RW, atau kampung	S
KF-20	Sistem menampilkan jumlah warga per RT, RW, dan kampung	S
5.8 UMKM
Kode	Kebutuhan	Prioritas
KF-21	Ketua RT atau pengurus kampung dapat menambah, mengubah, melihat, dan menghapus data UMKM	S
KF-22	Pemilik UMKM dipilih dari data warga terdaftar	S
KF-23	Sistem menampilkan rekap UMKM per kampung, RW, RT, dan jenis usaha	S
KF-24	Pengurus dapat mencari dan menyaring UMKM berdasarkan nama usaha, jenis, atau wilayah	R
5.9 Dashboard dan Laporan
Kode	Kebutuhan	Prioritas
KF-25	Dashboard menampilkan ringkasan: jumlah warga, program kerja per status, jumlah aset, jumlah UMKM	S
KF-26	Data dapat dicetak atau diekspor (misalnya PDF atau Excel)	R
5.10 Akses Warga (Terbatas)
Warga ikut memakai aplikasi dengan hak akses terbatas: informasi umum hanya bisa dibaca, dan hanya data miliknya sendiri yang bisa diubah.

Kode	Kebutuhan	Prioritas
KF-27	Warga dapat login memakai akun yang terhubung ke data warganya	T
KF-28	Warga dapat melihat data dirinya dan mengajukan perbaikan, yang berlaku setelah disetujui Ketua RT	S
KF-29	Warga dapat melihat program kerja kelurahan dan kampung beserta statusnya (hanya baca)	S
KF-30	Warga dapat melihat struktur organisasi, sarana umum kampung, dan daftar UMKM kampungnya (hanya baca)	S
KF-31	Warga pemilik UMKM dapat mengelola data usaha miliknya sendiri	S
KF-32	Sistem menyembunyikan NIK, alamat, dan data pribadi warga lain dari akun warga	T
6. Kebutuhan Non-Fungsional
Kode	Aspek	Kebutuhan
KNF-01	Keamanan	Password disimpan dalam bentuk hash; semua halaman selain login wajib login
KNF-02	Hak akses	Pengguna hanya dapat mengubah data di wilayah kewenangannya
KNF-03	Kemudahan penggunaan	Antarmuka sederhana dan konsisten agar mudah dipakai pengurus RT dan RW
KNF-04	Integritas data	Relasi data terjaga (misalnya RT tidak dapat dihapus jika masih memiliki warga)
KNF-05	Kompatibilitas	Berjalan di browser umum (Chrome, Firefox, Edge)
KNF-06	Privasi	Data pribadi warga (NIK dan alamat) hanya dapat dilihat oleh pengguna yang berwenang
KNF-07	Ketersediaan demo	Aplikasi dan database dapat dijalankan di komputer presentasi
7. Aturan Bisnis
Satu kelurahan memiliki 3 kampung; satu kampung memiliki satu atau lebih RW; satu RW memiliki satu atau lebih RT.
Setiap warga terdaftar pada tepat satu RT.
NIK bersifat unik; tidak boleh ada dua warga dengan NIK yang sama.
Status program kerja hanya boleh bernilai: terlaksana, tidak terlaksana, atau dibatalkan (dan "direncanakan" sebagai status awal sebelum diputuskan).
Sumber aset hanya boleh bernilai: dibeli, hibah, swadaya, atau lainnya.
Struktur organisasi selalu terikat pada satu periode kepengurusan; periode lama tetap tersimpan sebagai riwayat.
Usulan musrenbang selalu berasal dari satu RW pada satu tahun tertentu.
Pemilik UMKM harus berupa warga yang sudah terdaftar.
Pengurus RT hanya mengelola warga di RT-nya; pengurus kampung mengelola data di seluruh kampungnya; petugas kelurahan dapat melihat seluruh kampung.
Setiap akun warga terhubung ke tepat satu data warga terdaftar.
Warga hanya dapat melihat dan mengajukan perbaikan atas data dirinya sendiri; perbaikan berlaku setelah disetujui Ketua RT.
Warga hanya dapat membaca informasi umum (program kerja, struktur organisasi, sarana umum, daftar UMKM); warga tidak dapat melihat NIK, alamat, atau data pribadi warga lain, dan tidak dapat mengubah data selain miliknya.
Warga pemilik UMKM dapat mengelola data usaha miliknya sendiri.
8. Use Case
8.1 Daftar Use Case per Aktor
Kode	Use case	Aktor	KF terkait
UC-01	Login	Semua aktor	KF-01, KF-27
UC-02	Logout	Semua aktor	KF-01
UC-03	Ganti password	Semua aktor	KF-04
UC-04	Kelola akun pengguna	Admin	KF-03
UC-05	Kelola data kampung, RW, dan RT	Admin	KF-05
UC-06	Kelola periode kepengurusan	Petugas kelurahan, Pengurus kampung	KF-09
UC-07	Kelola program kerja kelurahan	Petugas kelurahan	KF-06
UC-08	Tetapkan status program kerja kelurahan	Petugas kelurahan	KF-07
UC-09	Kelola struktur organisasi kelurahan	Petugas kelurahan	KF-10, KF-11
UC-10	Kelola aset kelurahan	Petugas kelurahan	KF-12
UC-11	Lihat dashboard dan rekap seluruh kampung	Petugas kelurahan	KF-08, KF-14, KF-20, KF-23, KF-25, KF-26
UC-12	Kelola program kerja kampung	Pengurus kampung	KF-06
UC-13	Tetapkan status program kerja kampung	Pengurus kampung	KF-07
UC-14	Kelola struktur organisasi kampung	Pengurus kampung	KF-10, KF-11
UC-15	Kelola sarana umum kampung	Pengurus kampung	KF-13
UC-16	Kelola dan prioritaskan usulan musrenbang	Pengurus kampung	KF-15, KF-16
UC-17	Lihat dan cari data warga kampung	Pengurus kampung	KF-19, KF-20
UC-18	Kelola data UMKM kampung	Pengurus kampung	KF-21, KF-23, KF-24
UC-19	Ajukan usulan musrenbang RW	Ketua RW	KF-15
UC-20	Lihat data warga RW	Ketua RW	KF-19, KF-20
UC-21	Kelola data warga RT	Ketua RT	KF-17, KF-18
UC-22	Kelola data UMKM RT	Ketua RT	KF-21, KF-22
UC-23	Setujui perbaikan data warga	Ketua RT	KF-28
UC-24	Lihat data diri	Warga	KF-28
UC-25	Ajukan perbaikan data diri	Warga	KF-28
UC-26	Lihat program kerja kelurahan dan kampung	Warga	KF-29
UC-27	Lihat struktur organisasi, sarana umum, dan UMKM kampung	Warga	KF-30
UC-28	Kelola UMKM milik sendiri	Warga	KF-31
Aturan yang berlaku di semua use case: UC-01 (login) harus dilakukan lebih dulu; sistem membatasi data sesuai peran dan wilayah (KF-02); dan akun warga tidak dapat melihat data pribadi warga lain (KF-32).

8.2 Contoh Skenario: Menetapkan Status Program Kerja
Pengurus login ke sistem.
Pengurus membuka menu Program Kerja dan memilih program.
Pengurus memilih status (terlaksana, tidak terlaksana, atau dibatalkan) dan mengisi keterangan.
Sistem memvalidasi dan menyimpan status beserta tanggal perubahan.
Rekap program kerja ikut diperbarui.
8.3 Contoh Skenario: Mendata UMKM
Ketua RT login ke sistem.
Ketua RT membuka menu UMKM, lalu memilih Tambah.
Ketua RT memilih pemilik dari daftar warga di RT-nya.
Ketua RT mengisi nama usaha, jenis usaha, alamat, dan kontak.
Sistem menyimpan data; usaha otomatis masuk ke rekap RT, RW, dan kampung pemilik.
9. Rancangan Awal Entitas Data (bahan untuk tahap Design)
Entitas utama yang diperkirakan akan menjadi tabel database:

Entitas	Hubungan utama
kelurahan	memiliki banyak kampung
kampung	milik satu kelurahan; memiliki banyak RW
rw	milik satu kampung; memiliki banyak RT
rt	milik satu RW; memiliki banyak warga
warga	milik satu RT; dapat memiliki banyak UMKM
users	terkait peran dan unit wilayah; akun warga terhubung ke satu data warga
periode	memiliki banyak struktur organisasi
jabatan	dipakai pada struktur organisasi
struktur_organisasi	terkait periode, jabatan, dan unit (kelurahan atau kampung)
program_kerja	terkait unit pemilik (kelurahan atau kampung) dan memiliki status
aset	milik kelurahan; memiliki sumber perolehan
sarana_umum	milik satu kampung
usulan_musrenbang	diajukan oleh satu RW pada satu tahun
umkm	dimiliki satu warga
Keputusan yang perlu diambil kelompok pada tahap Design: apakah program kerja dan struktur organisasi memakai satu tabel bersama dengan kolom "tingkat" (kelurahan atau kampung), atau tabel terpisah.