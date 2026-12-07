# Monitoring Izin – SIPETIR

Sistem Informasi Perizinan Ketenagalistrikan Riau: aplikasi web statis (HTML/CSS/JavaScript, tanpa build) untuk memantau tahapan permohonan izin IUPTLS dan IUJPTL, data teknis, serta ekspor CSV / Excel / PDF.

## Struktur

```
index.html          # halaman utama
css/style.css       # seluruh gaya
js/app.js           # logika aplikasi & data contoh
assets/             # logo & gambar latar
.github/workflows/  # deploy otomatis ke GitHub Pages
```

## Menjalankan lokal

Buka `index.html` langsung di browser, atau jalankan server sederhana:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub, lalu push seluruh isi folder ini ke branch `main`.
2. Buka **Settings → Pages → Build and deployment → Source** dan pilih **GitHub Actions**.
3. Setiap push ke `main` akan otomatis ter-deploy. Alamatnya: `https://<username>.github.io/<nama-repo>/`.

```bash
git init -b main
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/<username>/<nama-repo>.git
git push -u origin main
```

## Akun demo

| Username | Kata sandi | Peran |
|----------|------------|-------|
| admin    | admin123   | OSS / Admin |
| dpmptsp  | dpmptsp123 | Dinas PMPTSP |
| desdm    | DESDM123   | Dinas ESDM |

## ⚠️ Catatan keamanan & keterbatasan

- **Login hanya simulasi di sisi klien.** Daftar pengguna dan kata sandi tertulis di `js/app.js` sehingga dapat dibaca siapa pun yang membuka repo/situs. **Jangan** memakai kata sandi asli dan **jangan** memasukkan data pemohon yang nyata ke repo publik.
- **Data tidak tersimpan.** Data hanya ada di memori browser; menyegarkan halaman mengembalikan ke data contoh. Untuk pemakaian nyata dibutuhkan backend/database (mis. Supabase, Firebase, atau API sendiri).
- Tombol **Backup Data** mengunduh snapshot data dalam format JSON.
- Ekspor Excel/PDF memuat pustaka (ExcelJS, jsPDF) dari cdnjs sehingga membutuhkan internet.
