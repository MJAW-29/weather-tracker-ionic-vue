# Weather Tracker (Ionic Vue + Open-Meteo API)

Aplikasi mobile berbasis Ionic dan Vue.js untuk menampilkan data perkiraan cuaca per jam di wilayah Jakarta (`latitude: -6.2`, `longitude: 106.8`) menggunakan RESTful API publik Open-Meteo.

## Fitur Utama
- Mengambil data `hourly.time` dan `hourly.temperature_2m` dari Open-Meteo API menggunakan Axios.
- Menampilkan 10 data pertama (`slice(0, 10)`) dalam bentuk daftar (`ion-list` & `ion-item`).
- Indikator *loading* (`ion-spinner` + pesan `"Memuat data cuaca..."`).
- Penanganan *error* (`"Gagal memuat data cuaca."`) jika permintaan API gagal.

## Struktur File
- `src/views/HomePage.vue` — Halaman utama aplikasi, integrasi Axios ke Open-Meteo, *loading/error state*, dan daftar cuaca.

## Tech Stack
- **Framework:** Ionic Framework & Vue.js
- **HTTP Client:** Axios
- **API:** Open-Meteo Forecast API

## Cara Menjalankan
1. Buat proyek Ionic Vue baru:
   ```bash
   ionic start tugas2cuaca blank --type vue
   cd tugas2cuaca
