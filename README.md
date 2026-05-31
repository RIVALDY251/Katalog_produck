# SQLite Product Management REST API (Express.js)

Repositori ini berisi implementasi REST API sederhana, aman, dan berkinerja tinggi untuk mengelola katalog produk menggunakan **Express.js** dan database **SQLite** bawaan Node.js (`node:sqlite`). API ini dibuat dengan mengikuti arsitektur modular, clean code, penanganan error terpusat (global error handling), serta validasi input yang ketat menggunakan **Zod**.

Projek ini didesain agar siap digunakan (runnable) dan memenuhi standar tugas akademik maupun profesional untuk dikumpulkan dalam repositori GitHub.

---

## 🚀 Tech Stack

- **Runtime Environment:** Node.js (v22.5.0+ direkomendasikan karena menggunakan native `node:sqlite`)
- **Backend Framework:** Express.js
- **Database:** SQLite (menggunakan modul bawaan `node:sqlite` yang andal dan tanpa masalah kompilasi biner eksternal pada OS Windows)
- **Input Validation:** Zod (Skema validasi tipe data dan batasan nilai)
- **Logging:** Morgan
- **CORS Handler:** Cors
- **Environment Loader:** Dotenv
- **Process Manager (Dev):** Nodemon

---

## 📁 Struktur Proyek (Directory Structure)

```text
Backend _Tugas_Js/
├── src/
│   ├── config/
│   │   └── dotenv.js            # Konfigurasi & loader environment variables
│   ├── db/
│   │   └── connection.js        # Koneksi SQLite & skema auto-migration tabel
│   ├── controllers/
│   │   └── productController.js # Logika bisnis utama (CRUD) & penanganan edge cases
│   ├── middleware/
│   │   ├── errorHandler.js      # Global error handler & penanganan rute 404
│   │   └── validation.js        # Middleware validator payload menggunakan Zod
│   ├── routes/
│   │   └── productRoutes.js     # Pemetaan rute URL ke controller & middleware
│   ├── validators/
│   │   └── productValidator.js  # Definisi skema Zod untuk validasi data produk
│   └── index.js                 # Entrypoint server Express
├── .env                         # Konfigurasi variabel lokal (diabaikan oleh git)
├── .env.example                 # Template konfigurasi variabel env
├── .gitignore                   # Konfigurasi Git untuk mengabaikan node_modules, .env, & db
├── package.json                 # Konfigurasi dependensi dan scripts npm
└── README.md                    # Dokumentasi lengkap proyek (file ini)
```

---

## ⚙️ Skema Tabel Database `products`

Tabel `products` akan dibuat secara otomatis saat server pertama kali dijalankan (auto-migration) dengan skema berikut:

| Nama Kolom | Tipe Data | Aturan / Constraints |
| :--- | :--- | :--- |
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT |
| `nama` | TEXT | NOT NULL, UNIQUE (dijamin unik melalui controller) |
| `harga` | INTEGER | NOT NULL, `>= 0` (diverifikasi oleh Zod & DB CHECK) |
| `stok` | INTEGER | NOT NULL, `>= 0` (diverifikasi oleh Zod & DB CHECK) |
| `kategori` | TEXT | NOT NULL |

---

## 📥 Panduan Instalasi & Setup

### Prasyarat (Prerequisites)
Pastikan Anda sudah menginstal **Node.js versi 18 ke atas** (Direkomendasikan **Node.js v22.5.0+** agar dapat menjalankan native `node:sqlite`).

### Langkah-langkah
1. **Clone repositori dan masuk ke folder proyek:**
   ```bash
   cd "c:\Backend _Tugas_Js"
   ```

2. **Instal dependensi projek:**
   ```bash
   npm install
   ```

3. **Setup environment variables:**
   Salin file `.env.example` menjadi `.env`:
   ```bash
   cp .env.example .env
   ```
   *Secara default, server akan berjalan di port `5000` dengan mode `development`.*

4. **Jalankan server dalam mode development (dengan auto-reload):**
   ```bash
   npm run dev
   ```
   Output konsol akan menampilkan log:
   ```text
   [Database] Migrasi database berhasil dijalankan. Tabel "products" siap.
   [Server] Berjalan di http://localhost:5000 dalam mode development
   ```

---

## 🔌 API Documentation (Endpoints)

Semua endpoint mengembalikan respons dengan format JSON yang konsisten:
- **Success Response:** `{ success: true, message: string, data?: any }`
- **Error Response:** `{ success: false, message: string, errors?: any }`

---

### 1. Root Server Status
Mengecek status server berjalan.
- **Rute:** `GET /`
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Selamat datang di SQLite Product Management REST API",
    "environment": "development",
    "version": "1.0.0"
  }
  ```

---

### 2. Mengambil Semua Produk
Mendapatkan semua daftar produk dari database (terurut dari yang terbaru dimasukkan).
- **Rute:** `GET /api/products`
- **Header:** `Content-Type: application/json`
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Daftar produk berhasil diambil",
    "data": [
      {
        "id": 1,
        "nama": "MacBook Pro M3",
        "harga": 28000000,
        "stok": 12,
        "kategori": "Elektronik"
      }
    ]
  }
  ```

---

### 3. Menambah Produk Baru
Menambahkan produk baru ke database dengan validasi ketat. Duplikasi nama produk (case-insensitive) akan otomatis ditolak.
- **Rute:** `POST /api/products`
- **Header:** `Content-Type: application/json`
- **Request Body (JSON):**
  ```json
  {
    "nama": "MacBook Pro M3",
    "harga": 28000000,
    "stok": 12,
    "kategori": "Elektronik"
  }
  ```
- **Response Berhasil (210 Created):**
  ```json
  {
    "success": true,
    "message": "Produk berhasil ditambahkan",
    "data": {
      "id": 1,
      "nama": "MacBook Pro M3",
      "harga": 28000000,
      "stok": 12,
      "kategori": "Elektronik"
    }
  }
  ```
- **Response Gagal - Validasi Skema (400 Bad Request):**
  ```json
  {
    "success": false,
    "message": "Validasi input gagal",
    "errors": [
      {
        "field": "harga",
        "message": "Harga tidak boleh kurang dari 0"
      }
    ]
  }
  ```
- **Response Gagal - Duplikasi Nama (409 Conflict):**
  ```json
  {
    "success": false,
    "message": "Produk dengan nama tersebut sudah ada"
  }
  ```

---

### 4. Update Parsial Produk (Harga & Stok)
Mengupdate field `harga` dan/atau `stok` pada produk tertentu berdasarkan ID. Upaya mengubah field lain (seperti `nama` atau `kategori`) akan ditolak oleh validator skema.
- **Rute:** `PUT /api/products/:id`
- **Header:** `Content-Type: application/json`
- **Request Body (Contoh ubah stok saja):**
  ```json
  {
    "stok": 15
  }
  ```
- **Response Berhasil (200 OK):**
  ```json
  {
    "success": true,
    "message": "Produk berhasil diperbarui",
    "data": {
      "id": 1,
      "nama": "MacBook Pro M3",
      "harga": 28000000,
      "stok": 15,
      "kategori": "Elektronik"
    }
  }
  ```
- **Response Gagal - Mengirim Field Terlarang (400 Bad Request):**
  ```json
  {
    "success": false,
    "message": "Validasi input gagal",
    "errors": [
      {
        "field": "",
        "message": "Hanya field \"harga\" dan \"stok\" yang diizinkan untuk diubah"
      }
    ]
  }
  ```
- **Response Gagal - ID Tidak Ditemukan (404 Not Found):**
  ```json
  {
    "success": false,
    "message": "Produk dengan ID 999 tidak ditemukan"
  }
  ```

---

### 5. Menghapus Produk
Menghapus produk dari database berdasarkan ID produk.
- **Rute:** `DELETE /api/products/:id`
- **Response Berhasil (200 OK):**
  ```json
  {
    "success": true,
    "message": "Produk berhasil dihapus"
  }
  ```
- **Response Gagal - ID Tidak Ditemukan (404 Not Found):**
  ```json
  {
    "success": false,
    "message": "Produk dengan ID 999 tidak ditemukan"
  }
  ```

---

## 🔒 Tips Keamanan & Optimasi Produksi

1. **Helmet & Security Headers:** Disarankan untuk menginstal package `helmet` di produksi untuk mengatur HTTP headers yang aman: `npm install helmet`.
2. **Rate Limiting:** Pasang rate-limiter untuk menghindari serangan Brute-Force/DDoS pada endpoint publik:
   ```bash
   npm install express-rate-limit
   ```
3. **Database Indexing:** Kolom yang sering difilter atau digunakan dalam query WHERE (seperti `nama`) sebaiknya ditambahkan index jika ukuran database membesar.
4. **Sanitasi SQL Injection:** API ini 100% aman dari SQL Injection karena semua query SQL menggunakan parameter binding (`?`) bawaan driver SQLite yang memisahkan kode SQL dengan nilai parameter.
5. **Production Deployment:** Pada server production, jalankan perintah `npm start` (tanpa nodemon) dan gunakan process manager seperti **PM2** agar server otomatis restart jika terjadi crash tidak terduga.

---

## 🤝 Cara Kontribusi
1. Fork repositori ini.
2. Buat branch fitur baru (`git checkout -b fitur-baru`).
3. Commit perubahan Anda (`git commit -m 'Menambahkan fitur baru'`).
4. Push ke branch Anda (`git push origin fitur-baru`).
5. Buat Pull Request.
