# Entity Relationship Diagram (ERD)

## 1. Data Wilayah dan Warga

Sistem memiliki hubungan data wilayah sebagai berikut:

- Kelurahan memiliki banyak Kampung.
- Kampung memiliki banyak RW.
- RW memiliki banyak RT.
- RT memiliki banyak Warga.

Setiap data wilayah memiliki identitas sendiri agar sistem
dapat membedakan satu wilayah dengan wilayah lainnya.
## 2. Diagram Hubungan Wilayah

```mermaid
erDiagram
    KELURAHAN ||--o{ KAMPUNG : memiliki
    KAMPUNG ||--o{ RW : memiliki
    RW ||--o{ RT : memiliki
    RT ||--o{ WARGA : memiliki