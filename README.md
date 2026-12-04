# Stok Opname

Aplikasi web untuk pengelolaan stok barang dan **stok opname** gudang berbasis **QR Code**.
Dibuat sebagai tugas Proyek Perangkat Lunak (Capstone), Teknik Informatika, Universitas Muhammadiyah Cirebon.

## Fitur

- **Login dengan 3 peran**: Admin, Staff Gudang, dan Karyawan
- **Data barang**: tambah, ubah, hapus, pindah lokasi rak, detail barang
- **QR Code barang**: dibuat otomatis, bisa diunduh satu per satu, terpilih, atau semua
- **Scan barang keluar** memakai kamera HP/laptop
- **Stok opname**: buat sesi opname, scan barang, catat stok fisik, selesaikan, dan hapus sesi
- **Laporan** dan **ekspor data** ke Excel/CSV (termasuk hasil stok opname terbaru)
- **Manajemen akun** pengguna oleh admin

## Teknologi

| Bagian | Yang dipakai |
|---|---|
| Backend | PHP 8.3, Laravel 13 |
| Database | MySQL 8 |
| Frontend | Blade, Tailwind CSS 4, Vite |
| QR Code | simplesoftwareio/simple-qrcode, html5-qrcode (scanner) |
| Ekspor | maatwebsite/excel |

## Cara Menjalankan

Kebutuhan: PHP 8.3+, Composer, Node.js, dan MySQL (misalnya lewat Laragon/XAMPP).

```bash
# 1. Clone dan masuk ke folder
git clone <url-repo-ini>
cd <nama-folder>

# 2. Pasang dependensi
composer install
npm install

# 3. Siapkan konfigurasi
cp .env.example .env
php artisan key:generate
```

4. Buat database bernama `stokopname`, lalu pilih salah satu:
   - **Import** file `database/stokopname.sql` lewat phpMyAdmin (berisi struktur tabel + contoh data barang), atau
   - Jalankan migrasi: `php artisan migrate --seed`

```bash
# 5. Buat akun admin (password diketik di terminal)
php artisan users:create-admin admin

# 6. Hubungkan folder storage dan jalankan
php artisan storage:link
npm run build
php artisan serve
```

Buka `http://127.0.0.1:8000` lalu login dengan akun admin yang dibuat di langkah 5.

> Fitur scan kamera hanya jalan di `localhost` atau lewat HTTPS (aturan keamanan browser).

## Struktur Singkat

```
app/Http/Controllers   Logika halaman (Barang, Opname, Laporan, User, Auth)
app/Exports            Ekspor Excel/CSV
database/migrations    Struktur tabel
database/stokopname.sql  Dump database (tanpa data akun/sesi)
resources/views        Tampilan Blade
routes/web.php         Daftar rute
```

## Catatan

File `.env` (berisi APP_KEY dan kredensial) **tidak** ikut diunggah. Salin dari `.env.example` lalu sesuaikan.
