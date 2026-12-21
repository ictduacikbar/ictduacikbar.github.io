# Handover situs ICT Club

## Ringkasan

Versi situs saat ini: **1.0.0**. Halaman utama ada di `index.html` dan galeri ada di `galeri.html`. CSS dan JavaScript masing-masing halaman berada di dalam berkas HTML tersebut. Domain khusus dicatat di `CNAME`.

## Perubahan versi 1.0.0

- Menyeragamkan jarak tepi halaman utama untuk desktop dan mobile melalui variabel CSS `--page-spacing`.
- Membatasi lebar card bagian Tentang agar tidak melampaui kontainer, termasuk pada layar kecil.
- Menambahkan dokumentasi proyek dan penanda versi situs di `index.html`.

## Pemeliharaan

1. Jalankan situs secara lokal sesuai petunjuk `README.md`.
2. Periksa halaman utama dan galeri pada layar mobile serta desktop, termasuk navigasi, card Tentang, dan galeri.
3. Perbarui versi pada `index.html`, `README.md`, dan dokumen ini ketika merilis perubahan situs.
4. Commit dan push ke `main` setelah pengujian; periksa hasil publikasi GitHub Pages dan domain khusus.

`worker-patched.js` adalah komponen Cloudflare Worker yang dikelola dan diberi versi secara terpisah. Konfigurasi layanan, kredensial, dan deployment Worker tidak disertakan dalam dokumen ini; jangan masukkan secret ke repositori. Berkas HTML alternatif sebaiknya diperiksa sebelum dihapus atau ditimpa.

## Catatan pengujian

Perubahan jarak dan card perlu diverifikasi secara visual di browser pada beberapa ukuran layar. Pastikan pula konten dan integrasi eksternal dapat dimuat pada lingkungan publikasi.
