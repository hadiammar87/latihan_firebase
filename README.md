# Trial Firebase - Flutter

Proyek latihan implementasi **Firebase Authentication** dan **Firebase Cloud Messaging (FCM)** HTTP v1 pada aplikasi Flutter menggunakan perangkat Android fisik (`2409FPCC4G`) serta pengujian pengiriman push notification melalui **Postman**

## Identitas Mahasiswa

| Keterangan | Data |
| :--- | :--- |
| **Nama** | Hadi Ammar |
| **NIM** | 1124160149 |
| **Program Studi** | Software Engineering|
| **Kelas** | TI 24 M SE |

## Fitur Aplikasi

* Autentikasi pengguna menggunakan Firebase Auth (login/logout akun dan tampilan informasi profil/dashboard user)
* Integrasi Firebase pada proyek Flutter (`firebase_latihan`) dengan konfigurasi `google-services.json` (`latihan-ea891`)
* Menampilkan dan menyalin **FCM Token** perangkat secara langsung dari halaman Dashboard User
* Menerima push notification dari **Firebase Cloud Messaging (FCM)** HTTP v1 API yang dikirim melalui Postman.
* Mendukung payload `notification` dan `data` untuk keperluan navigasi/penanganan pesan di aplikasi.

## Teknologi yang Digunakan

* **Flutter** & **Dart**
* **Firebase Core**
* **Firebase Authentication**
* **Firebase Cloud Messaging (FCM)**
* **Google OAuth 2.0 Playground** (untuk generate `access_token` Bearer Token)
* **Postman** (untuk pengujian endpoint FCM v1 `messages:send`)
* **Perangkat Uji**: Android (`2409FPCC4G`, Android 16 / API 36)

## Alur Pengiriman Notifikasi

1. Menjalankan aplikasi Flutter `firebase_latihan` pada perangkat Android (`2409FPCC4G`) dan melakukan login ke halaman **Dashboard User**
2. Menyalin **FCM Token** perangkat yang muncul pada halaman Dashboard User
3. Menghasilkan OAuth 2.0 `access_token` (`ya29...`) dengan scope `https://www.googleapis.com/auth/firebase.messaging` melalui **Google OAuth 2.0 Playground**
4. Mengirim permintaan `POST` ke endpoint `https://fcm.googleapis.com/v1/projects/latihan-ea891/messages:send` di **Postman** menggunakan `Bearer Token` dan JSON payload berisi FCM Token perangkat
5. Memastikan Postman mengembalikan respons `200 OK` dan notifikasi tampil pada panel notifikasi perangkat Android.

## Hasil Pengujian

### 1. Aplikasi Berjalan & FCM Token di Perangkat Android

Aplikasi berhasil dijalankan pada perangkat Android dan menampilkan informasi akun serta **FCM Token** pada halaman **Dashboard User**

* **Tampilan Dashboard User & FCM Token**
  <img width="720" height="1600" alt="dashboard" src="https://github.com/user-attachments/assets/3c121d67-1ae2-4b6d-a2ff-f01dbff34c4d" />


### 2. Pengiriman Notifikasi Melalui Postman (FCM v1 API)

Permintaan `POST` dikirim ke endpoint `https://fcm.googleapis.com/v1/projects/latihan-ea891/messages:send` dengan autentikasi `Bearer Token` dan body JSON (`notification` & `data`)[cite: 15, 16].

* **Konfigurasi Request & Respons Postman (`200 OK`)**
 <img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/85471441-ef95-447d-a49c-28011c8b29f2" />


### 3. Notifikasi Diterima di Perangkat Android

Push notification berhasil diterima dan ditampilkan pada layar notifikasi perangkat Android (`Halo Hadi! - Tes notifikasi FCM dari Postman`)[cite: 16].

* **Tampilan Notifikasi di HP**
  <img width="1080" height="2400" alt="notifikasi" src="https://github.com/user-attachments/assets/266145c7-facd-42d8-857b-68092c8c3bc1" />


## Cara Menjalankan Proyek

Jalankan perintah berikut pada terminal di direktori proyek `firebase_latihan`:

* **Cek perangkat terhubung**
  ```bash
  flutter devices
