# Build APK dari HP dengan GitHub Actions

1. Buat repository GitHub baru (mis. `bfresh-android`) dan set sebagai Private.
2. Ekstrak ZIP proyek ini di HP, lalu unggah seluruh ISI folder `BFresh_Android_Project` ke repository (pertahankan struktur folder, termasuk `.github/workflows/build-apk.yml`).
3. Buka tab Actions di repository. Jika diminta, izinkan GitHub Actions.
4. Jalankan workflow `Build BFresh APK` melalui tombol Run workflow, atau tunggu build otomatis setelah commit ke branch main.
5. Buka hasil workflow yang selesai, lalu unduh artifact `BFresh-debug-apk`.
6. Ekstrak artifact ZIP dan instal `app-debug.apk` di HP untuk pengujian.

Catatan: APK debug ini untuk uji coba. Proyek belum diuji di perangkat pengguna. Backup data sebelum mengganti aplikasi. Nama paket `id.biamarket.kasir` dipertahankan; jika aplikasi lama memakai paket berbeda, Android mungkin memasangnya sebagai aplikasi terpisah.
