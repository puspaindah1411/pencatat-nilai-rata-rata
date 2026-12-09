<p align="center">
  <img width="200" height="207" alt="logo nilai board" src="https://github.com/user-attachments/assets/c490f2aa-c393-4db4-95b9-65c3fb91a2b9" />
</p>

<h1 align="center">Nilai Board</h1>

<p align="center">
  <strong>Sistem Pencatat Nilai dan Rata-Rata</strong>
</p>

<p align="center">
  Aplikasi berbasis web untuk memudahkan pencatatan nilai serta perhitungan rata-rata secara cepat, rapi, dan terstruktur.
</p>

## Tentang Nilai Board
 
Nilai Board merupakan aplikasi web yang dikembangkan untuk mendukung pencatatan nilai dan pengelolaan data akademik sekolah. Guru dapat memasukkan nilai Tugas, UTS, dan UAS, lalu sistem menghitung nilai akhir, predikat, dan status ketuntasan secara otomatis. Siswa dapat melihat nilainya sendiri, sedangkan admin mengelola data guru, siswa, kelas, mata pelajaran, dan akun pengguna.
 
## Fitur Aplikasi
 
### Admin
 
- Melihat ringkasan data dan grafik (tren rata-rata nilai dan distribusi nilai)
- Mengelola data guru: NIP, jenis kelamin, telepon, alamat, mata pelajaran yang diajar, dan wali kelas
- Mengelola data siswa: NIS, kelas, jenis kelamin, alamat, dan telepon
- Mengelola data kelas dan mata pelajaran (beserta guru pengampu)
- Mengelola akun guru dan siswa (ubah username dan reset password)
 
### Guru
 
- Login dan melihat mata pelajaran yang diampu
- Input nilai Tugas, UTS, dan UAS dengan validasi 0-100
- Mengedit dan menghapus nilai
- Mengatur bobot nilai dan KKM per mata pelajaran
- Rekap nilai kelas dengan filter kelas, mapel, semester, dan tahun ajaran
- Melihat peringkat dan statistik kelas
- Mencetak laporan dan mengunduh rekap dalam format CSV
 
### Siswa
 
- Login dan melihat nilai sendiri (Tugas, UTS, UAS, nilai akhir, predikat, dan status KKM)
- Melihat rata-rata nilai
- Filter nilai berdasarkan mata pelajaran, semester, dan tahun ajaran
- Mencetak daftar nilai

## Aturan Perhitungan Nilai
 
| Komponen | Ketentuan |
| --- | --- |
| Nilai akhir | (Tugas x bobot Tugas + UTS x bobot UTS + UAS x bobot UAS) / 100 |
| Bobot bawaan | Tugas 30%, UTS 30%, UAS 40% (bisa diubah per mata pelajaran) |
| KKM bawaan | 75 (bisa diubah per mata pelajaran) |
| Predikat | A: 90 ke atas, B: 80 ke atas, C: 70 ke atas, D: di bawah 70 |
| Status | Tuntas bila nilai akhir lebih besar atau sama dengan KKM |
 
## Teknologi yang Digunakan
 
| Teknologi | Kegunaan |
| --- | --- |
| HTML | Struktur halaman |
| CSS | Tampilan aplikasi |
| PHP | Logika aplikasi dan autentikasi pengguna |
| MySQL | Penyimpanan data |
| XAMPP / Laragon | Server lokal (Apache, MySQL, PHP) |

## Desain UI/UX dan Wireframe
 
Desain antarmuka Nilai Board mencakup dua bagian utama:
 
- **UI Design:** rancangan visual tampilan aplikasi.
- **Wireframe:** rancangan struktur dan tata letak halaman aplikasi.
 
Seluruh rancangan dapat dilihat melalui Figma berikut:
 
[Figma — RPL](https://www.figma.com/design/NNzHE6JgHGVHLidKCoQufS/RPL?node-id=0-1&p=f&t=epJFfqWuReuktEDi-0)
 
## Struktur Repository
 
```
sekolah_nilai/
├── css/
│   └── style.css
├── admin_akun.php
├── admin_dashboard.php
├── admin_guru.php
├── admin_kelas.php
├── admin_mapel.php
├── bobot_kkm.php
├── config.php
├── database.sql
├── functions.php
├── guru_dashboard.php
├── header_dashboard.php
├── index.php
├── input_nilai.php
├── install.php
├── kelola_siswa.php
├── logo nilai board.png
├── logout.php
├── migrate.sql
├── migrate_guru_siswa.sql
├── proses_login.php
├── rekap_kelas.php
└── siswa_dashboard.php
```
 
## Cara Instalasi
 
1. Aktifkan XAMPP atau Laragon (Apache dan MySQL), lalu buat database bernama `sekolah`.
2. Buka phpMyAdmin, pilih database `sekolah`, pilih **Import**, lalu unggah `database.sql`.
3. Salin folder proyek ke `htdocs/sekolah_nilai`, lalu sesuaikan `config.php` bila perlu.
4. Buka `http://localhost/sekolah_nilai/install.php` untuk membuat akun admin pertama, lalu **hapus file `install.php`**.
5. Login melalui `http://localhost/sekolah_nilai/index.php`.
 

## Struktur Tabel Database
 
| Tabel | Isi |
| --- | --- |
| `users` | Akun login (admin, guru, siswa) |
| `guru_detail` | NIP, jenis kelamin, alamat, dan telepon guru |
| `kelas` | Data kelas dan wali kelas |
| `siswa` | Data siswa |
| `mapel` | Mata pelajaran dan guru pengampu |
| `bobot_mapel` | Bobot nilai dan KKM per mata pelajaran |
| `nilai` | Nilai Tugas, UTS, dan UAS per siswa |
