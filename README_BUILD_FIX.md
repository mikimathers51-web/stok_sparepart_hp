# Perbaikan build Android dan Windows (log 131944819152)

## Error yang diperbaiki

### 1. Windows — `unzip: command not found` (exit code 127)
`subosito/flutter-action` memakai `setup.sh` (Git Bash) yang membutuhkan perintah `unzip`.
Di runner `windows-latest` kadang `unzip` tidak ada di PATH.

**Perbaikan:** langkah `Install unzip for Flutter setup (Windows)` sebelum Set up Flutter
(menggunakan Chocolatey + memastikan PATH Git Bash).

### 2. Android — Maven Central HTTP 429 Too Many Requests
Gradle gagal mengunduh `kotlin-stdlib` / `kotlin-gradle-plugins-bom` karena rate-limit Maven.

**Perbaikan:**
- `android/gradle.properties`: timeout & retry repository lebih panjang
- Workflow: build APK diulang sampai 4 kali dengan jeda bertambah (45s, 90s, 135s)
- `compileOptions` / `jvmTarget` dinaikkan ke Java 17 (cocok AGP 8.5.2)

Versi yang dipakai (tetap stabil):
- Android Gradle Plugin 8.5.2
- Kotlin 2.0.21
- Gradle Wrapper 8.7

## Cara build ulang di GitHub

1. Commit workflow yang sudah diperbaiki ke repo:
   - `.github/workflows/build-android-windows-from-zip.yml`
   - (opsional) `.github/workflows/build-from-zip.yml` — isi sama
2. Upload ZIP proyek Flutter yang sudah diperbaiki ini ke **root** repository
   (file `*.zip` di root; workflow mengambil ZIP terbaru).
3. Push → Actions akan:
   - mengekstrak ZIP
   - build Android release APK
   - build Windows x64 portable ZIP
4. Unduh artifact dari tab Actions setelah job selesai.

Catatan: 429 Maven bersifat sementara; retry di workflow + gradle.properties biasanya cukup.
