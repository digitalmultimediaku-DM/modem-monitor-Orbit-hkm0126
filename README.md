# HKM0126 Modem Monitor (Auto-Build APK via GitHub Actions)

Proyek Android (Kotlin) untuk memantau, auto-login, melewati popup `"The password strength is low"`, melakukan *auto-reconnect*, dan *restart* modem **HKM0126 (Telkomsel Orbit / LTE International Ltd.)**.

Sudah dilengkapi workflow **GitHub Actions** (`.github/workflows/build-apk.yml`) sehingga Anda **tidak perlu Android Studio atau PC** untuk membuat file `.apk`.

## Cara Build APK dari HP via GitHub
1. Buat repositori baru di GitHub (misalnya `hkm0126-modem-monitor`).
2. Upload seluruh isi folder `HKM0126ModemMonitor` (termasuk folder `.github/workflows/build-apk.yml`) ke branch `main`.
3. Buka tab **Actions** di repositori GitHub Anda.
4. Tunggu workflow **Build Android APK** selesai (ikon centang hijau, sekitar 2–4 menit). Jika belum jalan otomatis, klik **Run workflow**.
5. Klik hasil build terbaru, scroll ke bagian **Artifacts**, lalu unduh **HKM0126-Modem-Monitor-debug-apk**.
6. Ekstrak file ZIP hasil unduhan untuk mendapatkan `app-debug.apk`, lalu install di HP Anda.
7. Setelah terpasang, atur **Baterai → Tidak Dibatasi (Unrestricted)** agar *watchdog* tetap aktif di latar belakang.

## Menyesuaikan Endpoint API Lokal HKM0126
Agar tombol otomatis **Reconnect Data** dan **Restart Modem** cocok dengan firmware modem Anda, buka Web Admin (`http://192.168.100.1` atau `192.168.8.1`), cek path URL aksi lewat *Inspect → Network*, lalu masukkan di menu **Pengaturan → Endpoint API Lokal** di dalam aplikasi.
