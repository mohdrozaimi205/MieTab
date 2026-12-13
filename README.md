# MieTab

Dashboard tablet untuk pantau **Laptop L** dan **Laptop D** serentak, sebelah-menyebelah: statistik CPU/RAM/GPU, kawalan media, Kunci PC dan Shutdown, serta jam, cuaca (zon waktu solat), to-do dan kalendar. Tema & design sama dengan MieDash, muat skrin Honor Pad X8.

| Bahagian | Fungsi |
|---|---|
| `web/index.html` | Dashboard — satu sumber untuk APK & web app |
| `app/` | Projek Android Studio (WebView penuh skrin, update automatik) |
| `web/MieTab.apk` + `web/version.json` | APK bertandatangan & maklumat versi untuk update dalam app |

Perlukan **MieDash Agent** (repo MieDash) berjalan di kedua-dua laptop, port 5005.

## Cara terbitkan update
1. Ubah `web/index.html` (naikkan `const VER`) — app terus dapat bila dibuka semula.
2. Jika APK berubah: letak APK baru sebagai `web/MieTab.apk`, naikkan `version.json` dan `VERSION`.
3. Push ke `main`.
