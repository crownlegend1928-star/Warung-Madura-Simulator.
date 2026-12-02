# Warung Madura Simulator — Android wrapper

Proyek ini membungkus `index.html` asli menjadi aplikasi Android berbasis WebView. File game disimpan lokal di dalam APK, sehingga game dapat dibuka tanpa hosting/server. Koneksi internet tetap diperlukan untuk fitur YouTube dan aset eksternal yang memang dimuat dari internet.

## Cara membuat APK hanya dengan HP

1. Ekstrak ZIP ini.
2. Buat repository baru di GitHub (contoh: `warung-madura-android`).
3. Upload **semua isi folder proyek** ke repository (bukan folder ZIP-nya).
4. Buka tab **Actions** di repository.
5. Pilih workflow **Build APK** lalu tekan **Run workflow**. Jika workflow belum muncul, lakukan satu commit/push terlebih dahulu.
6. Tunggu sampai proses hijau/berhasil.
7. Buka hasil run, cari bagian **Artifacts**, lalu unduh `Warung-Madura-Simulator-APK`.
8. Ekstrak file artifact dan instal `app-debug.apk` di Android. Jika diminta, izinkan instalasi dari sumber tersebut.

## YouTube di HP dalam game

HTML asli sudah memiliki integrasi `Android.ytShow(...)` dan `Android.ytStop()`. Aplikasi ini menyediakan bridge Android dan WebView YouTube terpisah yang ditampilkan tepat di area panel YouTube game, sehingga halaman YouTube dapat disentuh dan digunakan.

- Game berjalan dari file lokal APK.
- YouTube memerlukan internet.
- Pemutaran, login, atau beberapa fitur YouTube bisa dibatasi oleh kebijakan Google/WebView atau versi Android System WebView. Jika YouTube menolak berjalan di WebView pada perangkat tertentu, gunakan tombol buka YouTube di browser/aplikasi YouTube.
- APK hasil workflow adalah **debug APK** untuk uji coba. Untuk rilis Play Store, buat signing key dan build release APK/AAB yang ditandatangani sendiri.

## Mengganti game
Ganti `app/src/main/assets/index.html` dengan file HTML game versi terbaru, pertahankan nama `index.html`, lalu commit/push ulang ke GitHub. Jangan menghapus kode `ytPlace`, `ytStop`, dan bridge `Android.ytShow` dari HTML jika ingin panel YouTube native ini tetap berfungsi.

## Catatan
Isi game HTML disalin apa adanya dari file yang diberikan. Proyek ini hanya menambahkan pembungkus Android, izin internet, dan jembatan YouTube native.
