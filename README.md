# ICT Club SMKN 2 Cikarang Barat

Situs profil organisasi ICT Club SMKN 2 Cikarang Barat, dengan informasi divisi, pengurus, kegiatan, dan galeri karya.

**Versi situs:** 1.0.0

**Alamat:** https://ictclubsmkn2cikbar.web.id

## Menjalankan secara lokal

Situs menggunakan HTML, CSS, dan JavaScript tanpa proses build. Jalankan server statis dari direktori proyek, misalnya:

```sh
python3 -m http.server 8000
```

Buka `http://localhost:8000`. Koneksi internet diperlukan untuk font, ikon, dan konten eksternal yang digunakan situs.

## Struktur proyek

- `index.html` — halaman utama dan gaya serta skripnya.
- `galeri.html` — galeri kegiatan dan karya.
- `assets/` — logo, ikon, dan foto lokal.
- `CNAME` — domain khusus GitHub Pages.
- `worker-patched.js` — kode proxy Cloudflare Worker; versinya terpisah dari versi situs.
- `index_.html`, `index-unslop.html`, dan `galeri_.html` — berkas halaman alternatif; periksa sebelum mengubah atau menghapusnya.
- `HANDOVER.md` — catatan untuk pengelola berikutnya.

## Publikasi

Situs ditujukan untuk GitHub Pages. Setelah perubahan diperiksa dan diuji, commit lalu push ke branch `main`; pastikan pengaturan sumber publikasi GitHub Pages sesuai dengan branch tersebut. Pengaturan Worker dan layanan eksternal dikelola terpisah.
