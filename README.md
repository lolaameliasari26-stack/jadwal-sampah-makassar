# SampahTa' Makassar (demo)
Jadwal penjemputan sampah. Semua data adalah contoh.

## Struktur
index.html, dashboard.html, admin.html, css/style.css, js/{data,public,extra,dashboard,admin,game,motion}.js, img/kota.svg, vercel.json, netlify.toml, .nojekyll

## Menjalankan
Buka `index.html`, atau `python -m http.server` lalu buka http://localhost:8000

## Deploy
Unggah isi folder (termasuk .nojekyll) ke root repository GitHub.
- **Vercel:** Add New > Project > impor repo > Framework "Other", tanpa build command > Deploy.
- **Netlify:** Add new site > Import an existing project > pilih repo > Deploy.
- **GitHub Pages:** Settings > Pages > Deploy from a branch > main, /(root) > Save.

## Batasan
- Login `admin / admin123` hanya demo, bukan autentikasi aman.
- Data di localStorage: perubahan admin hanya terlihat di browser yang sama.
- Animasi memakai WebGL (tanpa jalur WebGPU). Tanpa WebGL, situs tetap berfungsi.
