# PTT Jarkom

PTT Jarkom adalah fork Android berbasis source code **TS3 Mobile 1.5.0** untuk komunikasi suara melalui server TeamSpeak 3.

## Fitur yang diwarisi dari basis TS3 Mobile

- Koneksi langsung ke server TeamSpeak 3.
- Protokol TS3 melalui modul `ts3-protocol` dan pustaka `ts3j`.
- Audio suara berbasis Opus melalui modul native `audio-opus`.
- Mode Push-to-Talk, continuous, voice gate, dan Off.
- Floating PTT untuk digunakan ketika aplikasi lain sedang terbuka.
- Daftar channel, perpindahan channel, chat, dan bookmark beberapa server.
- Identitas pengguna dan pengelolaan koneksi.

## Status fork PTT Jarkom

Source engine dan fitur komunikasi berasal dari TS3 Mobile. Perubahan awal fork ini:
- Nama aplikasi Android: **PTT Jarkom**.
- Application ID: `com.pttjarkom.android`.
- Versi awal fork: `1.0.0`.
- Namespace kode internal tetap `io.github.ts3mobile.app` untuk menghindari perubahan massal package/import.

Ikon, warna, dan tata letak khusus PTT Jarkom masih dapat disesuaikan pada tahap branding berikutnya. Ini bukan aplikasi resmi TeamSpeak dan tidak berafiliasi dengan TeamSpeak Systems GmbH.

## Persyaratan build

- Android Studio versi yang mendukung Android Gradle Plugin 8.7.
- JDK 17.
- Android SDK Platform 35.
- Android NDK `27.0.12077973`.
- CMake `3.22.1`.

Build APK debug:

**Windows**
```bat
gradlew.bat assembleDebug
```

**Linux/macOS**
```bash
./gradlew assembleDebug
```

APK debug akan berada di:
`app/build/outputs/apk/debug/app-debug.apk`.

Pada GitHub Actions, unduh artifact bernama `ptt-jarkom-apk-<commit>` dari halaman run. Artifact berisi APK debug dan release unsigned jika kedua target berhasil dibuat.

## GitHub Actions

Workflow Android CI tersedia di `.github/workflows/android.yml`. Workflow menjalankan test, lint, build APK debug/release, serta regression test emulator. Jika seluruh job berhasil, workflow mengunggah artifact `ptt-jarkom-apk-<commit>` berisi APK debug dan release unsigned. Setelah repositori GitHub dibuat, unggah seluruh isi folder `PTT-Jarkom` (termasuk folder tersembunyi `.github`).

Sebelum mengaktifkan fitur pemeriksaan update dalam aplikasi, ubah `PROJECT_REPOSITORY` di:
`app/src/main/java/io/github/ts3mobile/app/ProjectLinks.kt`

menjadi `USERNAME_GITHUB/PTT-Jarkom` sesuai akun dan nama repositori Anda. Nilai awal saat ini adalah placeholder.

## Profil server pengujian

Nilai awal formulir koneksi sudah diatur ke `103.122.65.59:9987` dengan nickname `PTT Jarkom` dan password server kosong. Pengguna tetap harus menekan Connect secara manual. Rincian ada di `SERVER-PENGUJIAN.md`.

## Pengujian koneksi nyata

Build APK saja belum membuktikan koneksi ke server Anda. Uji pada perangkat Android dengan server TeamSpeak 3 yang dapat dijangkau, lalu periksa:
1. Koneksi dan autentikasi server.
2. Daftar channel dan masuk channel.
3. Channel berpassword.
4. Suara masuk dan keluar.
5. PTT ditekan = mikrofon mengirim suara; dilepas = transmisi berhenti.
6. Floating PTT ketika aplikasi berada di latar depan aplikasi lain.

Alamat server, port, aturan firewall, dan kredensial belum dimasukkan karena harus berasal dari konfigurasi server Anda.

## Lisensi dan atribusi

Fork ini mempertahankan lisensi Apache-2.0 dan pemberitahuan hak cipta proyek sumber. Komponen pihak ketiga tetap mengikuti lisensinya masing-masing; lihat `LICENSE`, `NOTICE`, dan `THIRD_PARTY_NOTICES.md`.

Sumber upstream: https://github.com/monet4070/ts3-mobile
