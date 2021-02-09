## Spesifikasi minimum server
1. PHP >= 7.3 ,
1. MySQL atau MariaDB,

## Pesiapan
pastikan dikomputer anda sudah terinstall
1. [xamp](https://www.apachefriends.org/download.html)
1. [Composer](https://getcomposer.org/download/)

## Tahapan Install

1. Buka Folder `C:\xampp\htdocs` 
1. Clone Repo Melalui Terminal Dengan Perintah : `git clone https://github.com/OpenSID/OpenDK.git`
1. `cd openDK`
1. `composer install`
1. `cp .env.example .env`
1. Hapus file `storage/installed` kalau ada.
1. Di browser anda, buka url aplikasi anda, misalnya `https://localhost/openDK/public/install`.
1. Installer akan otomatis terbuka. Klik _Cek Kebutuhan_.

![dk-installer-1](https://user-images.githubusercontent.com/249563/57964574-744b0780-798b-11e9-964f-8667472c8636.jpg)

9. Periksa semua _Kebutuhan Server_ terpenuhi (hijau). Klik _Cek Hak Akses_.

![dk-installer-2](https://user-images.githubusercontent.com/249563/57964575-744b0780-798b-11e9-8594-9a57de6ba132.jpg)

10. Periksa semua _Hak Akses_ terpenuhi (hijau). Klik _Konfigurasi Lingkungan_.

![dk-installer-3](https://user-images.githubusercontent.com/249563/57964576-744b0780-798b-11e9-8b1a-97f94c75cd49.jpg)

11. Pilih _Classic Text Editor_.

![dk-installer-4 1](https://user-images.githubusercontent.com/249563/57964661-deb07780-798c-11e9-962c-43a8cc3fcaff.jpg)

12. Di _Classic Environment Editor_, ubah teks untuk file `.env` seperti ditunjukkan di gambar berikut. Setelah menyimpan file `.env`, klik _Simpan dan Pasang` untuk menjalankan install.

![dk-installer-4](https://user-images.githubusercontent.com/249563/57964577-74e39e00-798b-11e9-93e2-9e589ed3c0d0.jpg)

13. Tampilan berikut menunjukkan install telah berhasil. Klik _Klik disini untuk keluar_ untuk membuka OpenDK.

![dk-installer-5](https://user-images.githubusercontent.com/249563/57964578-74e39e00-798b-11e9-842c-30ff4b7a1170.jpg)
![dk-installer-6](https://user-images.githubusercontent.com/249563/57964579-757c3480-798b-11e9-8a43-e408cc2734c7.jpg)


