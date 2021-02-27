## Spesifikasi minimum server
1. PHP >= 7.3 ,
1. MySQL atau MariaDB,

## Persiapan
pastikan dikomputer anda sudah terinstall
1. [xampp](https://www.apachefriends.org/download.html)
1. [Composer](https://getcomposer.org/download/)
1. [Git](https://git-scm.com/downloads)

## Tahapan Install

1. Buka Folder **`C:\xampp\htdocs`**, selanjutnya buka terminal CMD/Git Bash
1. Clone Repo Melalui Terminal Anda Dengan Perintah : **`git clone https://github.com/OpenSID/OpenDK.git`**
![dk-installer-4](https://github.com/dirgareborn/opendk-install/blob/main/Capture.JPG)
1. Selanjutnya ketik **`cd openDK`** 
1. **`composer install`**
1. **`php artisan storage:link`**
1. **`cp .env.example .env`** (Jika anda menggunakan CMD/Terminal bawaan Windows ganti **cp** menjadi **copy**)
1. Hapus file **`storage/installed`** kalau ada.
1. Di browser anda, buka url aplikasi anda, misalnya **`https://localhost/openDK/public/install`**.
1. Installer akan otomatis terbuka. Klik _Cek Kebutuhan_.

![dk-installer-1](https://raw.githubusercontent.com/dirgareborn/opendk-install/main/opendk-install-cekkebutuhan.JPG)

9. Periksa semua _Kebutuhan Server_ terpenuhi (hijau). Klik _Cek Hak Akses_.

![dk-installer-2](https://raw.githubusercontent.com/dirgareborn/opendk-install/main/opendk-install-cekhakakses.JPG)

10. Periksa semua _Hak Akses_ terpenuhi (hijau). Klik _Konfigurasi Lingkungan_.

![dk-installer-3](https://raw.githubusercontent.com/dirgareborn/opendk-install/main/opendk-install-konfigurasi-lingkungan.JPG)

11. Pilih _Classic Text Editor_.

![dk-installer-4 1](https://raw.githubusercontent.com/dirgareborn/opendk-install/main/opendk-install-penyetelan-lingkungan.JPG)

12. Di _Classic Environment Editor_, ubah teks untuk file `.env` seperti ditunjukkan di gambar berikut. Setelah menyimpan file `.env`, klik _Simpan dan Pasang` untuk menjalankan install.

![dk-installer-4](https://github.com/dirgareborn/opendk-install/blob/main/opendk-install-env.JPG)

13. Tampilan berikut menunjukkan install telah berhasil. Klik _Klik disini untuk keluar_ untuk membuka OpenDK.

![dk-installer-5](https://github.com/dirgareborn/opendk-install/blob/main/opendk-install-selesai.JPG)
![dk-installer-6](https://github.com/dirgareborn/opendk-install/blob/main/opendk-install-masuk-aplikasi.JPG)


