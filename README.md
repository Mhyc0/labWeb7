# 📰 Web Portal & REST API (CodeIgniter 4 + Vue.js)

Proyek ini adalah implementasi sistem manajemen konten (Portal Berita) komprehensif yang dibangun menggunakan arsitektur **MVC (Model-View-Controller)** pada sisi *backend* dengan **CodeIgniter 4**, serta penerapan **Single Page Application (SPA)** pada sisi *frontend* menggunakan **Vue.js 3**. 

Repositori ini disusun sebagai pemenuhan tugas mata kuliah Praktikum Pemrograman Web 2, mencakup evolusi aplikasi dari arsitektur monolitik hingga menjadi layanan terdistribusi berbasis RESTful API.

> **Informasi Pengembang**
> * **Nama:** Micho Ryo Fernando
> * **NIM:** 312410330
> * **Kelas:** I241B
> * **Mata Kuliah:** Pemrograman Web 2

---

## 🌟 Fitur Unggulan

### ⚙️ Backend (CodeIgniter 4 REST API)
* **Manajemen Artikel (CRUD):** Fungsionalitas penuh untuk membuat, membaca, memperbarui, dan menghapus artikel.
* **Relasi Database (One-to-Many):** Integrasi tabel `artikel` dan `kategori` menggunakan *Query Builder* (JOIN).
* **Upload Media:** Sistem unggah dan penyimpanan gambar untuk sampul artikel secara dinamis.
* **Pencarian & Pagination:** Pencarian artikel berbasis kata kunci dan pembatasan data per halaman *(Server-side)*.
* **Autentikasi Berlapis:** Sistem otorisasi menggunakan *Session* untuk admin monolitik, dan **Token-Based Authentication** untuk akses REST API.
* **Modular View Cells:** Komponen antarmuka yang dapat digunakan ulang *(reusable)* seperti *widget* "Artikel Terkini".

### 💻 Frontend (Vue.js SPA)
* **Asynchronous CRUD:** Manipulasi data *real-time* tanpa memuat ulang halaman menggunakan **Axios**.
* **Vue Router:** Navigasi antar halaman (Home, Artikel, About) yang mulus (*seamless*).
* **Keamanan SPA (Route Guard):** Mencegah pengguna yang belum *login* mengakses halaman sensitif.
* **Axios Interceptors:** Sistem otomatis untuk menyematkan *Authorization Header (Bearer Token)* pada setiap *request* API.

---

## 🛠️ Teknologi yang Digunakan

* **Backend:** PHP 8, CodeIgniter 4, MySQL
* **Frontend:** HTML5, CSS3, JavaScript (ES6), Vue.js 3, Vue Router 4
* **Komunikasi Data:** Axios, RESTful API, JSON, jQuery AJAX
* **Tools:** XAMPP, Visual Studio Code, Postman (API Testing)

---

## 🛣️ Riwayat Pengembangan (*Milestones*)

Proyek ini dikembangkan secara bertahap (berdasarkan modul praktikum) dengan alur evolusi sebagai berikut:

### 🔹 Tahap 1: Fondasi MVC & Routing
Membangun struktur dasar aplikasi CI4. Pemetaan rute dinamis (`Routes.php`) ke *Controller*, serta pembuatan *Master Layout* untuk menjaga konsistensi antarmuka (Header & Footer).

### 🔹 Tahap 2: Implementasi Database & CRUD
Konfigurasi file `.env` ke MySQL. Pembuatan `ArtikelModel` dengan `$allowedFields`. Mengaktifkan fitur Create, Read, Update, dan Delete untuk pengelola konten.

### 🔹 Tahap 3: Optimasi & Modularitas (View Cells)
Penggunaan *View Cell* untuk membuat komponen antarmuka yang modular, seperti daftar artikel terbaru yang dapat dipanggil di berbagai halaman secara independen tanpa membebani *Controller* utama.

### 🔹 Tahap 4: Sistem Autentikasi Pengguna
Membangun sistem *Login* untuk halaman admin. Dilengkapi dengan enkripsi *password* (`password_hash`), validasi *Session*, *Flashdata* untuk notifikasi error, dan *Auth Filter* untuk memblokir akses ilegal.

### 🔹 Tahap 5: Fitur Lanjutan (Pagination, Search, & Relasi)
Peningkatan skalabilitas dengan Pager CI4 (maksimal 5 artikel per halaman) dan fitur *Search*. Penambahan tabel `kategori`, fitur filter berdasarkan kategori menggunakan fungsi `LEFT JOIN`, serta implementasi fitur unggah (*upload*) gambar.

### 🔹 Tahap 6: Eksekusi REST API & AJAX
Mengubah paradigma dari *server-rendered* menjadi aplikasi reaktif. Pembuatan `ResourceController` untuk mencetak output **JSON**. Pengujian API (GET, POST, PUT, DELETE) dilakukan menggunakan Postman.

### 🔹 Tahap 7: Frontend Vue.js & Vue Router (SPA)
Pemisahan antarmuka menjadi repositori mandiri menggunakan Vue.js. Integrasi dengan REST API menggunakan Axios. Aplikasi kini mendukung navigasi cepat tanpa *reload* layar (*Home, Artikel, About*).

### 🔹 Tahap 8: Pengamanan API (Token-Based Auth)
Keamanan aplikasi diperketat. *Frontend* menyimpan token login di *Local Storage*, divalidasi oleh **Route Guard** Vue Router. *Backend* CI4 menggunakan **API Auth Filter** yang menolak (*HTTP 401 Unauthorized*) semua instruksi jika tidak terdapat *Bearer Token* di *header* request (otomatis disisipkan oleh *Axios Interceptors*).

---

## 📸 Cuplikan Layar (*Screenshots*)

### 1. Antarmuka Dasar & CRUD Admin (CI4 Monolitik)
<img width="1920" height="1200" alt="Home" src="https://github.com/user-attachments/assets/1f2ca80f-5c49-498f-b854-6fe0eb2985d2" />
<img width="1604" height="1150" alt="Admin Dashboard" src="https://github.com/user-attachments/assets/796303ae-42a7-4455-9213-9dc64870db52" />
<img width="1919" height="1083" alt="Search & Pagination" src="https://github.com/user-attachments/assets/8e557618-4f89-4d2a-b1df-fe189dade031" />
<img width="1919" height="1086" alt="Kategori Filter" src="https://github.com/user-attachments/assets/aa15dc3c-a08c-4535-b08b-ed5fc4ed87f6" />

### 2. Vue.js SPA & Vue Router (Frontend)
<img width="1919" height="1085" alt="Home Vue" src="https://github.com/user-attachments/assets/9bc9a972-ca00-49eb-ab48-dde6f9f52825" />
<img width="1919" height="1077" alt="Artikel Vue" src="https://github.com/user-attachments/assets/577481fc-3027-4ecc-ad3b-73b5bf5f9279" />

### 3. Autentikasi & Keamanan (Login & Token)
<img width="1919" height="1079" alt="Login Page" src="https://github.com/user-attachments/assets/7b115b59-4f04-4f42-9bd4-c628ca48d133" />
<img width="1919" height="1079" alt="Network Token" src="https://github.com/user-attachments/assets/bdf6803d-4ab8-4698-8551-7518c6fb5302" />
<img width="1915" height="1082" alt="Interceptors" src="https://github.com/user-attachments/assets/e314c38b-6311-40e1-acbe-4e16617078b2" />

### 4. Pengujian REST API (Postman)
<img width="1920" height="1200" alt="API POST" src="https://github.com/user-attachments/assets/925940ce-271b-417d-a441-cfa1c6f14adc" />
<img width="1919" height="1138" alt="API GET" src="https://github.com/user-attachments/assets/f1e89673-3250-4054-8513-3049e9f29543" />
