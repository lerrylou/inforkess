# Changelog

Semua perubahan penting di repo ini dicatat di sini. Formatnya mengikuti
[Keep a Changelog](https://keepachangelog.com/id/1.1.0/).

## [0.4.0] - 2026-12-07

### Ditambahkan

- Alur interaktif 4 langkah (Unggah Data, Periksa Kualitas, Bersihkan,
  Dashboard M14 & Unduh): tiap langkah tombol nyata yang menjalankan
  aksinya, status nyata dari state data, langkah tanpa prasyarat nonaktif.
- Dashboard M14 (layar baru): kartu ringkasan, grafik perbandingan per
  jenis SDM / fasilitas / provinsi, 5 provinsi tertinggi dan 5 terendah,
  tabel mengikuti filter, filter interaktif provinsi / jenis SDM /
  fasilitas yang menghitung ulang semuanya. Sumber data: data bersih
  aktif, atau data contoh yang dibersihkan server kalau belum ada.
- Laporan Analisis (layar baru): analisis deskriptif dari data bersih
  aktif (total, rata-rata per provinsi, pangsa per SDM, tertinggi /
  terendah, distribusi fasilitas, kesimpulan), tombol Cetak / Simpan
  sebagai PDF lewat cetak browser.
- Endpoint baru `GET /api/bersihkan-contoh-json` (JSON hasil bersih data
  contoh) + 2 tes baru.

## [0.3.0] - 2026-12-06

### Ditambahkan

- Kompresi gzip untuk halaman utama (31.978 byte jadi 8.633 byte) dan
  header Cache-Control.
- Upload file Excel (.xlsx, sheet pertama) di endpoint multipart.
- Ringkasan validasi (total baris, baris valid, baris bermasalah,
  persentase valid), galat per jenis, kolom Status di tabel, dan paginasi
  50 baris per halaman.
- Pemetaan Kolom untuk CSV yang headernya bukan kolom standar (PR #5).
- Dashboard (4 KPI, donat skor kualitas, galat per jenis, agregat per
  provinsi, status pipeline), Modelling (alur ETL 5 tahap, ERD, toggle
  aturan validasi), dan Visualisasi 3D (Three.js, putar/zoom/tooltip,
  peringkat) (PR #8).

## [0.2.0] - 2026-12-06

### Ditambahkan

- CI GitHub Actions: fmt, clippy, test, build release.
- Profil release: opt-level 3, LTO, codegen-units 1, strip (binary lebih
  kecil).

### Diubah

- Edition Rust 2021 ke 2024, versi 0.1.0 ke 0.2.0.

## [0.1.0] - 2026-12-05

### Ditambahkan

- Rewrite aplikasi Streamlit Python Kelompok 1 ke Rust (Axum + Tokio)
  sebagai satu binary.
- Periksa kualitas data (5 jenis kesalahan), bersihkan satu klik dengan
  3 strategi nilai kosong, unduh CSV bersih, dan buat data dummy dengan
  dokumentasi kesalahan.
