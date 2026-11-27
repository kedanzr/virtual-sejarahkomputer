# Virtual Computer History Room

Galeri museum 3D (A-Frame) tentang sejarah komputer. Tanpa build, tanpa database, tanpa login.

## Menjalankan di komputer
    python -m http.server 8000      # lalu buka http://localhost:8000

## Menayangkan di GitHub Pages
1. Unggah SEMUA isi folder ini (index.html, admin.html, content.js, folder assets) ke repositori.
2. Settings > Pages > Source: "Deploy from a branch", branch main, folder /(root) > Save.
3. Alamat situs: https://USERNAME.github.io/NAMA-REPO/
4. Setelah mengganti file, tekan Ctrl+F5 agar cache browser diperbarui.

## Mengganti isi
- Teks, gambar, video: buka admin.html > Unduh content.js > ganti file content.js di repositori.
- Manual: edit content.js. Gambar: taruh file di assets/images/ lalu tulis "assets/images/nama.jpg".
  Video MP4: taruh di assets/videos/ lalu tulis "assets/videos/nama.mp4"; atau tempel link YouTube.
