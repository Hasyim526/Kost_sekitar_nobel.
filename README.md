# KosNobel — Versi HTML Siap GitHub Pages

Semua CSS dan JavaScript sudah digabung langsung ke masing-masing file HTML.
Tidak diperlukan folder `css/` atau `js/`.

## File halaman
- `index.html` — Beranda
- `cari-kos.html` — Pencarian dan filter kos
- `detail.html` — Detail kos
- `favorit.html` — Daftar favorit
- `fitur-mahasiswa.html` — Kalkulator budget dan fitur mahasiswa
- `pemilik-kos.html` — Formulir pasang iklan

## Cara upload ke GitHub
1. Buat repository baru di GitHub.
2. Upload keenam file HTML ini dan `README.md` ke bagian utama (root) repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses publikasi selesai. Buka URL GitHub Pages yang ditampilkan.

Catatan:
- Jadikan `index.html` sebagai halaman utama (jangan ubah namanya).
- Google Fonts dan gambar eksternal tetap memerlukan koneksi internet.
- Data favorit dan tema disimpan di browser pengguna melalui `localStorage`.
- Formulir pasang iklan pada versi ini masih menampilkan notifikasi di browser; belum mengirim data ke server/database.
