# Changelog

## 0.4.0 — 7 Des 2026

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

## 0.3.0 — 6 Des 2026

- Gzip, Cache-Control, upload Excel .xlsx, ringkasan validasi, galat per
  jenis, ringkasan per Jenis SDM, kolom Status, cari + paginasi, stepper
  3 langkah, lencana versi dari /health, tombol nonaktif saat proses.
- Dashboard + Modelling + visualisasi 3D dan pemetaan kolom CSV (PR #8).

## 0.2.0 — 6 Des 2026

- Edition 2024, /health baca versi dari Cargo.toml, CI (fmt, clippy,
  test, build release).

## 0.1.0 — 5 Des 2026

- Rilis awal: aplikasi M13 (upload, pemeriksaan 5 jenis kesalahan,
  pembersihan, unduh CSV bersih, data dummy).
