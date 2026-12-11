# Folder Gallery Otomatis + Auto-Compress WebP

Cukup **upload / drag & drop banyak foto sekaligus** (`.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`) ke dalam folder `gallery/` ini lalu commit/push ke GitHub.

### Yang Terjadi Otomatis:
1. **Auto-Compress ke WebP**: GitHub Actions otomatis mengecilkan setiap foto yang kamu upload (misal 1.9 MB – 5 MB) menjadi dua versi super ringan di `gallery/optimized/`:
   - **Thumbnail Grid (`thumb/`)**: max 720px, WebP (~25–60 KB) → tampilan Bento Grid super cepat & anti lemot.
   - **Lightbox (`full/`)**: max 1600px, WebP (~90–180 KB) → tetap tajam saat diklik besar.
2. **Auto-Preview**: Semua foto otomatis masuk ke `gallery/manifest.json` dan tampil di website tanpa perlu edit kode.
3. **Auto-Caption**: Nama file otomatis dirapikan jadi caption (contoh: `mabar-roblox-seru.jpg` → `Mabar Roblox Seru`). Foto pertama otomatis tampil besar (*Featured*).
