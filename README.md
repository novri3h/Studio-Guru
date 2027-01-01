# 🎓 Studio Guru — Studio Pembelajaran Digital untuk Guru

> Aplikasi web all-in-one untuk guru: buat materi, rancang kuis, rekap nilai siswa, dan cetak dokumen — dalam satu tempat.

<img width="959" height="485" alt="Screenshot 2026-12-30 220607" src="https://github.com/user-attachments/assets/2f2ae978-143e-466b-a6de-d920ff5cc67b" />

🔗 **Live Demo:** https://novri3h.github.io/Studio-Guru/
📦 **Repo:** https://github.com/novri3h/Studio-Guru

## 📌 Tentang Proyek

**Studio Guru** (sebelumnya bernama *Studio Pembelajaran*) adalah web app berbasis browser yang membantu guru mengelola seluruh alur pembelajaran secara digital. Aplikasi ini bersifat **offline-first** — semua data tersimpan di perangkat (localStorage) dan dapat di-backup/restore kapan saja.

- **Tagline:** "Siap mengajar hari ini?"
- **Target:** Guru PAUD–SMA
- **Prinsip:** Kurikulum Merdeka, sederhana, tanpa perlu server

## 👥 Usser Pengguna
Terdapat 3 User: Admin, Guru, Kepala sekolah  --> Untuk password Login - "password"

## 🧭 Navigasi Aplikasi (Sidebar)

### Menu Utama
| Ikon | Menu | Fungsi |
|---|---|---|
| 🏠 | **Dashboard** | Ringkasan pembelajaran & panduan cepat |
| 📚 | **Editor Materi** | Buat & edit materi ajar (bisa dicetak) |
| 📝 | **Pembuat Kuis** | Rancang kuis/latihan dengan berbagai jenis soal |
| 📊 | **Rekap Nilai** | Catat & pantau nilai siswa |
| 🖨️ | **Cetak Dokumen** | Cetak materi, soal, atau rekap nilai |

### Menu Pengaturan
| Ikon | Menu | Fungsi |
|---|---|---|
| ⚙️ | **Identitas & Pengaturan** | Atur identitas guru, sekolah, & default pembelajaran |
| 💾 | **Backup Data** | Ekspor seluruh data ke file |
| 📥 | **Restore Data** | Impor kembali data dari file backup |

## 📊 Dashboard

### Kartu Metrik (4 KPI)
| Kartu | Ikon | Contoh Nilai |
|---|---|---|
| Materi Tersimpan | 📚 | 1 |
| Kuis Dibuat | 📝 | 1 |
| Total Siswa | 👥 | 8 |
| Rata-rata Nilai | 📊 | 80 |

### Banner Sambutan
> 👋 **Selamat Datang, Tri Hartono!**
> Dari **MERDEKA** • Siap mengajar hari ini?

### 📋 Pengaturan Pembelajaran Aktif
Menampilkan konfigurasi yang sedang dipakai, misalnya:
- **Jenjang:** SMP
- **Kelas:** Kelas 7
- **Semester:** Semester 1
- **Mata Pelajaran:** Matematika

### 💡 Panduan Cepat (5 Langkah)
1. Atur identitas & pengaturan pembelajaran di menu **Pengaturan**.
2. Buat materi di **Editor Materi** — bisa diedit dan dicetak.
3. Buat kuis/latihan di **Pembuat Kuis** dengan berbagai jenis soal.
4. Catat nilai siswa di **Rekap Nilai** setelah kuis dikerjakan.
5. Cetak atau ekspor dokumen di menu **Cetak Dokumen**.

## 📚 Editor Materi

Form pembuatan materi ajar:

| Field | Tipe |
|---|---|
| Judul Materi * | Text input |
| Mata Pelajaran | Select |
| Kelas | Select |
| Semester | Select (1, 2) |
| Tujuan Pembelajaran * | Textarea |
| Isi Materi | Rich text (contenteditable) |

**Tombol:** `+ Materi Baru` · `💾 Simpan` · `✏️ Edit` · `🗑️ Hapus`

## 📝 Pembuat Kuis

Form rancangan kuis/latihan:

| Field | Tipe / Opsi |
|---|---|
| Judul Kuis * | Text input |
| Mata Pelajaran | Select |
| Kelas | Select |
| Semester | Select (1, 2) |
| Jumlah Soal | Chip group: 5 · 10 · 15 · 20 |
| Jenis Soal | Chip group: Pilihan Ganda · Isian Singkat · Benar/Salah · Essay |
| Tingkat Kesulitan | Chip group: Mudah · Sedang · Sulit · Campuran |
| KKM (Kriteria Ketuntasan Minimal) | Number input |

**Panel pendukung:** 📋 Daftar Soal (dengan penghitung jumlah) · 📂 Kuis Tersimpan
**Tombol:** `+ Kuis Baru` · `Tambah Soal` · `💾 Simpan Kuis`

## 📊 Rekap Nilai

- 👥 **Daftar Siswa**
- Tombol: `+ Tambah Siswa` · `Input Nilai Siswa` · `💾 Simpan Semua`
- Digunakan untuk mencatat nilai setelah kuis dikerjakan dan memantau rata-rata kelas.

## 🖨️ Cetak Dokumen

Menyatukan seluruh output dalam format siap cetak:
- Cetak **materi** pembelajaran
- Cetak **soal/kuis**
- Cetak **rekap nilai** siswa

## ⚙️ Identitas & Pengaturan

### Identitas
- Nama Guru (contoh: Tri Hartono)
- Identitas Sekolah

### 🎓 Pengaturan Pembelajaran (Default)
| Field | Opsi |
|---|---|
| Jenjang | PAUD · SD · SMP · SMA |
| Kelas | Dinamis sesuai jenjang |
| Semester | 1 · 2 |
| Mata Pelajaran | Dinamis sesuai jenjang |
| Jumlah Soal Default | 5 · 10 · 15 · 20 |
| Jenis Soal Default | Pilihan Ganda · Isian · Benar/Salah · Essay |
| Tingkat Kesulitan Default | Mudah · Sedang · Sulit · Campuran |

### 📚 Daftar Mata Pelajaran per Jenjang
| Jenjang | Mata Pelajaran |
|---|---|
| **PAUD** | Tematik, Agama, Bahasa, Seni |
| **SD** | Bahasa Indonesia, Matematika, IPAS, Pendidikan Pancasila, Bahasa Inggris, SBdP, PJOK |
| **SMP** | Matematika, Bahasa Indonesia, Bahasa Inggris, IPA, IPS, Pendidikan Pancasila, Seni Budaya, PJOK, Informatika |
| **SMA** | Matematika, Bahasa Indonesia, Bahasa Inggris, Fisika, Kimia, Biologi, Sejarah, Ekonomi, Sosiologi, Geografi, Pendidikan Pancasila, Informatika |

## ✨ Fitur Unggulan

1. **All-in-One Studio** — Materi, kuis, nilai, dan cetak dalam satu aplikasi.
2. **Offline-First** — Data tersimpan lokal (localStorage), tanpa perlu akun/server.
3. **Backup & Restore** — Amankan data lewat ekspor/impor file.
4. **Fleksibel Jenjang PAUD–SMA** — Mapel & kelas menyesuaikan jenjang.
5. **4 Jenis Soal** — Pilihan Ganda, Isian Singkat, Benar/Salah, Essay.
6. **Kontrol Kesulitan & KKM** — Atur tingkat kesulitan dan standar ketuntasan.
7. **Siap Cetak** — Output dokumen langsung untuk kelas.
8. **Ramah Kurikulum Merdeka** — Alur kerja sesuai praktik guru.
9. **Hasil nilai** — bisa dikirim ke WA walimurid.
10. **Bisa langsung Print soal dan materi**.

## 🎨 Desain UI/UX

- **Layout:** Sidebar navigasi + area konten (SPA, single-page app)
- **Gaya:** Modern, card-based, rounded corners, emoji sebagai ikon
- **Aksen warna:** Diatur via CSS variable (`--accent`)
- **Responsif:** Menyesuaikan layar desktop & tablet

## 🛠️ Tech Stack

- **HTML5** (satu file `index.html`)
- **CSS3** (custom properties / variabel tema)
- **JavaScript** vanilla (logika SPA, CRUD, cetak)
- **Penyimpanan:** `localStorage` (backup/restore via file)
- **Hosting:** GitHub Pages


## 🚀 Cara Menggunakan

1. Buka https://novri3h.github.io/Studio-Guru/
2. Login berdasarkan peranan dan untuk password isi dengan **"password"**.
3. Masuk ke **⚙️ Identitas & Pengaturan** → isi nama & pilih jenjang/kelas/mapel.
4. Buat materi di **📚 Editor Materi**.
5. Rancang kuis di **📝 Pembuat Kuis**.
6. Catat nilai siswa di **📊 Rekap Nilai**.
7. Cetak dokumen lewat **🖨️ Cetak Dokumen**.
8. Rutin **💾 Backup Data** agar aman.

## 📄 Lisensi

[![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/) [![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)

## Credit
> 𝕋𝕣𝕚 𝕙𝕒𝕣𝕥𝕠𝕟𝕠


[![My Blogs](https://img.shields.io/badge/Blogger-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://bit.ly/M-UMKM) [![Tik Tok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@_.n.a.d_) [![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/semut.nunggings/) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/nadhif.studio/) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://www.twitter.com/@ThE_dUduLs/)
