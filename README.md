# 🌦️ Weather Dashboard

Weather Dashboard adalah aplikasi web sederhana untuk menampilkan informasi cuaca dan kualitas udara di berbagai kota.  
Project ini dibangun dengan **HTML, CSS, dan JavaScript murni**, menggunakan **OpenWeatherMap API** sebagai sumber data.

---

## ✨ Fitur Utama
- 🔍 **Cari cuaca berdasarkan kota** (search box + autocomplete).
- 📍 **Gunakan lokasi perangkat** (geolocation API).
- 🌡️ **Informasi cuaca saat ini**: suhu, feels-like, kelembapan, kecepatan angin, deskripsi.
- 📅 **Prakiraan 5 hari ke depan** (daily summary).
- 🔄 **Toggle Celsius ↔ Fahrenheit**.
- 🎨 **Tema ganda**:  
  - Light mode → nuansa kuning pastel  
  - Dark mode → nuansa ungu elegan  
- 🗂️ **History pencarian** (disimpan di localStorage).
- ⭐ **Favorites** (tambahkan kota favorit, simpan otomatis).
- 🕒 **Caching data** → mengurangi hit API, data valid selama 10 menit.
- 🌍 **Air Quality Index (AQI)** → menampilkan kualitas udara berdasarkan skala 1–5.
- 🖼️ **Favicon & Logo** untuk branding dashboard.

---

## 📷 Tampilan (Preview)
### Light Mode
*(nuansa kuning pastel)*  

### Dark Mode
*(nuansa ungu elegan)*  

---

## 🛠️ Teknologi yang Digunakan
- **HTML5** → struktur halaman
- **CSS3** → styling, tema light/dark, responsif
- **JavaScript** → logika aplikasi, fetch API, event handler
- **OpenWeatherMap API** → sumber data cuaca, forecast, dan kualitas udara

---

## 🚀 Cara Menjalankan
1. Clone / download repository ini.
2. Buka file `script.js` dan ganti `API_KEY` dengan API key milik kamu:
   ```js
   const API_KEY = "YOUR_API_KEY_HERE";
