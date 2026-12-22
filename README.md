# BEAW Launcher v1.0

Launcher Android minimalis bertema Pure Titanium untuk perangkat Android 8.0+.

## Build APK
1. Ekstrak ZIP ini di PC.
2. Buka folder `BEAW_Launcher` menggunakan Android Studio.
3. Pastikan Android SDK Platform 35 dan JDK 17 tersedia.
4. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. APK debug berada di `app/build/outputs/apk/debug/app-debug.apk`.

## Memasang
Pindahkan APK ke HP, instal, tekan tombol Home, lalu pilih **BEAW Launcher** dan pilih **Always** jika ingin menjadikannya launcher default.

## Catatan
- Package: `com.beaw.launcher`
- Min SDK: 26 (Android 8.0)
- Target SDK: 35
- Tidak membutuhkan root.
- Aplikasi yang tampil berasal dari aplikasi launcher yang terpasang di perangkat.
- Ini proyek sumber Android, bukan APK yang sudah dikompilasi. Kompilasi membutuhkan Android SDK/Gradle.


## Build tanpa PC (GitHub Actions)
1. Buat repository GitHub baru dan unggah seluruh isi folder proyek ini.
2. Pastikan workflow berada di `.github/workflows/android.yml` pada branch `main`.
3. Buka tab **Actions** pada repository.
4. Pilih **Build BEAW Launcher APK**, lalu tekan **Run workflow** (atau tunggu build otomatis setelah push).
5. Setelah selesai, buka hasil run dan unduh artifact **BEAW-Launcher-debug**.
6. Ekstrak artifact ZIP untuk memperoleh `app-debug.apk`, lalu instal di Android.

Workflow menggunakan JDK 17, Android SDK 35, dan Gradle 8.9.
