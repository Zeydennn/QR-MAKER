# Flowchart Aplikasi QR-Maker

Flowchart berikut merupakan gambaran alur utama aplikasi berdasarkan source code `QR.py`. Periksa kembali dan sesuaikan jika alur program berubah.

```mermaid
flowchart TD
    A([Mulai]) --> B[Menjalankan aplikasi QR-Maker]
    B --> C[Menampilkan jendela dan antarmuka]
    C --> D[Pengguna memilih jenis konten]
    D --> E[Pengguna mengisi data]
    E --> F[Pengguna mengatur desain QR]
    F --> G{Data sudah tersedia?}
    G -- Belum --> H[Menampilkan petunjuk atau menunggu input]
    H --> E
    G -- Sudah --> I[Menyusun data sesuai jenis konten]
    I --> J[Membuat kode QR]
    J --> K[Menampilkan pratinjau dan kualitas]
    K --> L{Pengguna memilih tindakan}
    L -- Ubah input/desain --> E
    L -- Unduh --> M[Memilih format PNG atau JPG]
    M --> N[Menyimpan gambar QR]
    N --> O([Selesai / kembali menggunakan aplikasi])
    L -- Hapus semua --> P[Mengosongkan input dan pratinjau]
    P --> E
```

## Keterangan
1. Aplikasi dijalankan dan menampilkan jendela utama.
2. Pengguna memilih salah satu jenis konten: URL, teks, Wi-Fi, atau email.
3. Pengguna memasukkan data dan dapat mengatur warna serta bingkai.
4. Program menyusun data berdasarkan jenis konten, lalu membuat QR.
5. Hasil QR ditampilkan pada bagian pratinjau.
6. Pengguna dapat mengunduh QR atau menghapus seluruh input.

**Catatan:** Flowchart ini adalah ringkasan alur utama, bukan pengganti pembacaan source code. Perilaku detail seperti validasi input, penjadwalan pembaruan, dan penanganan dialog penyimpanan tetap mengikuti implementasi di `QR.py`.
