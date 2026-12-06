# BFresh Android WebView project (galeri & kamera)

Project Android native wrapper untuk halaman BFresh. `MainActivity.java` mengaktifkan WebView file chooser (`onShowFileChooser`) dengan fallback ke Android file picker. Halaman BFresh berada di `app/src/main/assets/index.html`.

## Build
- Android Gradle Plugin: 8.7.3
- Gradle: 8.9 atau yang kompatibel
- JDK: 17
- Android SDK Platform: 35
- Buka folder proyek di Android Studio atau IDE Android yang mendukung Gradle, lalu Build APK.

## Penting
- ZIP ini adalah **proyek sumber**, bukan APK yang sudah jadi.
- Belum dikompilasi atau diuji di perangkat pengguna.
- Galeri memakai Android file picker; izin penyimpanan luas tidak diperlukan.
- Kamera langsung bergantung pada dukungan WebView/perangkat dan izin kamera.
- Halaman HTML memuat Tailwind CSS dan Google Fonts dari internet, jadi sebagian tampilan masih membutuhkan koneksi.
- Backup data sebelum mengganti aplikasi. Data browser dan data aplikasi WebView tidak otomatis sama.
