# Manajemen Keuangan Apotek (Android)

Versi Android dari aplikasi web Manajemen Keuangan Apotek, dibungkus dengan Capacitor.
Semua fitur berjalan offline (pustaka Excel sudah tertanam).

## Cara mendapatkan APK
1. Buat repositori baru di GitHub, lalu unggah **seluruh isi folder ini** (termasuk folder `.github`).
2. Buka tab **Actions** > **Build APK** > **Run workflow** (otomatis jalan juga saat push).
3. Setelah selesai (sekitar 5-8 menit), buka run tersebut, unduh **Manajemen-Keuangan-Apotek-APK** di bagian *Artifacts*, ekstrak, lalu pasang `app-debug.apk` di ponsel.

## Ikon aplikasi
`icon.png` (1024x1024) sudah disertakan di folder utama; workflow membuat semua ukuran ikon Android otomatis. Ganti file ini untuk mengubah ikon.

## Mengubah aplikasi
Edit `www/index.html`, lalu push. APK dibuild ulang otomatis.
