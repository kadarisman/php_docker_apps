# PHP Docker Apps - Multi-Environment Starter

Environment Docker ini dirancang untuk menjalankan berbagai proyek PHP (terutama PHP 7.3 dan PHP 8.2) secara bersamaan dalam satu wadah server web Nginx. Environment ini sudah dilengkapi dengan MariaDB dan PostgreSQL.

## 🚀 Fitur

- **PHP 7.3 FPM** (untuk proyek-proyek lama)
- **PHP 8.2 FPM** (untuk proyek-proyek baru)
- **Nginx** sebagai Web Server dengan routing port cerdas
- **MariaDB** (port 3306)
- **PostgreSQL** (port 5432)
- **Composer** terintegrasi

## 📂 Struktur Folder

- `app/` - Letakkan seluruh proyek kode/aplikasi Anda di sini.
- `db/` - Penyimpanan otomatis untuk data MariaDB (Jangan dihapus).
- `pgdata/` - Penyimpanan otomatis untuk data PostgreSQL (Jangan dihapus).
- `nginx.conf` - Konfigurasi routing Nginx.
- `php.ini` - Konfigurasi standar PHP yang akan dipakai (seperti memori dan zona waktu).

## ⚙️ Petunjuk Penggunaan

### 0. Setelah Clone (Penting)

Karena repositori ini bertindak sebagai wadah (wrapper) environment, **sangat disarankan** untuk menghapus folder `.git` bawaannya setelah Anda melakukan *clone*. Tujuannya agar konfigurasi Git dari *starter environment* ini tidak bentrok dengan *repository* proyek-proyek Anda yang akan diletakkan di dalam folder `app/`.

Jalankan perintah berikut di dalam folder ini:
```bash
rm -rf .git
```

### 1. Persiapan Awal

Sebelum menjalankan server untuk pertama kalinya, pastikan Anda membuat folder-folder berikut jika belum ada:

```bash
mkdir db pgdata
```

*(Note: Folder `app/` untuk kode Anda, `db/` untuk MariaDB, dan `pgdata/` untuk PostgreSQL)*

### 1. Menjalankan Server

Pertama kali atau jika ada perubahan pada file konfigurasi (seperti Dockerfile atau php.ini), jalankan perintah berikut untuk mem-build dan menjalankan container di *background*:

```bash
docker-compose up -d --build
```

Jika tidak ada perubahan image, cukup jalankan:

```bash
docker-compose up -d
```

### 2. Cara Mengakses Aplikasi

Server Nginx sudah diatur untuk mengenali 2 port berbeda untuk membedakan versi PHP mana yang digunakan:

*   **PHP 7.3:** Akses melalui `http://localhost` atau `http://localhost:8080`.
    * *Contoh:* Jika Anda menaruh folder proyek bernama `sistem_lama` di dalam folder `app/`, akses melalui: `http://localhost/sistem_lama/`
*   **PHP 8.2:** Akses melalui `http://localhost:82`.
    * *Contoh:* Jika Anda menaruh folder proyek bernama `sistem_baru` di dalam folder `app/`, akses melalui: `http://localhost:82/sistem_baru/`

**Note untuk Framework (Laravel, CodeIgniter, dll):**
Konfigurasi Nginx sudah disesuaikan agar bisa membaca folder `public/` secara otomatis untuk framework seperti Laravel. Jadi jika Anda mengakses `http://localhost:82/proyek_laravel/`, Nginx akan otomatis memprioritaskan folder `proyek_laravel/public/index.php`.

### 3. Menggunakan Database

Anda bisa mengkoneksikan aplikasi Anda atau aplikasi Client (seperti DBeaver/HeidiSQL/TablePlus) dengan konfigurasi berikut:

**MariaDB (MySQL)**
- Host: `mariadb` (jika koneksi dari dalam PHP) atau `127.0.0.1` (jika dari host Anda/DBeaver)
- Port: `3306`
- User: `root`
- Password: `root`
- Root Password: `root`

**PostgreSQL**
- Host: `postgres` (jika koneksi dari dalam PHP) atau `127.0.0.1` (jika dari host Anda/DBeaver)
- Port: `5432`
- User: `postgres`
- Password: `postgres`
- Database Default: `db_test`

### 4. Menggunakan Composer

Anda bisa menjalankan Composer di dalam direktori `app/` (yang telah dipetakan ke container) menggunakan service Composer yang telah disediakan:

```bash
docker-compose run --rm composer install
# atau
docker-compose run --rm composer create-project laravel/laravel nama-proyek
```

### 5. Mematikan Server

Untuk menghentikan container, jalankan:

```bash
docker-compose stop
```

Untuk menghentikan dan menghapus semua container (data database di `db/` dan `pgdata/` akan tetap aman):

```bash
docker-compose down
```
