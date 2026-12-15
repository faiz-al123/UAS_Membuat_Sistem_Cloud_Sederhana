# ☁️ Mini Drive — Shared Cloud Storage

**Mini Drive** adalah aplikasi penyimpanan awan (_cloud storage_) ringan berbasis web yang dirancang untuk mendemonstrasikan implementasi konsep dasar **Cloud Computing** (_Broad Network Access_, _Resource Pooling_, dan _Software as a Service_). Aplikasi ini memungkinkan berbagai perangkat (Desktop & Mobile) mengunggah, melihat pratinjau file secara langsung, dan berbagi tautan unduhan melalui internet tanpa memerlukan sistem autentikasi yang rumit.

---

## ✨ Fitur Utama

- **🌐 Ruang Penyimpanan Bersama (Tanpa Login):** Akses langsung untuk mengunggah dan mengelola file secara kolaboratif.
- **👁️ Pratinjau Langsung Semua Tipe File (_Inline Preview_):**
  - **Gambar:** `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.svg` (tampil langsung sebagai _thumbnail_ dan layar penuh).
  - **Dokumen:** `.pdf` (dirender langsung di peramban) dan Microsoft Word `.docx` (dikonversi ke HTML menggunakan `mammoth.js`).
  - **Media:** Pemutar langsung untuk video (`.mp4`, `.webm`, `.mov`) dan audio (`.mp3`, `.wav`, `.m4a`).
  - **Teks & Kode Sumber:** `.txt`, `.md`, `.json`, `.js`, `.py`, `.html`, `.css`, `.csv`, `.sql`, dll.
- **📱 Desain Responsif (Desktop & Mobile):** Tata letak _grid_ kartu adaptif yang nyaman digunakan baik pada layar komputer maupun ponsel pintar.
- **🔗 Berbagi Tautan Langsung (_Direct Share Link_):** Salin URL unduhan langsung untuk dibagikan melalui pesan instan atau media sosial.
- **🚀 Publikasi Instan via Cloudflare Tunnel:** Dapat diakses secara publik melalui protokol HTTPS yang aman tanpa memerlukan konfigurasi _port forwarding_ pada router.

---

## 🛠️ Teknologi yang Digunakan

- **Backend:** Node.js, Express.js, Multer (manajemen unggahan file)
- **Frontend:** HTML5, CSS3 (Responsive Grid & Modal), Vanilla JavaScript, Mammoth.js
- **Networking / Tunneling:** Cloudflare Tunnel (`cloudflared`)

---

## 📋 Prasyarat Sistem

Sebelum menginstal dan menjalankan proyek ini, pastikan perangkat Anda telah terpasang:

1. **Node.js (versi LTS)** — [Unduh di nodejs.org](https://nodejs.org/)
2. **Git** — [Unduh di git-scm.com](https://git-scm.com/)
3. **Cloudflare Tunnel (`cloudflared`)** — Instal melalui PowerShell/Terminal Windows:
   ```powershell
   winget install --id Cloudflare.cloudflared
   ```
   _(Tutup dan buka kembali jendela terminal setelah proses instalasi selesai)._

---

## 🚀 Panduan Instalasi & Konfigurasi

### 1. Clone Repositori

Unduh kode sumber proyek ini ke komputer lokal Anda:

```powershell
git clone https://github.com/faiz-al123/UAS_Membuat_Sistem_Cloud_Sederhana.git
cd mini-cloud
```

### 2. Instal Dependensi

Instal seluruh paket modul Node.js yang dibutuhkan oleh server:

```powershell
npm install
```

### 3. Siapkan Folder Penyimpanan

Pastikan direktori `uploads` tersedia di dalam folder proyek:

```powershell
mkdir uploads -Force
```

---

## ▶️ Cara Menjalankan & Publikasi ke Internet

Untuk mengoperasikan layanan agar dapat diakses oleh perangkat lain melalui internet, buka **dua jendela terminal** pada direktori proyek (`mini-cloud`):

### Terminal 1 — Menjalankan Server Lokal

```powershell
node server.js
```

Server akan aktif dan berjalan pada alamat `http://localhost:3000`.

### Terminal 2 — Membuka Akses Publik (Cloudflare Tunnel)

```powershell
cloudflared tunnel --url http://localhost:3000
```

Tunggu hingga muncul log `Registered tunnel connection` dan salin tautan publik berakhiran **`.trycloudflare.com`** yang tampil di terminal (contoh: `https://nama-acak.trycloudflare.com`). Bagikan tautan tersebut ke perangkat lain untuk mulai mengakses **Mini Drive**.

---

## 📂 Struktur Direktori

```text
mini-cloud/
├── public/
│   └── index.html      # Antarmuka pengguna responsif & logika pratinjau file
├── uploads/            # Direktori penyimpanan fisik file yang diunggah
├── package.json        # Daftar dependensi dan metadata proyek
├── server.js           # Server Express.js & API manajemen file
└── README.md           # Dokumentasi proyek
```

---

## 🛑 Menghentikan Layanan

Untuk mematikan server dan menutup akses publik setelah selesai digunakan, tekan **`Ctrl + C`** pada kedua jendela terminal secara berurutan.
