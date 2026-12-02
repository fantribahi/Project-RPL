
# Activity Diagram Pengajuan dan Persetujuan Perubahan Data Warga

## Sistem Informasi Kelurahan (dengan Modul UMKM)

Diagram ini menggambarkan proses warga mengajukan perubahan data pribadi dan Ketua RT melakukan pemeriksaan serta persetujuan.

```mermaid
flowchart TD
    A([Mulai]) --> B[Warga login ke sistem]
    B --> C[Warga membuka halaman data diri]
    C --> D[Warga memilih ajukan perubahan data]
    D --> E[Warga mengisi data perubahan]
    E --> F[Warga mengirim pengajuan]
    F --> G[Sistem menyimpan pengajuan]
    G --> H[Ketua RT login ke sistem]
    H --> I[Ketua RT memeriksa pengajuan]
    I --> J{Apakah pengajuan disetujui?}
    J -- Tidak --> K[Sistem menolak pengajuan dan menyimpan alasan]
    J -- Ya --> L[Sistem memperbarui data warga]
    K --> M[Sistem memberikan pemberitahuan kepada warga]
    L --> M
    M --> N([Selesai])
```
