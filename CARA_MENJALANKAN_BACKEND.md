# Cara Menjalankan Backend Laravel

## Persyaratan Sistem
- PHP >= 8.2
- Composer
- SQLite extension enabled

---

## 📋 Langkah-Langkah Setup & Menjalankan Backend

### 1️⃣ Masuk ke Folder Backend
```bash
cd backend
```

### 2️⃣ Install Dependencies
```bash
composer install
```

### 3️⃣ Setup Environment File
Copy file `.env.example` menjadi `.env`:
```bash
copy .env.example .env
```
*(Di Linux/Mac gunakan `cp .env.example .env`)*

### 4️⃣ Generate Application Key
```bash
php artisan key:generate
```

### 5️⃣ Buat Database SQLite
Buat file database kosong:
```bash
type nul > database/database.sqlite
```
*(Di Linux/Mac gunakan `touch database/database.sqlite`)*

### 6️⃣ Jalankan Migrasi Database
```bash
php artisan migrate
```

### 7️⃣ Buat Storage Link (untuk file upload)
```bash
php artisan storage:link
```

### 8️⃣ Jalankan Server
```bash
php artisan serve
```

Server akan berjalan di: **http://localhost:8000**

---

## 🔥 Quick Start (Semua Perintah Sekaligus)

Jalankan perintah ini secara berurutan:

```bash
cd backend
composer install
copy .env.example .env
php artisan key:generate
type nul > database/database.sqlite
php artisan migrate
php artisan storage:link
php artisan serve
```

---

## 📍 Endpoint API yang Tersedia

### Public Endpoints (Tidak butuh token)
- **POST** `/api/register` - Registrasi user baru
- **POST** `/api/login` - Login user
- **GET** `/api/products` - List semua produk
- **GET** `/api/products/{id}` - Detail produk

### Protected Endpoints (Butuh token Authorization)
- **POST** `/api/logout` - Logout user
- **GET** `/api/user` - Ambil data user yang login

**Stories:**
- **POST** `/api/stories` - Buat story baru
- **GET** `/api/stories` - List semua stories
- **DELETE** `/api/stories/{id}` - Hapus story

**Profile:**
- **POST** `/api/profile/update-photo` - Update foto profil
- **PUT** `/api/profile/update` - Update data profil
- **GET** `/api/users/{id}/posts` - Ambil posts user tertentu

**Posts:**
- **GET** `/api/posts` - List semua posts
- **POST** `/api/posts` - Buat post baru
- **PUT** `/api/posts/{id}` - Update post
- **POST** `/api/posts/{id}/like` - Like/unlike post
- **DELETE** `/api/posts/{id}` - Hapus post

**Products:**
- **POST** `/api/products` - Buat product baru
- **PUT** `/api/products/{id}` - Update product
- **DELETE** `/api/products/{id}` - Hapus product

---

## 🧪 Testing API dengan Postman/Thunder Client

### 1. Register User Baru
```http
POST http://localhost:8000/api/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "password_confirmation": "password123"
}
```

**Response:**
```json
{
  "access_token": "1|xxxxxxxxxxxx",
  "token_type": "Bearer",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

### 2. Login
```http
POST http://localhost:8000/api/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

### 3. Menggunakan Token untuk Request Lain
Copy `access_token` yang didapat, lalu gunakan di header:
```http
GET http://localhost:8000/api/user
Authorization: Bearer 1|xxxxxxxxxxxx
```

---

## 🛠️ Troubleshooting

### Error: "Class 'SQLite3' not found"
**Solusi:** Enable SQLite extension di php.ini
1. Buka file `php.ini`
2. Cari `;extension=sqlite3`
3. Hapus tanda `;` sehingga menjadi `extension=sqlite3`
4. Restart PHP/server

### Error: "No application encryption key"
**Solusi:** Jalankan `php artisan key:generate`

### Error: Storage link sudah ada
**Solusi:** Hapus dulu link yang lama, lalu buat baru:
```bash
rm public/storage
php artisan storage:link
```

### Port 8000 sudah digunakan
**Solusi:** Gunakan port lain:
```bash
php artisan serve --port=8001
```

### Database tidak terbuat
**Solusi:** Buat manual folder dan file database:
```bash
mkdir database
type nul > database/database.sqlite
```

---

## 📝 Catatan Penting

1. **Sebelum menjalankan server**, pastikan semua migration sudah dijalankan
2. **Token expires** setelah beberapa waktu, perlu login ulang
3. **File upload** tersimpan di `storage/app/public/`
4. **Database SQLite** berada di `database/database.sqlite`
5. Untuk **production**, ganti `APP_DEBUG=false` di file `.env`

---

## 🔄 Menjalankan Ulang (Jika Backend Sudah Pernah Di-setup)

Jika backend sudah pernah di-setup sebelumnya, cukup jalankan:

```bash
cd backend
php artisan serve
```

Server akan langsung berjalan di **http://localhost:8000** ✅

---

## 📱 Menghubungkan dengan Flutter

Setelah backend berjalan, update base URL di Flutter:

**Untuk Android Emulator:**
```dart
final String baseUrl = 'http://10.0.2.2:8000/api';
```

**Untuk Physical Device (di jaringan yang sama):**
```dart
final String baseUrl = 'http://192.168.x.x:8000/api';
```
*(Ganti dengan IP address komputer Anda)*

**Untuk Web/Desktop:**
```dart
final String baseUrl = 'http://localhost:8000/api';
```

---

**Selamat! Backend Laravel Anda sudah berjalan! 🚀**
