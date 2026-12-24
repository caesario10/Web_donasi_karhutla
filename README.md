[readme_web_donasi_karhutla.md](https://github.com/user-attachments/files/36800610/readme_web_donasi_karhutla.md)
# 🔥 Web Donasi Karhutla (ASAP Ratek)

Website kampanye edukasi dan donasi interaktif untuk penanganan Kebakaran Hutan dan Lahan (Karhutla) di Kalimantan. Proyek ini menggabungkan backend **Flask + SQLite**, integrasi **Chatbot AI**, animasi karakter interaktif, media TV/audio, serta sistem paket donasi dalam satu pengalaman web yang menarik.

---

## ✨ Fitur Utama

- **🤖 Chatbot AI Interaktif (`apisiai.png`)**
  Asisten AI berbasis cloud yang siap menjawab pertanyaan pengunjung seputar dampak asap, Karhutla, edukasi lingkungan, serta informasi seputar program donasi secara real-time. *(Menggunakan API Key yang disimpan aman di file `.env`)*
- **🎮 Mini-Game & Animasi Karakter Interaktif**
  Dilengkapi dengan puluhan sprite dan ekspresi karakter bertema **Air**, **Api**, dan **Tanaman/Bibit** yang dinamis—lengkap dengan animasi cipratan air, asap, masker, hingga interaksi tombol yang responsif menggunakan JavaScript & CSS.
- **📺 Layar TV Edukasi & Audio Latar**
  Menampilkan video kampanye Karhutla (`karhutla.mp4`) di dalam frame TV retro interaktif lengkap dengan musik latar (`close_to_u.mp3`) untuk memperkuat suasana edukasi.
- **💚 Sistem Paket Donasi**
  Pengunjung dapat memilih berbagai paket bantuan sesuai kebutuhan:
  - **Paket Napas** (bantuan masker & kesehatan)
  - **Paket Pemadam** (perlengkapan pemadaman api)
  - **Paket Pohon** (penanaman bibit & reboisasi)
  - **Paket Relawan** (dukungan tim relawan lapangan)
- **🗄️ Database Donasi (SQLite)**
  Data transaksi dan donasi yang terkumpul dicatat secara lokal menggunakan SQLite (`donasi.db`).

---

## 🛠️ Teknologi yang Digunakan

- **Backend:** Python, Flask
- **Database:** SQLite (`donasi.db`)
- **Frontend:** HTML5, CSS3 (`style.css`), JavaScript (`main.js`)
- **Integrasi AI:** API Key eksternal (dikonfigurasi melalui `.env`)
- **Aset Media:** Custom PNG sprites, Video MP4, Audio MP3

---

## 📁 Struktur Folder

```text
ASAP_Ratek/
├── asap.py               # File utama server Flask & API backend
├── donasi.db             # Database SQLite untuk menyimpan data donasi
├── .env                  # File konfigurasi rahasia (API Key) — diabaikan oleh Git
├── .gitignore            # Daftar file yang tidak ikut di-upload ke GitHub
├── static/               # Seluruh aset gambar/sprite karakter, CSS, JS, audio & video
│   ├── main.js           # Logika interaksi, animasi, mini-game & chatbot
│   ├── style.css         # Styling tampilan & animasi UI
│   ├── karhutla.mp4      # Video kampanye edukasi
│   └── close_to_u.mp3    # Musik latar
└── templates/
    └── index.html        # Halaman utama website
```

---

## 🚀 Cara Menjalankan di Lokal

1. **Clone repository ini:**
   ```bash
   git clone https://github.com/caesario10/Web_donasi_karhutla.git
   cd Web_donasi_karhutla
   ```

2. **Install dependensi Python yang diperlukan:**
   ```bash
   pip install flask python-dotenv
   ```
   *(Tambahkan library AI/request lain sesuai yang di-import di `asap.py` jika diperlukan.)*

3. **Buat file `.env` di root folder** dan masukkan API Key kamu:
   ```env
   API_KEY=masukkan_api_key_kamu_di_sini
   ```

4. **Jalankan server Flask:**
   ```bash
   python asap.py
   ```

5. **Buka di browser:**
   Akses `http://127.0.0.1:5000` (atau port yang tertera di terminal).

---

## ⚠️ Catatan Keamanan
File `.env` sengaja tidak disertakan di repository ini melalui `.gitignore` untuk menjaga keamanan API Key. Pastikan kamu selalu menggunakan `.env` sendiri saat menjalankan proyek secara lokal.

---

Dibuat oleh **[caesario10](https://github.com/caesario10)**
