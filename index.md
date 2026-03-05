# Pemrograman Piranti Bergerak (Flutter) — Setup VSCode + Emulator/HP

Dokumen ini adalah *README* untuk setup lingkungan Flutter menggunakan **VS Code**. Cocok untuk Windows / Linux / macOS.

---

Untuk saat ini, kita tentukan ruang lingkup mobile programming sebagai berikut:
- Fokus pada **Flutter** (cross-platform framework dari Google)
- Target platform: **Android** (karena setup iOS di Windows/Linux lebih rumit)
- IDE: **VS Code** (ringan, mudah setup, banyak extensions). Jika ada yang lebih nyaman pakai IDE/Editor/Environment lain seperti Antigravity, Windsurf, Cursor, Android Studio, IntelliJ, dll, silakan sesuaikan dengan dokumentasi resmi Flutter.

---

## 0) Cheklist Setup Awal

- Install VS Code
- Install **VS Code extensions** (Flutter + Dart)
- Install **Flutter SDK**
  - Pastikan `flutter` ada di PATH
  - Jalankan `flutter doctor` tanpa error
- Pilih target run:
  - **Android Emulator**: Install Android Studio + AVD
  - **HP Android**: Aktifkan Developer Options + USB Debugging + driver USB (Windows) + kabel data

---

## 1) Rekomendasi VS Code Extensions

### Wajib (Flutter dev)
- **Flutter** (publisher: Dart Code)  
- **Dart** (publisher: Dart Code)

### Sangat disarankan
- **Flutter Widget Snippets** (snippets widget)
- **Error Lens** (tampilkan error inline yang jelas)
- **Material Icon Theme** (ikon folder lebih jelas)
- **Bracket Pair Colorizer 2** *(opsional; VSCode modern sudah punya bracket coloring bawaan)*
- **Prettier** *(opsional; untuk project yang juga punya JS/TS/JSON formatting—Flutter/Dart pakai formatter bawaan Dart)*

### Kalau mau untuk debugging/log
- **Log File Highlighter** *(opsional)*
- **REST Client** *(opsional; test API langsung dari VSCode)*

> Catatan: Untuk formatting Dart/Flutter, VSCode + Dart extension sudah menyediakan formatter standar. Biasanya tidak perlu plugin formatter lain. Jadi, setup minimal cukup install Flutter + Dart extension saja. Bagian "Sangat disarankan" dan "Debugging/log" bisa dipilih sesuai kebutuhan dan preferensi masing-masing.

---

## 2) Opsi Menjalankan Aplikasi

### Opsi A — Android Emulator (via Android Studio)
**Kapan cocok:** laptop cukup kuat (RAM 8GB+ ideal), ingin testing konsisten.

**Butuh:**
- Android Studio (untuk **Android SDK** + **AVD Emulator**)
- Virtualization ON (BIOS: Intel VT-x / AMD-V)
- Driver akselerasi (Windows: WHPX / Android Emulator Hypervisor Driver)

**Alur singkat:**
1. Install Android Studio
2. Buka **SDK Manager** → install:
   - Android SDK Platform (pilih 1 API level, misal API 34/33)
   - Android SDK Build-Tools
   - Android Emulator
   - Android SDK Platform-Tools
3. Buka **AVD Manager** → Create Virtual Device (misal Pixel)
4. Start emulator → lalu di terminal:
   ```bash
   flutter devices
   flutter run
   ```

### Opsi B — HP Android (untuk “laptop kentang”)
**Kapan cocok:** emulator berat / lemot, atau tidak ada virtualisasi.

**Butuh:**
- Kabel USB data yang bagus
- Aktifkan Developer Options + USB Debugging

**Langkah:**
1. Di HP: Settings → About phone → tap **Build number** 7x → Developer options muncul
2. Developer options → ON:
   - **USB debugging**
3. Colok USB → di PC jalankan:
   ```bash
   flutter devices
   flutter run
   ```
4. Jika muncul prompt “Allow USB debugging” di HP → pilih Allow.

> Tips: Jika device tidak muncul, cek `adb devices` (Platform-Tools harus ada) dan pastikan driver USB (Windows) terpasang.

---

## 3) Install Flutter SDK — Windows

### 3.1 Download & Extract
1. Download Flutter SDK (zip) dari situs resmi Flutter.
2. Extract ke folder tanpa spasi dan tanpa hak admin yang ribet, contoh:
   - `C:\src\flutter`

### 3.2 Set PATH
Tambahkan `C:\src\flutter\bin` ke **Environment Variables → Path**.

**Cek:**
```bash
flutter --version
flutter doctor
```

### 3.3 Install Android toolchain (untuk Android)
Cara paling gampang:
- Install **Android Studio** (lihat bagian emulator)
- Pastikan Android SDK ter-install

Setelah itu jalankan:
```bash
flutter doctor --android-licenses
```
Terima semua license (y).

### 3.4 Jalankan dari VS Code
1. Install extension Flutter + Dart
2. Buka folder project Flutter
3. Pilih device (pojok kanan bawah) → Run (F5) atau terminal:
   ```bash
   flutter run
   ```

---

## 4) Install Flutter SDK — Linux

**Install dependencies umum:**
```bash
sudo apt update
sudo apt install -y curl git unzip xz-utils zip libglu1-mesa
```

**Download & extract Flutter SDK:**
- Taruh di `~/development/flutter` atau `/opt/flutter` (butuh sudo).

**Set PATH (bash):**
Tambahkan ke `~/.bashrc`:
```bash
export PATH="$PATH:$HOME/development/flutter/bin"
```
Lalu:
```bash
source ~/.bashrc
flutter --version
flutter doctor
```


---

## 5) Install Flutter SDK — macOS

### 5.1 Install (cara umum)
- Download Flutter SDK dan extract ke:
  - `~/development/flutter` (contoh)

### 5.2 Set PATH (zsh default)
Tambahkan ke `~/.zshrc`:
```bash
export PATH="$PATH:$HOME/development/flutter/bin"
```
Lalu:
```bash
source ~/.zshrc
flutter --version
flutter doctor
```

---

## 6) Buat Project & Run

### 6.1 Buat project baru
```bash
flutter create hello_app
cd hello_app
```

### 6.2 Jalankan
- Pastikan emulator ON atau HP terhubung
```bash
flutter devices
flutter run
```

### 6.3 Hot reload (saat app berjalan)
Di terminal `flutter run`:
- Tekan `r` untuk hot reload
- Tekan `R` untuk hot restart

---

## 7) Troubleshooting

### `flutter` tidak dikenali
- PATH belum benar. Pastikan `.../flutter/bin` sudah masuk PATH.
- Tutup & buka ulang terminal/VSCode setelah ubah PATH.

### Emulator tidak muncul
- Pastikan Android Studio + SDK + Emulator terinstall.
- Pastikan virtualization ON di BIOS.
- Cek `flutter doctor` dan `flutter devices`.

### HP tidak terdeteksi
- Cek kabel USB (data, bukan charging-only)
- Pastikan USB Debugging ON
- (Windows) install USB driver vendor (Samsung/Xiaomi/dll) bila perlu
- Cek:
  ```bash
  adb devices
  ```

