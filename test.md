# CariMagang

CariMagang adalah platform pencarian dan pengelolaan lowongan magang yang dibangun sebagai proyek akhir (*final project*) di Politeknik IDN. Aplikasi ini memisahkan alur kerja ke dalam dua sisi: aplikasi mobile berbasis Flutter untuk pencari magang, serta portal web dan REST API berbasis Laravel dan Filament untuk perusahaan penyedia magang maupun administrator.

Lewat CariMagang, pencari magang dapat menelusuri lowongan, menyaring berdasarkan lokasi dan sistem kerja, mengirim lamaran lengkap dengan CV dan sertifikat PDF, serta memantau status lamaran secara langsung. Di sisi lain, perusahaan dapat mempublikasikan lowongan, memeriksa berkas pelamar langsung di browser, dan memperbarui status lamaran (*approved* atau *rejected*) yang otomatis mengirimkan notifikasi ke akun pelamar.

**Tautan Cepat:**
[Live Web & API](https://magangapp.ridhsuki.my.id/) | [Live Demo Mobile (Web Mockup)](https://ridhsuki.github.io/cari-magang-deploy/) | [Dokumentasi API](https://carimagang-api.netlify.app/) | [Video Demo](https://youtu.be/HZeCT6mfp68?si=s6cw8Omi7GzxO2Uv) | [Video Presentasi](https://youtu.be/QhWm_BNDB80?si=lcKcJFNyE5agTmlw) | [Slide Canva](https://www.canva.com/design/DAGoFlfOjrs/QBlqh3WgFbJ35UsbgnmZ3A/edit?utm_content=DAGoFlfOjrs&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton) | [Desain Figma](https://www.figma.com/design/OLFv4IAxZXxKqnMl9GktiC/Zaqy-Figma-Progres?node-id=705-2&t=SOdU809WV6MFBptc-1) | [ERD Whimsical](https://whimsical.com/embed/UzQ3VMhiGRpPjr8hHt2YEJ)

---

## Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Teknologi dan Struktur Proyek](#teknologi-dan-struktur-proyek)
- [Demo, Dokumentasi, dan Referensi](#demo-dokumentasi-dan-referensi)
- [Tampilan Aplikasi](#tampilan-aplikasi)
- [Menjalankan Proyek Secara Lokal](#menjalankan-proyek-secara-lokal)
- [Tim Pengembang](#tim-pengembang)

---

## Fitur Utama

### 1. Pencari Magang (Aplikasi Mobile)
- **Akun dan Profil**: Daftar, masuk, serta kelola biodata dan foto profil.
- **Eksplorasi Lowongan**: Lihat ringkasan sebaran lowongan per kota, cari posisi yang diinginkan, dan saring berdasarkan lokasi, kompensasi, maupun sistem kerja.
- **Simpan dan Lamar**: Tandai lowongan favorit, kirim lamaran dengan lampiran CV dan sertifikat, serta cegah pengiriman lamaran ganda pada lowongan yang sama.
- **Status Lamaran dan Notifikasi**: Pantau tahapan seleksi dari pengajuan hingga keputusan akhir, terima notifikasi hasil lamaran, dan akses bantuan CS melalui WhatsApp.

### 2. Perusahaan (Portal Web `/company`)
- **Profil Perusahaan**: Registrasi akun perusahaan dan lengkapi informasi profil beserta logo.
- **Kelola Lowongan**: Publikasikan dan perbarui daftar lowongan magang beserta jumlah pelamarnya.
- **Seleksi Pelamar**: Saring pelamar berdasarkan status, tinjau berkas CV dan sertifikat langsung dari panel, lalu setujui atau tolak lamaran.

### 3. Super Admin (Portal Web `/admin`)
- **Manajemen Akun**: Kelola data admin, perusahaan, dan pengguna pencari magang.
- **Pengelolaan Data**: Pantau seluruh lowongan dan lamaran masuk, serta atur daftar kategori magang.

---

## Teknologi dan Struktur Proyek

| Bagian | Stack dan Library Utama |
| :--- | :--- |
| **Backend & Web** (`cari_magang_be`) | PHP `^8.2`, Laravel `11`, Filament `3.3`, Livewire `3.6`, Laravel Sanctum `4.0`, `filament-pdf-viewer`, SQLite / MySQL |
| **Mobile App** (`cari_magang_fe`) | Flutter (Dart `^3.7.0`), `flutter_bloc` (Cubit), `dio`, `hive` & `hive_flutter`, `fl_chart`, `file_picker`, `image_picker`, `flutter_html`, `url_launcher` |
| **Desain & Dokumentasi** | Figma, Whimsical (ERD), Canva, Netlify (API Docs), GitHub Pages (Web Mockup Demo) |

```text
final-project-cari-magang/
├── assets/             # Kumpulan screenshots
├── cari_magang_be/     # Backend Laravel, REST API Sanctum, Livewire, dan Filament
├── cari_magang_fe/     # Mobile Flutter dengan arsitektur BLoC/Cubit
└── README.md
```

---

## Demo, Dokumentasi, dan Referensi

| Sumber Daya | Keterangan | Tautan |
| :--- | :--- | :--- |
| **Live Web & API** | Portal web utama (Landing Page, Panel Company, Panel Admin) sekaligus server REST API produksi untuk aplikasi mobile | [magangapp.ridhsuki.my.id](https://magangapp.ridhsuki.my.id/) |
| **Live Demo Mobile** | Versi demo aplikasi Flutter yang di-build ke Flutter Web dalam bingkai mockup ponsel untuk dicoba langsung di browser | [ridhsuki.github.io/cari-magang-deploy](https://ridhsuki.github.io/cari-magang-deploy/) ([Repo Deploy](https://github.com/Ridhsuki/cari-magang-deploy)) |
| **Video Demo Aplikasi** | Demo alur penggunaan aplikasi oleh Hadil | [Tonton di YouTube](https://youtu.be/HZeCT6mfp68?si=s6cw8Omi7GzxO2Uv) |
| **Video Presentasi** | Rekaman presentasi final project | [Tonton di YouTube](https://youtu.be/QhWm_BNDB80?si=lcKcJFNyE5agTmlw) |
| **Slide Presentasi** | Deck presentasi proyek di Canva | [Buka Canva](https://www.canva.com/design/DAGoFlfOjrs/QBlqh3WgFbJ35UsbgnmZ3A/edit?utm_content=DAGoFlfOjrs&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton) |
| **Desain UI/UX** | Rancangan antarmuka aplikasi di Figma | [Buka Figma](https://www.figma.com/design/OLFv4IAxZXxKqnMl9GktiC/Zaqy-Figma-Progres?node-id=705-2&t=SOdU809WV6MFBptc-1) |
| **ERD Database** | Diagram relasi tabel sistem | [Buka Whimsical](https://whimsical.com/embed/UzQ3VMhiGRpPjr8hHt2YEJ) |
| **Dokumentasi API** | Referensi lengkap endpoint REST API CariMagang | [carimagang-api.netlify.app](https://carimagang-api.netlify.app/) |

<details>
<summary>Ringkasan Entitas Database dan Kelompok Endpoint API</summary>

**Tabel Utama Database** (lihat diagram lengkap pada [ERD Whimsical](https://whimsical.com/embed/UzQ3VMhiGRpPjr8hHt2YEJ)):
- `users`: menyimpan akun dengan pembagian role `user`, `company`, dan `admin`.
- `user_profiles` & `company_profiles`: detail profil masing-masing role.
- `categories`: kategori bidang magang (seperti IT, Design, Marketing, Finance, HR).
- `internships`: data lowongan magang milik perusahaan beserta status (`paid`/`unpaid`) dan sistem (`remote`/`on-site`).
- `internship_applications`: data lamaran peserta termasuk file `cv`, `certificate`, dan status seleksi (`pending`/`approved`/`rejected`).
- `favorites` & `notifications`: daftar lowongan tersimpan dan notifikasi status lamaran.

**Kelompok Endpoint API** (`routes/api.php`, autentikasi menggunakan Bearer Token Sanctum):
- Auth: `POST /api/login`, `POST /api/register`, `POST /api/logout`
- Lowongan & Kategori: `GET /api/categories`, `apiResource /api/internships` (mendukung query `category`, `system`, `status`)
- Profil: `GET /api/profile`, `POST /api/profile`
- Lamaran: `GET /api/user/my-applications`, `POST /api/applications`, `GET /api/company/internships/{id}/applicants`
- Favorit & Notifikasi: `GET / POST /api/favorites`, `GET /api/notifications`, `PUT /api/notifications/{id}/read`, `DELETE /api/notifications/{id}`

</details>

---

## Tampilan Aplikasi

### Ringkasan Visual

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/1-splash-screen.png" width="180" alt="Splash Screen"><br><sub>Splash Screen</sub></td>
    <td align="center" valign="top"><img src="assets/5-home.png" width="180" alt="Mobile Home"><br><sub>Beranda dan Grafik Lokasi</sub></td>
    <td align="center" valign="top"><img src="assets/8-detail.png" width="180" alt="Detail Lowongan"><br><sub>Detail Lowongan</sub></td>
    <td align="center" valign="top"><img src="assets/19-status.png" width="180" alt="Status Lamaran"><br><sub>Pelacakan Status Lamaran</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/guest1.png" width="400" alt="Landing Page"><br><sub>Landing Page Web</sub></td>
    <td align="center" valign="top"><img src="assets/company4.png" width="400" alt="Company Applicants"><br><sub>Portal Perusahaan - Daftar Pelamar</sub></td>
  </tr>
</table>

---

### Alur Aplikasi Mobile

<details>
<summary>1. Onboarding dan Autentikasi (Splash, Get Started, Login, Register)</summary>

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/1-splash-screen.png" width="180" alt="1. Splash Screen"><br><sub>1. Splash Screen</sub></td>
    <td align="center" valign="top"><img src="assets/2-onboarding.png" width="180" alt="2. Onboarding"><br><sub>2. Onboarding (Get Started)</sub></td>
    <td align="center" valign="top"><img src="assets/3-login.png" width="180" alt="3. Login"><br><sub>3. Login</sub></td>
    <td align="center" valign="top"><img src="assets/4-register.png" width="180" alt="4. Register"><br><sub>4. Register</sub></td>
  </tr>
</table>

</details>

<details>
<summary>2. Beranda, Pencarian, dan Filter Lowongan</summary>

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/5-home.png" width="220" alt="5. Home"><br><sub>5. Beranda dan Chart Lokasi</sub></td>
    <td align="center" valign="top"><img src="assets/6-search.png" width="220" alt="6. Search"><br><sub>6. Pencarian Lowongan</sub></td>
    <td align="center" valign="top"><img src="assets/7-filter.png" width="220" alt="7. Filter"><br><sub>7. Filter Lokasi, Status, dan Sistem</sub></td>
  </tr>
</table>

</details>

<details>
<summary>3. Detail Lowongan dan Pengajuan Lamaran</summary>

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/8-detail.png" width="180" alt="8. Detail Lowongan"><br><sub>8. Detail Lowongan</sub></td>
    <td align="center" valign="top"><img src="assets/9-apply-form.png" width="180" alt="9. Form Lamaran"><br><sub>9. Form Upload CV dan Sertifikat</sub></td>
    <td align="center" valign="top"><img src="assets/10-applied.png" width="180" alt="10. Berhasil Apply"><br><sub>10. Konfirmasi Berhasil Melamar</sub></td>
    <td align="center" valign="top"><img src="assets/11-cannot-apply.png" width="180" alt="11. Sudah Pernah Melamar"><br><sub>11. Proteksi Lamaran Ganda</sub></td>
  </tr>
</table>

</details>

<details>
<summary>4. Profil, Notifikasi, dan Lowongan Tersimpan</summary>

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/12-profile.png" width="220" alt="12. Profile"><br><sub>12. Halaman Profil</sub></td>
    <td align="center" valign="top"><img src="assets/13-profile-edit.png" width="220" alt="13. Edit Profile"><br><sub>13. Edit Profil dan Foto</sub></td>
    <td align="center" valign="top"><img src="assets/14-notif1.png" width="220" alt="14. Notifikasi Kosong"><br><sub>14. Notifikasi (Kosong)</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/15-notif2.png" width="220" alt="15. Daftar Notifikasi"><br><sub>15. Notifikasi Hasil Seleksi</sub></td>
    <td align="center" valign="top"><img src="assets/16-saved1.png" width="220" alt="16. Saved Kosong"><br><sub>16. Lowongan Tersimpan (Kosong)</sub></td>
    <td align="center" valign="top"><img src="assets/17-saved2.png" width="220" alt="17. Daftar Saved"><br><sub>17. Daftar Lowongan Tersimpan</sub></td>
  </tr>
</table>

</details>

<details>
<summary>5. Pengaturan, Status Lamaran, Bantuan, dan Logout</summary>

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/18-settings.png" width="180" alt="18. Settings"><br><sub>18. Menu Settings</sub></td>
    <td align="center" valign="top"><img src="assets/19-status.png" width="180" alt="19. Status Lamaran"><br><sub>19. Tracker Status Lamaran</sub></td>
    <td align="center" valign="top"><img src="assets/20-hlp.png" width="180" alt="20. Help"><br><sub>20. Help dan Support (WhatsApp)</sub></td>
    <td align="center" valign="top"><img src="assets/21-logout.png" width="180" alt="21. Logout"><br><sub>21. Dialog Konfirmasi Logout</sub></td>
  </tr>
</table>

</details>

---

### Alur Platform Web

<details>
<summary>1. Panel Super Admin (/admin)</summary>

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/admin1.png" width="400" alt="Admin Companies"><br><sub>Daftar Perusahaan (Companies)</sub></td>
    <td align="center" valign="top"><img src="assets/admin2.png" width="400" alt="Admin Internships"><br><sub>Daftar Lowongan (Internships)</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/admin3.png" width="400" alt="Admin Internship Applies"><br><sub>Daftar Seluruh Lamaran (Internship Applies)</sub></td>
    <td align="center" valign="top"><img src="assets/admin4.png" width="400" alt="Admin Categories"><br><sub>Manajemen Kategori (Categories)</sub></td>
  </tr>
</table>

</details>

<details>
<summary>2. Panel Perusahaan (/company dan /company/edit)</summary>

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/company1.png" width="400" alt="View Company Profile"><br><sub>Detail Profil Perusahaan</sub></td>
    <td align="center" valign="top"><img src="assets/company2.png" width="400" alt="Lengkapi Profil Perusahaan"><br><sub>Form Lengkapi Profil Perusahaan (Livewire)</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/company3.png" width="400" alt="Your Internships"><br><sub>Kelola Lowongan dan Jumlah Pelamar</sub></td>
    <td align="center" valign="top"><img src="assets/company4.png" width="400" alt="Company Applicants"><br><sub>Daftar Pelamar (Pending, Approved, Rejected)</sub></td>
  </tr>
</table>

</details>

<details>
<summary>3. Halaman Guest, Autentikasi Web, dan Halaman Error</summary>

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/guest1.png" width="270" alt="Landing Page"><br><sub>Landing Page</sub></td>
    <td align="center" valign="top"><img src="assets/guest2.png" width="270" alt="Login Web"><br><sub>Login Web</sub></td>
    <td align="center" valign="top"><img src="assets/guest3.png" width="270" alt="Register Perusahaan"><br><sub>Registrasi Perusahaan</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/guest4.png" width="400" alt="Coming Soon Page"><br><sub>Halaman Coming Soon</sub></td>
    <td align="center" valign="top"><img src="assets/guest5.png" width="400" alt="Custom 404 Page"><br><sub>Custom Halaman 404</sub></td>
  </tr>
</table>

</details>

---

## Menjalankan Proyek Secara Lokal

### Prasyarat
- PHP `>= 8.2` dan Composer
- Node.js & NPM (untuk aset Vite pada Laravel bila diperlukan)
- Flutter SDK (Dart SDK `^3.7.0`) dan Android Studio / Emulator

### 1. Setup Backend (`cari_magang_be`)

```bash
git clone https://github.com/Ridhsuki/final-project-cari-magang.git
cd final-project-cari-magang/cari_magang_be

composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

Catatan untuk pengujian lokal:
- Seeder `DummyData` membuat data awal kategori, akun pencari magang (`role: user`), akun perusahaan (`role: company`), lowongan, serta contoh lamaran dengan password default `password`.
- Untuk masuk ke panel `/admin`, buat atau ubah `role` salah satu akun di database menjadi `admin`.

### 2. Setup Aplikasi Mobile (`cari_magang_fe`)

```bash
cd ../cari_magang_fe
flutter pub get
```

Secara default, seluruh file service di `lib/data/datasource/services/` mengarah ke server produksi `https://magangapp.ridhsuki.my.id/api`. Jika ingin menghubungkan aplikasi ke backend lokal, ubah nilai `baseUrl` pada file service tersebut ke alamat server lokal Anda (misalnya `http://10.0.2.2:8000/api` untuk Android Emulator atau IP jaringan lokal untuk perangkat fisik), lalu jalankan aplikasi:

```bash
flutter run
```

---

## Tim Pengembang

Dalam pengerjaan proyek ini, pembagian peran utama tim tersusun sebagai berikut (bagian pemrograman dikerjakan secara kolaboratif dan saling membantu antaranggota saat dibutuhkan):

| Nama | Peran | Tautan |
| :--- | :--- | :--- |
| **Basuki Ridho** | Programmer (Backend Developer) | [GitHub](https://github.com/Ridhsuki) · [LinkedIn](https://www.linkedin.com/in/basuki-ridho/) · [Portofolio IDN](https://portofolio.politeknikidn.id/mahasiswa/mseNzuF6dg) |
| **Mustafa Hadil Ulya** | Programmer (Mobile Developer) | [GitHub](https://github.com/IniBedil) · [LinkedIn](https://www.linkedin.com/in/mustafa-hadil-ulya-7a68772a1/) · [Portofolio IDN](https://portofolio.politeknikidn.id/mahasiswa/18AjYiTBZP) |
| **Zaqy Firdhaus** | UI/UX Designer | [LinkedIn](https://www.linkedin.com/in/zaqy-firdhaus/) · [Portofolio IDN](https://portofolio.politeknikidn.id/mahasiswa/6142XbkLVE) |
