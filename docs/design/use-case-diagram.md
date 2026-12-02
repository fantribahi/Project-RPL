
# Use Case Diagram
## Sistem Informasi Kelurahan (dengan Modul UMKM)

Diagram ini menggambarkan hubungan antara aktor dan fungsi yang tersedia dalam sistem.

```mermaid
flowchart LR
    Admin[Admin]
    Lurah[Lurah / Petugas Kelurahan]
    Kampung[Pengurus Kampung]
    RW[Ketua RW]
    RT[Ketua RT]
    Warga[Warga]

    subgraph Sistem["Sistem Informasi Kelurahan"]
        UC1([Login])
        UC2([Logout])
        UC3([Ganti Password])
        UC4([Kelola Akun Pengguna])
        UC5([Kelola Data Wilayah])
        UC6([Kelola Periode Kepengurusan])

        UC7([Kelola Program Kerja Kelurahan])
        UC8([Kelola Status Program Kelurahan])
        UC9([Kelola Struktur Organisasi Kelurahan])
        UC10([Kelola Aset])
        UC11([Lihat Dashboard Kelurahan])

        UC12([Kelola Program Kerja Kampung])
        UC13([Kelola Status Program Kampung])
        UC14([Kelola Struktur Organisasi Kampung])
        UC15([Kelola Sarana Umum])
        UC16([Kelola dan Prioritaskan Usulan Musrenbang])
        UC17([Lihat Data Warga Kampung])
        UC18([Kelola Data UMKM Kampung])

        UC19([Ajukan Usulan Musrenbang RW])
        UC20([Lihat Data Warga RW])

        UC21([Kelola Data Warga RT])
        UC22([Kelola Data UMKM RT])
        UC23([Setujui Perbaikan Data Warga])

        UC24([Lihat Data Diri])
        UC25([Ajukan Perbaikan Data Diri])
        UC26([Lihat Program Kerja])
        UC27([Lihat Informasi Kampung])
        UC28([Kelola UMKM Sendiri])
    end

    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC5

    Lurah --> UC1
    Lurah --> UC2
    Lurah --> UC3
    Lurah --> UC6
    Lurah --> UC7
    Lurah --> UC8
    Lurah --> UC9
    Lurah --> UC10
    Lurah --> UC11

    Kampung --> UC1
    Kampung --> UC2
    Kampung --> UC3
    Kampung --> UC6
    Kampung --> UC12
    Kampung --> UC13
    Kampung --> UC14
    Kampung --> UC15
    Kampung --> UC16
    Kampung --> UC17
    Kampung --> UC18

    RW --> UC1
    RW --> UC2
    RW --> UC3
    RW --> UC19
    RW --> UC20

    RT --> UC1
    RT --> UC2
    RT --> UC3
    RT --> UC21
    RT --> UC22
    RT --> UC23

    Warga --> UC1
    Warga --> UC2
    Warga --> UC3
    Warga --> UC24
    Warga --> UC25
    Warga --> UC26
    Warga --> UC27
    Warga --> UC28
```
