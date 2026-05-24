# Tugas 7 - Maps & Routing API

## Identitas

| Informasi | Keterangan |
| --- | --- |
| Nama | Sulthonika Mahfudz Al Mujahidin |
| NIM | 1202230023 |
| Mata Kuliah | Aplikasi Perangkat Bergerak |

## Deskripsi

Proyek ini merupakan implementasi integrasi peta interaktif dan pencarian rute berbasis jalan raya (routing) menggunakan Flutter. Aplikasi ini menampilkan lokasi awal **Telkom University Surabaya** beserta penanda (marker) kustom, dan menyediakan fitur navigasi interaktif menuju tempat wisata sejarah **Tugu Pahlawan Surabaya** dengan memetakan rute jalan raya asli secara langsung (real-time routing) menggunakan Open Source Routing Machine (OSRM).

Desain antarmuka dirancang bersih (*clean*), ramah pengguna (*user-friendly*), dan berkinerja tinggi, mencerminkan transisi dari akademisi ke arah standar pengembangan profesional.

## Fitur Utama

- **Peta Interaktif OpenStreetMap (OSM)**: Menggunakan `flutter_map` untuk merender ubin peta (*tile map*) secara halus tanpa memerlukan kunci API berbayar.
- **Marker Informasi Kustom**: Penanda lokasi dengan balon teks yang informatif dan dinamis di atas posisi koordinat.
- **Rute Jalan Raya Asli (Real Route)**: Menghubungkan titik asal dan tujuan menggunakan koordinat rute dinamis dari OSRM API (bukan sekadar garis lurus biasa).
- **Panel Informasi Navigasi**: Menampilkan estimasi jarak (dalam km/m) dan estimasi waktu tempuh berkendara secara *real-time*.
- **Transisi Kamera Halus (*Smooth Transition*)**: Perpindahan peta menggunakan animasi interpolasi `CurvedAnimation` agar pergerakan terlihat premium.
- **Auto-Zoom & Fit Bounds**: Secara otomatis menyesuaikan tingkat perbesaran (*zoom level*) agar kedua penanda lokasi dan rute yang membentang dapat terlihat dalam satu layar.

## Konsep yang Diterapkan

1. **State Management & UI Dynamics**: Memanfaatkan status internal widget (`StatefulWidget`) untuk memperbarui marker, garis rute, panel informasi, dan loading indicator secara reaktif.
2. **Koneksi HTTP & Parsing JSON**: Menggunakan package `http` untuk memanggil API OSRM secara asinkron (`async`/`await`) dan melakukan ekstraksi koordinat GeoJSON rute secara dinamis.
3. **Optimasi Geometri Spasial**: Menggunakan `PolylineLayer` untuk menggambar garis lintasan rute jalan raya serta mengukur jarak (`distance`) dan durasi (`duration`) perjalanan.
4. **Animasi & Interaktivitas**: Memanfaatkan `TickerProviderStateMixin` dan `AnimationController` untuk mengontrol pergerakan kamera peta (`MapController`) secara dinamis dan mulus.

## Alur Arsitektur

```mermaid
sequenceDiagram
    participant User as Pengguna
    participant App as Aplikasi
    participant OSRM as OSRM Routing API
    
    User->>App: Membuka Aplikasi
    App->>App: Render Peta (Lokasi Telkom University Surabaya)
    App-->>User: Tampilkan Peta Utama & Marker Kampus
    
    User->>App: Tekan FAB "Rute ke Wisata"
    App->>App: Set State Memuat Rute (Loading)
    App->>OSRM: GET /route/v1/driving/coord1,coord2
    OSRM-->>App: Respon JSON (Koordinat GeoJSON, Jarak, Durasi)
    App->>App: Parsing Koordinat & Gambar Polyline
    App->>App: Fit Bounds Kamera & Tambahkan Marker Baru
    App-->>User: Tampilkan Rute Jalan, Marker Wisata, & Panel Informasi
    
    User->>App: Tekan FAB "Ke Kampus"
    App->>App: Bersihkan Rute & Marker Wisata
    App->>App: Kembalikan Kamera ke Lokasi Kampus
    App-->>User: Tampilkan Lokasi Awal Kampus
```

## Cara Menjalankan

Langkah-langkah untuk mengunduh dan menjalankan proyek ini:

1. Unduh atau salin seluruh kode dari repositori ini.
2. Dapatkan dependensi yang diperlukan:
   ```bash
   flutter pub get
   ```
3. Jalankan aplikasi pada emulator atau perangkat fisik:
   ```bash
   flutter run
   ```


<img width="406" height="788" alt="image" src="https://github.com/user-attachments/assets/c5b780e0-a8b7-4f49-8a9f-9070a7cd7f62" />
