# Drafku

Drafku adalah prototipe website generator template dokumen. Pengguna dapat memilih jenis dokumen, mengisi informasi, melihat pratinjau, menyalin teks, dan mengunduh draf sebagai `.txt`.

## Fitur
- Landing page responsif.
- Generator untuk Surat Permohonan, Rincian Penawaran, Surat Undangan, dan Surat Pemberitahuan.
- Pratinjau dokumen, salin teks, dan unduh `.txt`.
- Dashboard admin untuk CRUD template dan catatan/microblog.
- Data demo disimpan menggunakan `localStorage`.
- Login admin simulasi: `admin` / `drafku123`.

## Struktur proyek

```text
drafku/
├── index.html
├── admin.html
├── css/
│   └── style.css
├── js/
│   ├── app.js
│   └── admin.js
├── vercel.json
├── netlify.toml
├── .nojekyll
└── README.md
```

## Menjalankan secara lokal
1. Ekstrak ZIP.
2. Buka `index.html` di browser, atau jalankan static server dari folder proyek, misalnya:
   `python -m http.server 8000`
3. Buka `http://localhost:8000`.
4. Dashboard admin dapat dibuka melalui `admin.html`.

Tidak memerlukan npm, proses build, maupun database.

## Login demo admin
- Username: `admin`
- Password: `drafku123`

**Penting:** Login ini hanya simulasi di sisi browser. Jangan gunakan untuk melindungi data sensitif atau sebagai autentikasi produksi. Data CRUD tersimpan di localStorage browser yang sedang digunakan, bukan di server.

## Deploy ke Vercel
1. Unggah seluruh isi folder proyek ke repository GitHub.
2. Masuk ke Vercel dan pilih **Add New → Project**.
3. Impor repository.
4. Biarkan Framework Preset sebagai **Other**.
5. Kosongkan Build Command dan Output Directory gunakan root/default (`.`).
6. Klik **Deploy**.

## Deploy ke Netlify
1. Unggah seluruh isi folder proyek ke repository GitHub, atau drag-and-drop folder proyek ke Netlify.
2. Jika menghubungkan repository, pilih **Add new site → Import an existing project**.
3. Build command dikosongkan.
4. Publish directory isi dengan `.`.
5. Deploy site.

File `netlify.toml` sudah menyediakan publish directory dan header keamanan dasar.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub.
2. Unggah semua file dan folder proyek ke root repository (termasuk `.nojekyll`).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
6. Tunggu proses deployment selesai. Website akan tersedia pada URL GitHub Pages repository.

Semua aset menggunakan path relatif agar bisa berjalan pada GitHub Pages project site.

## Catatan teknis
- Teknologi: HTML5, CSS3, Vanilla JavaScript (ES6+).
- Three.js dimuat dari CDN untuk kesiapan efek visual ringan; tampilan tetap berjalan tanpa WebGPU/Three.js.
- Font menggunakan Google Fonts; jika tidak tersedia, browser memakai fallback.
- Konten dan data contoh bukan nasihat hukum. Periksa format, fakta, dan ketentuan lembaga terkait sebelum memakai dokumen secara resmi.
- Testimoni tidak ditampilkan sebagai ulasan pelanggan terverifikasi.
