# Trial Firebase - Flutter

Proyek latihan implementasi **Firebase Authentication** dan **Firebase Cloud Messaging (FCM)** HTTP v1 pada aplikasi Flutter menggunakan perangkat Android fisik (`2409FPCC4G`) serta pengujian pengiriman push notification melalui **Postman**[cite: 11, 12, 15, 16].

## Identitas Mahasiswa

| Keterangan | Data |
| :--- | :--- |
| **Nama** | Hadi Ammar |
| **NIM** | 1124160149 |
| **Program Studi** | Informatics Engineering (Software Engineering) |
| **Kelas** | TI 24 M SE |

## Fitur Aplikasi

* Autentikasi pengguna menggunakan Firebase Auth (login/logout akun dan tampilan informasi profil/dashboard user)[cite: 12].
* Integrasi Firebase pada proyek Flutter (`firebase_latihan`) dengan konfigurasi `google-services.json` (`latihan-ea891`)[cite: 11, 15].
* Menampilkan dan menyalin **FCM Token** perangkat secara langsung dari halaman Dashboard User[cite: 12].
* Menerima push notification dari **Firebase Cloud Messaging (FCM)** HTTP v1 API yang dikirim melalui Postman.
* Mendukung payload `notification` dan `data` untuk keperluan navigasi/penanganan pesan di aplikasi[cite: 15, 16].

## Teknologi yang Digunakan

* **Flutter** & **Dart**
* **Firebase Core**
* **Firebase Authentication**
* **Firebase Cloud Messaging (FCM)**
* **Google OAuth 2.0 Playground** (untuk generate `access_token` Bearer Token)[cite: 10, 11]
* **Postman** (untuk pengujian endpoint FCM v1 `messages:send`)[cite: 11, 15]
* **Perangkat Uji**: Android (`2409FPCC4G`, Android 16 / API 36)[cite: 12]

## Alur Pengiriman Notifikasi

1. Menjalankan aplikasi Flutter `firebase_latihan` pada perangkat Android (`2409FPCC4G`) dan melakukan login ke halaman **Dashboard User**[cite: 11, 12].
2. Menyalin **FCM Token** perangkat yang muncul pada halaman Dashboard User[cite: 12].
3. Menghasilkan OAuth 2.0 `access_token` (`ya29...`) dengan scope `https://www.googleapis.com/auth/firebase.messaging` melalui **Google OAuth 2.0 Playground**[cite: 10, 11].
4. Mengirim permintaan `POST` ke endpoint `https://fcm.googleapis.com/v1/projects/latihan-ea891/messages:send` di **Postman** menggunakan `Bearer Token` dan JSON payload berisi FCM Token perangkat[cite: 15, 16].
5. Memastikan Postman mengembalikan respons `200 OK` dan notifikasi tampil pada panel notifikasi perangkat Android[cite: 16].

## Hasil Pengujian

### 1. Aplikasi Berjalan & FCM Token di Perangkat Android

Aplikasi berhasil dijalankan pada perangkat Android dan menampilkan informasi akun serta **FCM Token** pada halaman **Dashboard User**[cite: 12].

* **Tampilan Dashboard User & FCM Token**
  > *(Tempelkan screenshot halaman Dashboard User yang menampilkan FCM Token di sini)*

### 2. Pengiriman Notifikasi Melalui Postman (FCM v1 API)

Permintaan `POST` dikirim ke endpoint `https://fcm.googleapis.com/v1/projects/latihan-ea891/messages:send` dengan autentikasi `Bearer Token` dan body JSON (`notification` & `data`)[cite: 15, 16].

* **Konfigurasi Request & Respons Postman (`200 OK`)**
  > *(Tempelkan screenshot Postman saat mengirim request FCM dan mendapatkan status `200 OK` di sini)*

### 3. Notifikasi Diterima di Perangkat Android

Push notification berhasil diterima dan ditampilkan pada layar notifikasi perangkat Android (`Halo Hadi! - Notification Semangat Hadi`)[cite: 16].

* **Tampilan Notifikasi di HP**
  > *(Tempelkan screenshot notifikasi yang masuk ke layar HP di sini)*

## Cara Menjalankan Proyek

Jalankan perintah berikut pada terminal di direktori proyek `firebase_latihan`:

* **Cek perangkat terhubung**
  ```bash
  flutter devices