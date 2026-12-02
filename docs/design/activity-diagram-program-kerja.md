
# Activity Diagram Pengelolaan Program Kerja

## Sistem Informasi Kelurahan (dengan Modul UMKM)

Diagram ini menggambarkan proses pengelolaan program kerja pada tingkat kelurahan dan kampung.

```mermaid
flowchart TD
    A([Mulai]) --> B[Pengguna login]
    B --> C{Peran pengguna}
    C -->|Lurah| D[Membuka menu program kerja kelurahan]
    C -->|Pengurus Kampung| E[Membuka menu program kerja kampung]
    D --> F[Memasukkan informasi program kerja]
    E --> F
    F --> G[Sistem menyimpan program kerja]
    G --> H[Memperbarui status pelaksanaan]
    H --> I{Status program}
    I -->|Terlaksana| J[Status terlaksana]
    I -->|Tidak terlaksana| K[Status tidak terlaksana]
    I -->|Dibatalkan| L[Status dibatalkan]
    J --> M([Selesai])
    K --> M
    L --> M
```
