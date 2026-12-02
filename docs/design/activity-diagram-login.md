
# Activity Diagram Login
## Sistem Informasi Kelurahan (dengan Modul UMKM)

Diagram ini menggambarkan proses login pengguna ke dalam sistem.

```mermaid
flowchart TD
    A([Mulai]) --> B[Pengguna membuka halaman login]
    B --> C[Memasukkan username dan password]
    C --> D[Menekan tombol Login]
    D --> E{Data login valid?}
    E -- Tidak --> F[Sistem menampilkan pesan kesalahan]
    F --> C
    E -- Ya --> G[Sistem memeriksa peran pengguna]
    G --> H[Sistem menampilkan dashboard sesuai hak akses]
    H --> I([Selesai])
```

