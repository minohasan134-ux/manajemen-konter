PEMBARUAN LOGO MANajemen KONTER

Pembaruan ini mengganti logo pada halaman login, ikon sidebar, Informasi Aplikasi, serta sumber ikon launcher Android. Nama aplikasi tetap Manajemen Konter dan kredit Developer: Andri Syarif tetap dipertahankan.

CARA MEMASANG SOURCE UPDATE
1. Ekstrak ZIP ini ke folder proyek GitHub yang sudah digunakan (folder yang berisi package.json). Izinkan penggabungan dan penggantian file.
2. Dari Termux, masuk ke folder proyek tersebut.
3. Jalankan:
   git add www/index.html www/brand-mark.png assets/icon.png assets/icon-only.png .github/workflows/build-apk.yml README-LOGO-UPDATE.txt
   git commit -m "Update logo aplikasi dan ikon Android"
   git push
4. Buka tab Actions repository dan tunggu build berstatus hijau (success).
5. Unduh artifact manajemen-konter-debug-apk dari RUN PALING BARU, ekstrak, lalu pasang APK sebagai pembaruan di atas aplikasi lama.

PENTING
- Jangan uninstall aplikasi lama dan jangan pilih Hapus data. Pasang APK baru langsung di atas aplikasi lama agar data localStorage tetap ada.
- Jika Android menolak pembaruan karena tanda tangan berbeda, berhenti dulu; jangan uninstall sebelum data di-backup.
- Pastikan APK yang dipasang berasal dari run Actions setelah commit pembaruan logo.
