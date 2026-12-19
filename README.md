# CuacaHarian

Prediksi cuaca per jam untuk lokasi pilihan, hari ini saja. Cocok buat cek sebelum berangkat ke kampus yang lama jalannya.

## Fitur

- Input nama kota/desa (misal "Bandung", "Depok", "Bekasi")
- Geocoding via Open-Meteo (gratis, tanpa API key)
- Grid jam-demi-jam hari ini:
  - Suhu (°C)
  - Probabilitas hujan (%)
  - Kecepatan angin (km/j)
  - Ikon cuaca (cerah / berawan / hujan / petir / kabut / salju)
- Jam sekarang di-highlight kuning
- Lokasi terakhir di-save ke `localStorage` — reload langsung muat tempat kemarin
- Responsive, dark mode

## Teknologi

- Vanilla HTML / CSS / JavaScript (single `index.html`)
- Open-Meteo Geocoding API + Forecast API (gratis, tanpa API key)
- localStorage
- No framework, no build step

## Jalankan

Buka `index.html` langsung di browser, atau deploy ke GitHub Pages.

## Deploy (GitHub Pages)

CI di `.github/workflows/pages.yml` — deploy otomatis saat push ke `main`.
