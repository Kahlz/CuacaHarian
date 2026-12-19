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

## Arsitektur

```mermaid
flowchart LR
  A[index.html] --> B[Open-Meteo<br>Geocoding API<br>/geocoding-api]
  A --> C[Open-Meteo<br>Forecast API<br>/forecast<br>hourly, 1 hari]
  B --> D[pick lokasi #1<br>lat,lon]
  D --> C
  C --> E[render grid jam<br>suhu/hujan/angin/ikon]
  E --> F[localStorage<br>key: cuacaHarian.last<br>lokasi terakhir]
  F --> B
  G[.github/workflows/pages.yml] --> H[GitHub Pages]
  A --> H
```

- `index.html` — satu-satunya asset; markup + CSS + JS.
- Data: Open-Meteo (gratis, tanpa API key). Geocoding → lat/lon → forecast hourly.
- `localStorage` key `cuacaHarian.last` simpan kota terakhir; reload auto-muat.
- GitHub Pages via Actions deploy `index.html` setelah push.
