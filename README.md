# LabPinjam

Aplikasi web untuk meminjam alat praktikum di laboratorium. Mahasiswa bisa cek ketersediaan alat dan mengajukan peminjaman. Petugas lab mengelola inventaris, memproses pengajuan, dan mencatat pengembalian.

**Teknologi:** PHP 8.2+, Laravel 12, Blade, dan SQLite. CSS dan JavaScript langsung dimuat dari `public/`, jadi tidak perlu Node.js atau npm.

## Jalankan di Windows

### Pertama kali setelah clone

Buka PowerShell atau terminal VS Code di folder yang berisi file `artisan`. Pastikan PHP, Composer, dan ekstensi `pdo_sqlite` tersedia. Kalau muncul pesan **could not find driver**, jalankan `php --ini` dan aktifkan `extension=pdo_sqlite` di file konfigurasi PHP yang aktif. Buka ulang terminal setelah menyimpan. SQLite menyimpan data di file lokal. Tidak perlu memasang Laragon atau menjalankan Apache dan MySQL.

Di folder hasil clone yang baru, jalankan:

```powershell
composer install
Copy-Item .env.example .env
php artisan key:generate
New-Item database/database.sqlite -ItemType File
php artisan migrate
php artisan lab:admin
```

Saat menjalankan `lab:admin`, isi nama, email, dan kata sandi petugas (minimal 8 karakter). **Tidak ada akun bawaan.** Buat akun mahasiswa lewat halaman **Daftar**. Kedua role memakai halaman **Masuk** yang sama.

### Buka aplikasi

```powershell
php artisan serve
```

Buka [http://127.0.0.1:8000](http://127.0.0.1:8000) atau alamat yang tampil di terminal. Kalau proyek sudah pernah disiapkan, cukup jalankan perintah ini lagi. Jangan timpa `.env` atau buat ulang database. Menghentikan server dengan `Ctrl+C` tidak menghapus data.

## Alur peminjaman

1. **Petugas** menambahkan alat lewat **Daftar alat**. Setiap unit punya kode unik.
2. **Mahasiswa** buka **Katalog alat**, pilih unit yang tersedia, lalu isi keperluan, tanggal pinjam, dan rencana tanggal kembali. Statusnya bisa dilihat di **Peminjaman saya**.
3. Selama statusnya **Menunggu**, mahasiswa bisa edit atau batalkan pengajuan sendiri.
4. **Petugas** buka **Dashboard** untuk menolak pengajuan atau klik **Setujui dan serahkan** saat alat diberikan. Setelah alat kembali, klik **Tandai dikembalikan**.

Alat yang sudah punya riwayat peminjaman tidak bisa dihapus. Unit yang masih dipinjam juga tidak bisa diserahkan ke peminjam lain.

## Struktur kode

| Bagian | Lokasi |
|---|---|
| Alamat halaman dan pembagian akses | [routes/web.php](routes/web.php) dan [Role.php](app/Http/Middleware/Role.php) |
| Login, inventaris, dan peminjaman | [app/Http/Controllers](app/Http/Controllers) |
| Model dan tabel | [app/Models](app/Models) dan [database/migrations](database/migrations) |
| Tampilan dan layout Blade | [resources/views](resources/views) |
| CSS dan JavaScript | [public/css](public/css) dan [public/js](public/js) |

Tabel `peminjaman` menghubungkan akun di `users` dengan unit di `alat`. Middleware `auth` mewajibkan login. Middleware `Role` membedakan akses mahasiswa dan petugas; misalnya, mahasiswa yang buka `/admin/pengajuan` langsung akan mendapat **403**.

## Tes

```powershell
php artisan test
```

Tes menggunakan SQLite di memori, terpisah dari `database/database.sqlite`.

## Unggah source ke GitHub

Buat repo kosong dan set ke **Public** kalau dipakai untuk pengumpulan UAS. Kalau folder belum jadi repo Git, jalankan `git init -b main`. Lalu:

```powershell
git add .
git diff --cached --name-only
git commit -m "Siapkan proyek LabPinjam"
git remote add origin URL_REPO_GITHUB
git push -u origin main
```

Ganti `URL_REPO_GITHUB` dengan URL repo yang dibuat. Sebelum commit, pastikan `.env`, database lokal, foto unggahan, log, dan kata sandi tidak ikut. `.env.example` dan migration perlu ikut supaya proyek bisa disiapkan dari nol.
