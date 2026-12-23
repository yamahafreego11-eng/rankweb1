# Sistem Pendataan Kuota & Multi-Toko

Aplikasi web satu-file (`index.html`) untuk pencatatan kuota pembelian berbasis **NIK** / **No. KK** / **NIK+KK**, isolasi data per toko, batas pembelian **per hari** atau **per minggu**, pilihan aksi kelebihan batas (**Antrean Rollover** atau **Tolak Transaksi**), ekspor CSV, serta sinkronisasi dua arah dengan **Google Spreadsheet** melalui **Google Apps Script** (`Code.gs`).

## Struktur File
- `index.html` — Aplikasi web utama (responsif HP & desktop).
- `Code.gs` — Skrip Google Apps Script lengkap (`doGet`, `doPost`, `sync`, `pull`, `LockService`).
- `README.md` — Panduan deployment & konfigurasi.

## Langkah 1: Setup Google Spreadsheet & Apps Script
1. Buka [Google Sheets](https://sheets.google.com) dan buat spreadsheet baru (misal: `DB Kuota KDMP`).
2. Klik **Extensions** → **Apps Script**.
3. Hapus kode bawaan, lalu salin isi `Code.gs` ke editor.
4. Klik **Deploy** → **New deployment** → pilih tipe **Web app**.
   - **Execute as:** Me
   - **Who has access:** Anyone
5. Klik **Deploy**, izinkan akses, lalu salin **Web app URL** (`https://script.google.com/macros/s/.../exec`).

## Langkah 2: Upload ke GitHub Pages
1. Buat repository baru di GitHub (misal `kuota-kdmp`).
2. Klik **Add file** → **Upload files**, unggah `index.html` (tidak wajib mengunggah `.nojekyll`).
3. Klik **Commit changes**.
4. Buka **Settings** → **Pages** → **Source**: **Deploy from a branch** → pilih `main` dan `/ (root)` → **Save**.
5. Tunggu 1–2 menit hingga situs aktif di `https://<username>.github.io/<nama-repo>/`.

## Langkah 3: Hubungkan & Uji
1. Login sebagai **Super Admin** (`superadmin` / `admin123` — ganti password setelah uji coba).
2. Buka tab **Pengaturan Spreadsheet**, tempel **Web app URL**, klik **Simpan URL**.
3. Klik **Sinkron** untuk mengirim data awal ke 5 sheet (`Transaksi`, `Pelanggan`, `Produk`, `Antrean_Rollover`, `Users`).
4. Di HP atau browser lain, login lalu klik **Tarik** (atau otomatis saat login bila URL sudah tersimpan).
