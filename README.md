# Monitoring Izin

Aplikasi web statis (HTML, CSS, JavaScript) untuk memantau tahapan permohonan izin ketenagalistrikan:
OSS → Dinas PMPTSP → Dinas ESDM, lengkap dengan durasi tiap tahap, verifikator, dan ekspor CSV/XLSX/PDF.

## Struktur file
```
├── index.html              halaman utama
├── css/style.css           tampilan
├── js/app.js               logika aplikasi dan data contoh
├── assets/
│   ├── logo.png            logo
│   ├── favicon.png         ikon tab browser
│   ├── login-bg.jpg        latar halaman login
│   └── sidebar-bg.jpg      gambar menu samping
├── .github/workflows/pages.yml   deploy otomatis ke GitHub Pages
└── .nojekyll
```

## Deploy ke GitHub Pages
1. Buat repository baru di github.com, lalu unggah semua isi folder ini (termasuk `.github` dan `.nojekyll`).
2. Buka **Settings → Pages**, pada **Source** pilih **GitHub Actions**.
3. Setelah proses di tab **Actions** selesai, aplikasi dapat dibuka di `https://<username>.github.io/<nama-repo>/`.

## Menjalankan di komputer
Buka `index.html` di browser, atau jalankan `python3 -m http.server` lalu buka `http://localhost:8000`.

## Catatan
- Data masih berupa data contoh di `js/app.js` dan kembali ke awal saat halaman dimuat ulang.
- Login hanya simulasi: nama pengguna dan kata sandi terbaca di `js/app.js`. Jangan dipakai untuk data rahasia.
- Ekspor XLSX/PDF memuat pustaka dari cdnjs.cloudflare.com, jadi butuh internet.
