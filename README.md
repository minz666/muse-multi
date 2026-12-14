# Muse Multi

**Muse Multi** (`com.museai.container`) adalah aplikasi Android native (Kotlin + Jetpack Compose) yang berfungsi sebagai *container multi-akun* untuk `https://muse.ai`, dengan isolasi sesi penuh per profil melalui `androidx.webkit` (`ProfileStore` & `WebViewCompat.setProfile`). UI memakai gaya **Neo-Bento**.

> **Versi saat ini:** `v1.3.5` (`versionCode 9`)

---

## Fitur Utama

### Dasar
- **Isolasi Sesi Multi-Profil (`androidx.webkit`)**: Setiap akun memiliki *cookies*, `localStorage`, dan penyimpanan WebView yang terisolasi melalui `ProfileStore` dan `WebViewCompat.setProfile`, lengkap dengan *Rename*, *Reset Sesi*, dan *Hapus Akun*.
- **3 Halaman Home + Mobile Bottom Navigation (`MobileFloatingNavDock`)**:
  - **Akun (`AccountSwitcherScreen`)**: Daftar profil akun dengan filter status (`Semua`, `Aktif`, `Baru`), indikator *Cookie Tersimpan* & *RAM Aktif*, serta tombol tambah akun (`AddAccountSheet`).
  - **Monitor (`MonitorPage`)**: Ringkasan telemetri lokal (heap JVM, RAM perangkat, storage profil, versi WebView, grafik aktivitas 7 hari, dan probe status/latensi `https://muse.ai`).
  - **Sesi (`SessionsPage`)**: Manajemen tab WebView yang masih aktif (*warm*) di RAM beserta daftar profil yang memiliki cookie tersimpan.
- **Workspace WebView (`WebViewWorkspaceScreen`)**: File chooser untuk upload, `DownloadManager` untuk unduhan, penanganan tombol *Back*, serta tombol pengalih akun **floating & draggable** yang menyimpan posisi terakhir.
- **Sinkronisasi Kuota Token Otomatis (`v1.3.0`)**: Membaca kuota **Weekly** (persentase terpakai & tanggal reset) dan **Additional Tokens** (persentase terpakai, sisa token, status permanen) secara otomatis tanpa membuka menu General, melalui Server Action `fetchSubscriptionAction` pada sesi `muse.ai` yang sudah login.
- **Release Optimization**: R8 minification (`isMinifyEnabled = true`), resource shrinking (`isShrinkResources = true`), akselerasi hardware, dan dukungan high refresh rate.

### Fitur Baru v1.3.5 (watchdog unduhan blob)
- Unduhan `blob:`/`data:` sekarang punya watchdog 25 detik: kalau macet, muncul toast "Unduhan macet di tahap: ..." yang menyebut tahap terakhirnya (menunggu JS / js jalan / dari registry / fetch blob / blob ketemu / menulis), tidak diam saja. Pengiriman potongan base64 diperkecil dan diberi jeda antar-potongan supaya renderer tidak membeku pada file besar, plus cadangan `FileReader` bila `arrayBuffer()` tidak tersedia.

### Fitur Baru v1.3.4 (unduhan selalu di folder Download publik)
- Unduhan `blob:`/`data:` sekarang selalu tersimpan di folder **Download** publik di semua versi Android: Android 10+ lewat `MediaStore.Downloads`, Android 8–9 langsung ke folder Download publik (izin `WRITE_EXTERNAL_STORAGE` khusus `maxSdkVersion 28`, diminta saat aplikasi dibuka) dan didaftarkan ke MediaStore supaya langsung terlihat di Files. Sebelumnya Android 8–9 tersimpan di folder khusus aplikasi.

### Fitur Baru v1.3.3 (unduhan blob lebih tahan gagal)
- Perbaikan lanjutan unduhan `blob:`: Blob disimpan di registry `URL.createObjectURL` sejak halaman dimuat, jadi unduhan tetap terbaca walau URL-nya sudah di-revoke halaman setelah klik; `fetch` yang gagal dicoba ulang lewat XHR; kegagalan sekarang selalu menampilkan toast "Gagal mengunduh file" beserta alasannya, tidak diam lagi setelah "Mengunduh…".

### Fitur Baru v1.3.2 (unduhan blob/data)
- **Unduhan `blob:` dan `data:` sekarang bisa**: sebelumnya unduhan dari muse.ai yang memakai URL `blob:` gagal dengan pesan "Unduhan skema blob belum didukung langsung", karena `DownloadManager` tidak bisa mengambil URL yang hanya hidup di konteks JS halaman. Sekarang isi file diambil lewat JS (`fetch` → potongan base64) dan ditulis ke folder **Download** melalui bridge (`MediaStore.Downloads` di Android 10+, folder Download khusus aplikasi di Android 8–9). Nama file diambil dari atribut `download` pada tautan bila ada.

### Fitur Baru v1.3.1 (deteksi akun & realtime ops)
- **Auto-detect nama akun/companion (`detectedName`)**: Membaca identitas akun yang sedang login (`document.title` & data Identity) lalu menampilkannya sebagai subtitle pada kartu akun.
- **Deteksi pesan masuk & notifikasi Android**: `MuseNotificationHelper` mengirim notifikasi lokal (channel *Pesan Masuk Muse*) dengan *deep-link* ke akun terkait, ditambah badge `unreadCount` pada kartu akun. Membutuhkan izin `POST_NOTIFICATIONS` (Android 13+).
- **Deteksi Approvals tertunda (`pendingApprovalsCount`)**: Badge jumlah permintaan persetujuan yang menunggu tindakan; tersedia juga channel notifikasi *Persetujuan Muse* (`showApprovalAlert`).
- **Status VM & Session Expired**: Ringkasan `/api/session` (`vmState`, `vmName`, `expired`) ditampilkan sebagai `VmStatePill` dan indikator merah saat sesi kedaluwarsa.
- **Ringkasan Scheduled Tasks & Ops di `Monitor`**: Kartu **MUSE OPS** dengan jumlah VM live, total unread, total approval, akun kedaluwarsa, serta daftar `scheduledTasks` per akun.
- **Floating Quick-Bar dengan tombol pintas**: Chip **Chats** (`hatch-chat-switcher-trigger`), **Search** (`hatch-nav-search`), dan **Settings** (`hatch-dock-more`) yang memicu klik elemen web via `MuseWebViewManager.triggerWebAction`; quick-bar tetap ringkas, draggable, dan dapat dilipat.

---

## Tech Stack

- **Bahasa**: Kotlin (JVM Target 17)
- **UI**: Jetpack Compose + Material 3 (`compose-bom:2024.10.01`)
- **Multi-Profile Engine**: `androidx.webkit:webkit:1.12.1`
- **Build System**: Gradle Kotlin DSL (`compileSdk = 34`, `minSdk = 26`, `targetSdk = 34`)

---

## Struktur Proyek

```text
app/src/main/
├── AndroidManifest.xml
├── proguard-rules.pro
├── java/com/museai/container/
│   ├── MainActivity.kt              # Entry point, state, lifecycle & handler deep-link notifikasi
│   ├── MuseWebViewManager.kt        # Multi-profile WebView pool, cookie, download & triggerWebAction
│   ├── MuseNotificationHelper.kt    # Channel, notifikasi pesan masuk & approval + PendingIntent per akun
│   ├── AccountRepository.kt         # Persistensi akun (termasuk detectedName/vmState/unread/approvals/tasks)
│   ├── TelemetryCollector.kt        # Pembacaan memori, storage & probe HTTPS muse.ai
│   └── ui/
│       ├── AccountSwitcherScreen.kt # Navigasi 3 tab (Akun/Monitor/Sesi) & kartu akun (badge unread/approval/VM)
│       ├── MonitorPage.kt           # Halaman telemetri, statistik & kartu MUSE OPS (scheduled tasks)
│       ├── SessionsPage.kt          # Halaman manajemen sesi RAM & cookie
│       ├── AddAccountSheet.kt       # Bottom sheet pembuatan profil baru
│       ├── WebViewWorkspaceScreen.kt# WebView + floating account switcher + quick-bar (Chats/Search/Settings)
│       ├── Models.kt                # Data model & enum UI (@Immutable)
│       └── Theme.kt                 # Palet warna & tipografi Neo-Bento
└── res/                             # Ikon adaptif launcher & tema system bar
```

---

## Cara Build Lokal

### Prasyarat
- JDK 17 atau JDK 21
- Android SDK (`platforms;android-34`, `build-tools;34.0.0`)

### 1. Debug Build
```bash
./gradlew assembleDebug
```

### 2. Release Build (Signed + R8)
1. Siapkan Android keystore (`.jks`) dan tempatkan di `keystore/muse-release.jks`.
2. Salin template konfigurasi signing:
   ```bash
   cp keystore.properties.example keystore.properties
   ```
3. Isi `storeFile`, `storePassword`, `keyAlias`, dan `keyPassword` pada `keystore.properties` (file ini diabaikan oleh `.gitignore`).
4. Jalankan build release:
   ```bash
   ./gradlew assembleRelease
   ```
   Output APK berada di `app/build/outputs/apk/release/app-release.apk`.

---

## Catatan Keamanan & Distribusi

- File `keystore/`, `keystore.properties`, `local.properties`, `*.jks`, `*.apk`, dan `*.aab` tidak di-commit ke Git (lihat `.gitignore`). **Jangan pernah menambahkan kredensial atau password keystore ke repositori ini.**
- Binary APK siap pasang tersedia melalui halaman **GitHub Releases**.
- `android:usesCleartextTraffic="false"` aktif pada `AndroidManifest.xml` sehingga koneksi dibatasi hanya ke HTTPS.
- Izin yang diminta: `INTERNET` dan `POST_NOTIFICATIONS` (untuk notifikasi pesan masuk & approval).
