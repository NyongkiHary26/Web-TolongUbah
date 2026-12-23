# TolongUbah

![Logo TolongUbah](assets/logo.png)

**TolongUbah** adalah aplikasi web *all-in-one* berbasis *browser* untuk mengolah PDF, mengonversi dokumen ke Markdown (`.md`), dan melakukan transkripsi audio/video ke teks. Seluruh pemrosesan dilakukan langsung di perangkat pengguna (*client-side*) sehingga berkas tetap aman tanpa perlu diunggah ke server.

## Fitur Utama

### Audio & Transkripsi
- **Rekam Langsung:** Dikte suara lewat mikrofon dan tampilkan teks secara *real-time*.
- **Transkrip Audio/Video:** Unggah rekaman untuk diubah menjadi teks (menggunakan Whisper di *browser*) dengan opsi salin atau unduh ke `.txt`.

### Konversi Dokumen
- **PDF ke Word:** Ekstraksi teks per baris dari PDF ke format `.docx`.
- **Word ke PDF:** Render dokumen `.docx` menjadi PDF ukuran A4.
- **Dokumen ke Markdown (`.md`):** Konversi berbagai format (PDF, Word, Excel, CSV, PPT, HTML, dan TXT) dalam satu menu.

### Manajemen & Alat PDF
- **Atur:** Gabung, pisah, dan susun ulang halaman PDF.
- **Optimalkan:** Kompresi dan optimasi ukuran berkas.
- **Edit:** Penambahan elemen dan anotasi dasar.
- **Keamanan:** Pengelolaan proteksi dan privasi dokumen.
- **AI & Teks:** Pengolahan lanjutan teks hasil ekstraksi atau transkrip.
- **Alur Kerja:** Rangkaian proses konversi beruntun.

## Struktur Proyek

```text
tolong-ubah/
├── index.html          # Seluruh antarmuka dan logika aplikasi (single-page)
├── assets/
│   ├── logo.png        # Logo utama TolongUbah
│   └── favicon.ico     # Ikon tab browser
├── README.md           # Dokumentasi proyek
└── .gitignore
```

## Cara Menjalankan Secara Lokal

1. *Clone* repositori ini:
   ```bash
   git clone [https://github.com/](https://github.com/)<username-github-kamu>/tolong-ubah.git
   ```
2. Masuk ke direktori proyek:
   ```bash
   cd tolong-ubah
   ```
3. Buka `index.html` langsung di *browser*, atau jalankan lewat *Live Server* di VS Code agar fitur mikrofon dan pemuatan *script* berjalan optimal.

## Privasi & Performa

- Semua berkas diproses secara lokal di memori *browser* perangkat Anda.
- Untuk berkas audio/video berdurasi panjang, proses transkripsi dengan Whisper mungkin membutuhkan waktu dan memori lebih besar tergantung spesifikasi perangkat.

## Lisensi

Proyek ini dikembangkan untuk tujuan produktivitas dan pembelajaran.