
# Activity Diagram Pengajuan Musrenbang

## Sistem Informasi Kelurahan (dengan Modul UMKM)

Diagram ini menggambarkan proses pengajuan usulan pembangunan oleh Ketua RW kepada pihak Kampung.

```mermaid
flowchart TD
    A([Mulai]) --> B[Ketua RW login]
    B --> C[Membuka menu Musrenbang]
    C --> D[Memilih tambah usulan]
    D --> E[Mengisi informasi usulan]
    E --> F[Mengirim usulan]
    F --> G[Sistem memeriksa kelengkapan data]
    G --> H{Data lengkap?}
    H -->|Tidak| I[Sistem menampilkan pesan kesalahan]
    I --> E
    H -->|Ya| J[Sistem menyimpan usulan]
    J --> K[Pengurus Kampung melihat usulan]
    K --> L([Selesai])
```
