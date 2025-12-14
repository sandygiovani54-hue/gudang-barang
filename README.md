# Gudang Barang

Sistem manajemen gudang (warehouse management system) sederhana yang dibangun menggunakan Laravel. Aplikasi ini memungkinkan pengguna untuk mengelola inventaris barang di gudang, termasuk menambah, mengedit, menghapus, dan melihat daftar barang.

## Fitur

- **Manajemen Barang**: Tambah, edit, hapus, dan lihat daftar barang.
- **Autentikasi Pengguna**: Sistem login dan registrasi untuk pengguna.
- **Dashboard**: Halaman utama dengan ringkasan inventaris.
- **Responsive Design**: Antarmuka yang responsif menggunakan Bootstrap.

## Teknologi yang Digunakan

- **Framework**: Laravel (PHP)
- **Database**: MySQL (atau sesuai konfigurasi)
- **Frontend**: Blade Templates, Bootstrap, Vite untuk asset bundling
- **Testing**: PHPUnit

## Persyaratan Sistem

- PHP >= 8.1
- Composer
- Node.js & npm (untuk Vite)
- MySQL atau database lain yang didukung Laravel

## Instalasi

1. **Clone Repository**:
   ```bash
   git clone https://github.com/sandygiovani54-hue/gudang-barang.git
   cd gudang-barang
   ```

2. **Install Dependencies**:
   ```bash
   composer install
   npm install
   ```

3. **Konfigurasi Environment**:
   - Salin file `.env.example` ke `.env`:
     ```bash
     cp .env.example .env
     ```
   - Edit `.env` untuk mengatur database dan konfigurasi lainnya.

4. **Generate Application Key**:
   ```bash
   php artisan key:generate
   ```

5. **Jalankan Migrasi Database**:
   ```bash
   php artisan migrate
   ```

6. **Seed Database (Opsional)**:
   ```bash
   php artisan db:seed
   ```

7. **Build Assets**:
   ```bash
   npm run build
   ```

8. **Jalankan Server**:
   ```bash
   php artisan serve
   ```
   Aplikasi akan berjalan di `http://localhost:8000`.

## Penggunaan

- Akses halaman utama untuk melihat dashboard.
- Navigasi ke bagian "Items" untuk mengelola barang.
- Gunakan fitur autentikasi untuk login/register jika diperlukan.

## Struktur Proyek

- `app/Models/`: Model Eloquent (Item, User)
- `app/Http/Controllers/`: Controller untuk logika aplikasi
- `database/migrations/`: Migrasi database
- `resources/views/`: Template Blade
- `routes/web.php`: Definisi rute

## Testing

Jalankan test dengan:
```bash
php artisan test
```

## Kontribusi

Jika ingin berkontribusi:
1. Fork repository ini.
2. Buat branch fitur baru.
3. Commit perubahan.
4. Push ke branch Anda.
5. Buat Pull Request.

## Lisensi

Proyek ini menggunakan lisensi MIT. Lihat file LICENSE untuk detail lebih lanjut.

## Kontak

Jika ada pertanyaan, hubungi [sandygiovani54@gmail.com](mailto:sandygiovani54@gmail.com).
