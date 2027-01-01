# TAE-LEVISION

**TaeLevision** adalah aplikasi Android untuk menemukan film, membaca sinopsis, dan menyimpan film favorit. Jelajahi film yang sedang tren minggu ini, pilih genre, atau cari judul tertentu. Dari halaman detail, kamu bisa langsung mencari trailer di YouTube.

![Android](https://img.shields.io/badge/Android-API%2021%2B-237A45) ![Java](https://img.shields.io/badge/Java-8-2458A6) ![Versi](https://img.shields.io/badge/Versi-1.0-7045B5)

## Fitur

| Halaman | Yang bisa dilakukan |
| --- | --- |
| Beranda | Geser carousel film trending, jelajahi film populer, pilih genre, dan muat lebih banyak judul. |
| Pencarian | Cari film berdasarkan judul, buka kembali film terakhir yang dipilih, atau bersihkan riwayat. |
| Detail film | Lihat poster, sinopsis, dan genre. Tambahkan film ke favorit atau buka hasil pencarian trailer di YouTube. |
| Favorit | Buka kembali film yang tersimpan dan kelola daftar favorit di perangkat. |

Tema terang dan gelap dapat diganti dari beranda. Favorit dan riwayat tersimpan secara lokal melalui SharedPreferences. Katalog dan pencarian trailer memerlukan koneksi internet.

## Menjalankan aplikasi

Siapkan Android Studio, JDK 17 untuk Gradle, Android SDK Platform 35, serta emulator atau perangkat Android dengan API 21 atau lebih tinggi.

### 1. Ambil kode sumber

```bash
git clone https://github.com/FITRIANIJAYA/TAE-LEVISION.git
cd TAE-LEVISION/TAELEVISION
```

Di Android Studio, pilih **File → Open** dan buka folder **TAELEVISION** yang berisi [settings.gradle.kts](TAELEVISION/settings.gradle.kts). Tunggu hingga Gradle selesai melakukan sinkronisasi.

### 2. Siapkan akses TMDB

Aplikasi mengambil katalog dari [The Movie Database](https://www.themoviedb.org/) melalui TMDB API v3. Siapkan API Key dan API Read Access Token milikmu dari [pengaturan API TMDB](https://www.themoviedb.org/settings/api).

Klien yang dipakai beranda, pencarian, dan detail film adalah [ApiClient.java](TAELEVISION/app/src/main/java/com/example/tae_levision/api/ApiClient.java). Versi ini membaca konstanta `API_KEY` dan `ACCESS_TOKEN` langsung dari kelas tersebut. Gunakan kredensial sendiri untuk pengujian lokal dan jangan sertakan nilainya dalam commit atau tangkapan layar.

### 3. Jalankan atau buat APK

Pilih modul **app**, tentukan perangkat, lalu klik **Run ▶**. Untuk membuat APK debug lewat terminal, jalankan perintah dari folder `TAELEVISION`.

**Windows PowerShell**

```powershell
.\gradlew.bat assembleDebug
```

**macOS atau Linux**

```bash
sh gradlew assembleDebug
```

APK debug akan tersedia di `app/build/outputs/apk/debug/app-debug.apk`.

## Teknologi

| Komponen | Implementasi |
| --- | --- |
| Antarmuka | Java, XML, AndroidX, Material Components |
| Data film | TMDB API, Retrofit, OkHttp, Gson |
| Poster dan gambar latar | Glide |
| Favorit dan riwayat | SharedPreferences dan Gson |
| Build | Gradle Kotlin DSL, Android Gradle Plugin 8.6.1 |

Konfigurasi [modul aplikasi](TAELEVISION/app/build.gradle.kts) menggunakan `minSdk 21`, `targetSdk 34`, dan `compileSdk 35`. Kompatibilitas kode Java diatur ke Java 8.

## Struktur proyek

```text
TAELEVISION/app/src/main/
├── AndroidManifest.xml
├── java/com/example/tae_levision/
│   ├── activities/   Layar pembuka, navigasi utama, detail, dan pemutar
│   ├── adapters/     Carousel, daftar film, dan pilihan genre
│   ├── api/          Klien HTTP, endpoint film, dan pencarian YouTube
│   ├── database/     Pengelolaan data lokal dan favorit
│   ├── fragments/    Beranda, pencarian, dan favorit
│   ├── models/       Model film, genre, dan respons API
│   └── utils/        Tema, jaringan, dan konstanta
└── res/              Layout, ikon, warna, dan teks
```

## Cek cepat setelah instalasi

1. Buka beranda, pilih genre, dan pastikan daftar film berubah.
2. Cari judul film, buka detailnya, lalu tambahkan ke favorit.
3. Tutup dan buka kembali aplikasi untuk memeriksa apakah favorit masih tersimpan.
4. Ketuk tombol trailer dan pastikan YouTube menampilkan pencarian sesuai judul film.

Jika Gradle gagal melakukan sinkronisasi, periksa **Gradle JDK** dan ketersediaan **Android SDK Platform 35**. Jika katalog kosong, periksa koneksi internet dan konfigurasi TMDB di `ApiClient.java`.
