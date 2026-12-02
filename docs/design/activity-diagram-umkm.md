
# Activity Diagram Pengelolaan UMKM

## Sistem Informasi Kelurahan (dengan Modul UMKM)

Diagram ini menggambarkan proses warga mengelola data UMKM miliknya.

```mermaid
flowchart TD
    A([Mulai]) --> B[Warga login ke sistem]
    B --> C[Membuka menu UMKM]
    C --> D{Apakah sudah memiliki data UMKM?}
    D -- Belum --> E[Memilih tambah UMKM]
    D -- Sudah --> F[Memilih data UMKM miliknya]
    E --> G[Mengisi nama, jenis, alamat, dan kontak usaha]
    F --> H[Memperbarui informasi UMKM]
    G --> I[Mengirim data UMKM]
    H --> I
    I --> J{Data valid dan pemilik terdaftar sebagai warga?}
    J -- Tidak --> K[Sistem menampilkan pesan kesalahan]
    K --> G
    J -- Ya --> L[Sistem menyimpan data UMKM]
    L --> M[Sistem menampilkan informasi UMKM]
    M --> N([Selesai])
```
