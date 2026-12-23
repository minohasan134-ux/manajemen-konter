MANAGEMENT KONTER - PROYEK APK ANDROID

Nama aplikasi: Manajemen Konter
Package ID: com.andrisyarif.manajemenkonter
Mode: Offline / data lokal pada perangkat

CARA BUILD APK MELALUI GITHUB ACTIONS
1. Ekstrak ZIP proyek ini.
2. Buat repository GitHub baru dan upload seluruh isi folder proyek.
3. Buka tab Actions pada repository.
4. Pilih workflow "Build Manajemen Konter APK".
5. Tekan Run workflow.
6. Setelah selesai, buka hasil workflow dan unduh artifact "manajemen-konter-debug-apk".
7. Ekstrak artifact ZIP, lalu install app-debug.apk di HP Android.

CATATAN
- Proyek ini membungkus versi HTML yang disediakan ke dalam Capacitor Android WebView.
- Data aplikasi tetap tersimpan lokal pada HP. Tidak ada server/database online.
- Backup data sebelum menghapus aplikasi atau mengganti HP.
- APK hasil workflow adalah debug APK untuk uji coba/distribusi langsung terbatas; untuk publikasi Play Store diperlukan penandatanganan release dan pengujian tambahan.
