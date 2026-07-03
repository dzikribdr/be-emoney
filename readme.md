# be-emoney

### Backend API — CashLess (E-Money App)

- Mata Kuliah : Aplikasi Mobile Lanjutan
- NIM : 1123150049
- Nama : Dzikri Abdurrahman Haris
- Kelas : TI 23 SE 1
- Dosen : I Ketut Gunawan, S.KOM, M.T.I
- Konsentrasi : Software Engineering
- Prodi : Teknik Informatika
- Semester : Genap
- Tahun Akademik: 2026 - 2027

---

### be-emoney itu apa?

**be-emoney** adalah REST API backend untuk aplikasi **CashLess**, dibangun menggunakan **Go (Golang)** dengan framework **Gin Gonic**. Backend ini menangani autentikasi pengguna, verifikasi Two-Factor Authentication (2FA), pengelolaan saldo akun, serta transaksi top up dan transfer.

Project ini merupakan bagian backend dari tugas akhir UAS mata kuliah Aplikasi Mobile Lanjutan di <b>Global Institut Teknologi Bina Sarana Global</b> pada semester genap 2026/2027.

## Fitur Utama

- **Firebase Token Verification:** Verifikasi token login dari Firebase Authentication (client Flutter).
- **Registrasi + OTP:** Registrasi akun baru dengan verifikasi OTP email.
- **Two-Factor Authentication (2FA):** Mendukung tiga metode — Firebase Push Notification, OTP via Email (SMTP), dan TOTP (Google Authenticator).
- **JWT Session:** Autentikasi endpoint menggunakan JSON Web Token setelah login berhasil.
- **Account & Balance Management:** Pengelolaan saldo akun pengguna.
- **Transaction History:** Riwayat transaksi debit/kredit lengkap dengan saldo sebelum & sesudah.
- **Top Up & Transfer:** Endpoint pengisian saldo dan transfer antar pengguna.
- **Auto-Migration Database:** Skema database otomatis ter-_generate_ melalui GORM saat aplikasi dijalankan.

## Tech Stack

- **Bahasa:** Go (Golang) 1.21
- **Web Framework:** Gin Gonic
- **ORM:** GORM
- **Database:** MySQL
- **Cache/Session:** Redis (penyimpanan sementara kode OTP)
- **Autentikasi:** Firebase Admin SDK + JWT (golang-jwt)
- **2FA/TOTP:** pquerna/otp (kompatibel Google Authenticator)
- **Email:** gomail.v2 (SMTP)
- **Environment Config:** godotenv

## Struktur Project

```text
be-emoney/
├── config/               # Loader konfigurasi environment (.env)
│   └── config.go
├── database/             # Inisialisasi koneksi database & service eksternal
│   ├── mysql.go          # Koneksi MySQL + Auto-Migration
│   ├── redis.go          # Koneksi Redis
│   └── firebase.go       # Inisialisasi Firebase Admin SDK
├── models/               # Struktur data (schema GORM)
│   ├── user.go           # User & UserResponse
│   ├── account.go        # Account & Transaction
│   └── otp.go            # OTP
├── handlers/             # Controller / HTTP handler tiap endpoint
│   ├── auth.go
│   ├── otp.go
│   ├── payment.go
│   └── health.go
├── services/             # Business logic & integrasi pihak ketiga
│   ├── jwt.go            # Generate & validasi JWT
│   ├── otp.go            # Logika pembuatan & verifikasi OTP/TOTP
│   ├── email.go          # Pengiriman email SMTP
│   └── firebase_rest.go  # Integrasi Firebase REST API
├── middleware/           # Middleware Gin
│   ├── jwt.go            # AuthMiddleware (proteksi endpoint)
│   └── logger.go         # Request logger
├── routes/               # Definisi routing API
│   └── routes.go
├── postman/              # Koleksi Postman untuk testing API
│   └── emoney-2fa.postman_collection.json
├── main.go                # Entry point aplikasi
├── go.mod / go.sum        # Manajemen dependensi Go
└── README.md               # Dokumentasi utama
```

## Model Database

| Model           | Keterangan                                                                                      |
| --------------- | ----------------------------------------------------------------------------------------------- |
| **User**        | Data pengguna: Firebase UID, email, nama, role, status verifikasi email, FCM token, secret TOTP |
| **Account**     | Saldo akun, relasi 1-1 ke User                                                                  |
| **Transaction** | Riwayat transaksi (debit/kredit) beserta saldo sebelum & sesudah                                |
| **OTP**         | Kode OTP (firebase/email), waktu kedaluwarsa, status terpakai                                   |

Skema di atas otomatis dibuat melalui **GORM AutoMigrate** saat server pertama kali dijalankan — tidak perlu migrasi manual.

## Daftar Endpoint API

Base URL: `http://localhost:8080/v1`

| Method | Endpoint                 | Auth | Keterangan                             |
| ------ | ------------------------ | ---- | -------------------------------------- |
| GET    | `/health`                | -    | Health check server                    |
| POST   | `/auth/verify-token`     | -    | Verifikasi token Firebase              |
| POST   | `/auth/register`         | -    | Registrasi akun baru + OTP             |
| GET    | `/auth/me`               | JWT  | Ambil data profil pengguna             |
| PUT    | `/auth/fcm-token`        | JWT  | Update token notifikasi FCM            |
| POST   | `/auth/verify-email-otp` | JWT  | Verifikasi OTP email                   |
| POST   | `/otp/send-firebase`     | JWT  | Kirim OTP via Firebase notif           |
| POST   | `/otp/send-email`        | JWT  | Kirim OTP via email (SMTP)             |
| POST   | `/otp/confirm`           | JWT  | Konfirmasi kode OTP                    |
| POST   | `/otp/totp/register`     | JWT  | Registrasi TOTP (Google Authenticator) |
| POST   | `/otp/totp/verify`       | JWT  | Verifikasi kode TOTP                   |
| GET    | `/account`               | JWT  | Ambil data saldo akun                  |
| GET    | `/account/transactions`  | JWT  | Ambil riwayat transaksi                |
| POST   | `/payment/topup`         | JWT  | Top up saldo                           |
| POST   | `/payment/transfer`      | JWT  | Transfer saldo antar pengguna          |

> Endpoint dengan kolom Auth `JWT` wajib menyertakan header `Authorization: Bearer <token>`.

## Konfigurasi Environment (.env)

Buat file `.env` di root project dengan isi berikut:

```env
PORT=8080

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=emoney_2fa

REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

JWT_SECRET=change-this-secret
JWT_EXPIRY_HOURS=24

FIREBASE_CREDENTIALS_PATH=firebase_service_account.json
FIREBASE_API_KEY=

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASSWORD=
SMTP_FROM=
SMTP_FROM_NAME=CashLess

OTP_EXPIRY_MINUTES=5
```

> File kredensial Firebase Admin SDK (`firebase_service_account.json`) harus diletakkan di root project sesuai path pada `FIREBASE_CREDENTIALS_PATH`.

## Cara Menjalankan Project

1. Clone repository ke mesin lokal:
   ```bash
   git clone https://github.com/dzikribdr/be-emoney
   ```
2. Masuk ke direktori proyek:
   ```bash
   cd be-emoney
   ```
3. Siapkan file `.env` (lihat contoh konfigurasi di atas) dan file `firebase_service_account.json`.
4. Pastikan MySQL dan Redis sudah berjalan, lalu buat database sesuai `DB_NAME`.
5. Unduh dependensi Go:
   ```bash
   go mod tidy
   ```
6. Jalankan server:
   ```bash
   go run main.go
   ```
7. Server berjalan di `http://localhost:8080`, dan skema database akan ter-_migrate_ otomatis.

## Testing API

Koleksi Postman sudah disediakan di `postman/emoney-2fa.postman_collection.json` — import ke Postman untuk mencoba seluruh endpoint di atas secara langsung.

## Daftar Dependensi Utama

- **gin-gonic/gin** — HTTP Web Framework
- **gorm.io/gorm** + **gorm.io/driver/mysql** — ORM & Database
- **redis/go-redis/v9** — Cache/session OTP
- **firebase.google.com/go/v4** — Firebase Admin SDK
- **golang-jwt/jwt/v5** — Autentikasi JWT
- **pquerna/otp** — TOTP (Google Authenticator)
- **gopkg.in/gomail.v2** — Pengiriman email SMTP
- **joho/godotenv** — Loader environment variable

## Repositories & Related Project

- **Backend (be-emoney):** https://github.com/dzikribdr/be-emoney
- **Frontend (CashLess):** https://github.com/dzikribdr/dompet_kampus

---

1123150049<br>
Dzikri Abdurrahman Haris
