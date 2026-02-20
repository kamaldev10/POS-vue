# 📦 KasirPOS - Offline-First PWA Point of Sale

![Vue.js](https://img.shields.io/badge/Vue.js-3.x-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.x-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

**KasirPOS** adalah aplikasi Point of Sale (POS) berbasis web modern yang dirancang khusus untuk operasional kasir dengan kecepatan tinggi. Dibangun dengan arsitektur **Offline-First**, aplikasi ini dapat diinstal di Desktop (PWA), berjalan 100% tanpa koneksi internet, dan dioptimalkan penuh untuk penggunaan _keyboard-centric_ (tanpa mouse).

---

## ✨ Fitur Unggulan

### ⚡ Transaksi Super Cepat (Keyboard-Centric)

Dioptimalkan agar kasir tidak perlu menyentuh mouse. Didukung _global hotkeys_ untuk navigasi, pencarian barang, hingga proses pembayaran.

### 🔌 Integrasi Perangkat Keras Langsung

- **Barcode Scanner:** Menangkap input secara otomatis dari _hardware scanner_ (HID).
- **Thermal Printer (ESC/POS):** Mencetak struk secara instan tanpa dialog print bawaan OS menggunakan **Web Serial API**.

### 📦 Manajemen Stok & Multi-Satuan (UOM)

- Mendukung penjualan barang dengan berbagai satuan (Eceran, Pack, Dus) dengan harga dan nilai konversi otomatis.
- Fitur Harga Grosir (kuantitas berjenjang).
- Stok berkurang secara presisi pada _base unit_ (satuan terkecil).

### 📴 Offline-First & Keamanan Data

- Seluruh data (produk, transaksi, riwayat) disimpan secara lokal di dalam browser menggunakan **IndexedDB (Dexie.js)**.
- Fitur Export/Import database dalam format JSON untuk _backup_ mandiri.

---

## 🛠️ Tech Stack

- **Framework:** Vue 3 (Composition API) + TypeScript
- **State Management:** Pinia
- **Database Lokal:** Dexie.js (IndexedDB)
- **Styling:** Tailwind CSS
- **PWA Capabilities:** Vite PWA Plugin
- **Icons:** Lucide Vue Next

---

## ⌨️ Daftar Shortcut Keyboard

Aplikasi ini mendengarkan instruksi keyboard secara global untuk mempercepat alur kerja:

| Tombol        | Fungsi / Aksi  | Deskripsi                                                 |
| :------------ | :------------- | :-------------------------------------------------------- |
| **`F2`**      | Fokus Scanner  | Mengarahkan kursor kembali ke input _hidden_ barcode.     |
| **`F3`**      | Ubah Satuan    | Mengganti satuan item yang disorot (misal: Pcs -> Dus).   |
| **`F5`**      | Cari Manual    | Membuka popup pencarian barang berdasarkan nama.          |
| **`F10`**     | Bayar          | Membuka dialog pembayaran dan fokus ke input nominal.     |
| **`F12`**     | Simpan & Cetak | Menyelesaikan transaksi dan mengirim perintah ke printer. |
| **`+` / `-`** | Ubah Qty       | Menambah atau mengurangi kuantitas item yang disorot.     |
| **`DEL`**     | Hapus Item     | Menghapus baris item dari tabel transaksi.                |
| **`ESC`**     | Batal / Tutup  | Menutup dialog modal atau membatalkan transaksi.          |

---

## 📂 Struktur Direktori Utama

```text
src/
├── assets/          # CSS global & static assets
├── components/      # Reusable UI (Buttons, Modals) & POS spesific components
├── composables/     # Vue composables (useKeyboard, useScanner)
├── db/              # Konfigurasi Dexie.js & definisi Skema Database
├── layouts/         # Layout utama (MainLayout)
├── services/        # Logic hardware (PrinterService via Web Serial API)
├── stores/          # Pinia state (cartStore, productStore)
├── types/           # Deklarasi TypeScript Interface (Models)
├── utils/           # Helper (Currency formatter, date formatter)
├── views/           # Halaman utama (POS, Dashboard, Inventory)
├── App.vue          # Root component
└── main.ts          # Entry point aplikasi
```

---

## 🚀 Panduan Instalasi & Pengembangan

Prasyarat
Pastikan Anda telah menginstal Node.js (versi 18+) dan npm di komputer Anda.

1. Clone Repositori
   Bash
   git clone [https://github.com/username-anda/kasir-pwa-offline.git](https://github.com/username-anda/kasir-pwa-offline.git)
   cd kasir-pwa-offline
2. Instal Dependensi
   Bash
   npm install
3. Jalankan Mode Pengembangan (Development)
   Bash
   npm run dev
   Aplikasi akan berjalan di http://localhost:5173. Buka di browser berbasis Chromium (Chrome/Edge) untuk dukungan fitur Web Serial API yang optimal.

4. Build untuk Produksi (PWA)
   Bash
   npm run build
   Perintah ini akan mengompilasi aplikasi dan men-generate Service Workers untuk kapabilitas offline dan instalasi PWA.

---

## 🖨️ Catatan Penggunaan Printer (ESC/POS)

Saat pertama kali menekan tombol cetak (F12), browser akan memunculkan prompt keamanan yang meminta izin akses ke Port Serial/USB. Pastikan Printer Thermal Anda sudah menyala dan terhubung melalui USB. Pilih port printer tersebut pada dialog browser.
