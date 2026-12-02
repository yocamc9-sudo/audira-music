# Audira

Pemutar musik web (satu file HTML) dengan tema Biru, Oranye, dan Hitam, tampilan kaca blur, pencarian lagu, playlist, dan mode offline.

## Isi repo
- `index.html` — aplikasi utama
- `manifest.webmanifest`, `icon.svg` — agar bisa dipasang di layar utama (PWA)

## Upload ke GitHub
1. Buat repository baru di github.com (misal `audira`).
2. Klik **Add file > Upload files**, lalu seret semua file dari zip ini, klik **Commit changes**.
3. Buka **Settings > Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu sebentar, aplikasi tersedia di `https://USERNAME.github.io/audira/`.

## Jadi APK
1. Aktifkan GitHub Pages dan pastikan aplikasi terbuka di `https://USERNAME.github.io/audira/`.
2. Buka [pwabuilder.com](https://www.pwabuilder.com), tempel link tadi, tekan Start.
3. Pilih **Package For Stores > Android**, isi Package ID (misal `com.username.audira`), lalu Generate dan unduh.
4. Ekstrak zip hasil unduhan, install file `.apk` di HP.

## API
Lagu dicari lewat `https://api-cloud.my.id/downloader/ytplayv2?q=...`
