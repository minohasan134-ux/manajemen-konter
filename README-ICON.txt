PEMBARUAN IKON APLIKASI MANAJEMEN KONTER

1. Salin folder assets dan .github dari ZIP ini ke folder proyek manajemen-konter di HP.
2. Izinkan penggabungan/replace file build-apk.yml jika diminta.
3. Dari Termux, masuk ke folder proyek lalu jalankan:
   git add assets/icon-only.png .github/workflows/build-apk.yml
   git commit -m "Update ikon aplikasi Manajemen Konter"
   git push
4. Buka GitHub Actions dan tunggu workflow selesai.
5. Unduh artifact manajemen-konter-debug-apk yang baru.

Ikon launcher Android dibuat otomatis oleh @capacitor/assets pada saat build.
Jangan hapus data aplikasi lama saat memasang APK pembaruan.
