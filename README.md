# 🤖 Telegram Transaction Bot with n8n & Google Sheets

[![n8n](https://img.shields.io/badge/Workflow-n8n-FF6D5B?style=for-the-badge&logo=n8n)](https://n8n.io)
[![Telegram](https://img.shields.io/badge/Bot-Telegram-26A5E4?style=for-the-badge&logo=telegram)](https://telegram.org)
[![Google Sheets](https://img.shields.io/badge/Database-Google%20Sheets-34A853?style=for-the-badge&logo=google-sheets)](https://google.com/sheets)

Bot asisten transaksi otomatis yang dibangun menggunakan **n8n** sebagai orkestrator alur kerja. Bot ini mengelola percakapan berurutan (*state-machine*) untuk menangani pemesanan produk dari awal hingga instruksi pembayaran, serta mencatat seluruh data transaksi ke Google Sheets secara real-time.

---

## 🚀 Fitur Utama
- **Stateful Conversation**: Menggunakan sistem "State Machine" untuk mengingat posisi percakapan pengguna (Nama -> Pilih Produk -> Qty).
- **Automated Calculation**: Perhitungan total harga otomatis menggunakan JavaScript di dalam workflow.
- **Instant Data Logging**: Setiap transaksi yang berhasil langsung tersimpan ke Google Sheets.
- **Scalable Infrastructure**: Dihosting di VPS menggunakan Docker dan diekspos dengan aman melalui tunnel HTTPS.

## 🛠️ Arsitektur Teknologi
* **n8n**: Mesin otomasi untuk logika workflow.
* **Telegram Bot API**: Antarmuka interaksi pengguna.
* **Google Sheets API**: Sebagai database utama dan pelacak status (state tracker).
* **Docker**: Kontainerisasi aplikasi di VPS.
* **JavaScript**: Logika kalkulasi harga di dalam node Code n8n.

## 📋 Alur Kerja (Workflow Logic)
1.  **Trigger**: Mendengarkan pesan masuk dari Telegram.
2.  **State Lookup**: Memeriksa status terakhir pengguna di Google Sheets.
3.  **Dynamic Routing**: Mengarahkan percakapan berdasarkan status (Input Nama, Pilih Produk, atau Input Qty).
4.  **Processing**: Menghitung total harga berdasarkan pilihan produk.
5.  **Finalization**: Mengirim ringkasan pembayaran dan menyimpan data ke database transaksi.

## ⚙️ Cara Instalasi
1.  **Import Workflow**:
    - Download file `n8n_workflow.json` dari repositori ini.
    - Buka panel n8n kamu, pilih **Import from File**.
2.  **Konfigurasi Credentials**:
    - Hubungkan **Telegram API** (Gunakan token dari @BotFather).
    - Hubungkan **Google Sheets OAuth2** (Gunakan Client ID dari Google Cloud Console).
3.  **Setup Google Sheets**:
    - Buat sheet dengan kolom: `chat_id`, `state`, `temp_nama`, `temp_produk`.
    - Buat sheet transaksi dengan kolom: `Nama`, `Produk`, `Qty`, `Total`.
4.  **Activate**: Klik tombol **Active** di pojok kanan atas n8n.

---

## 📸 Dokumentasi
<img width="1817" height="925" alt="image" src="https://github.com/user-attachments/assets/f3e61f33-f39c-44ac-89c5-af5bfcfd6e74" />


---
**Developed with ❤️ by [ArdiantoN19](https://github.com/ArdiantoN19)**
