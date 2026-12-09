# Fast For You - Kenyang Kilat Food Savior

Demo UI aplikasi pemesanan makanan yang menampilkan pilihan makanan, checkout,
ulasan pengemudi, profil, dan membership.

## Menjalankan secara lokal

Buka `index.html` di browser. Aplikasi ini berupa halaman statis dan tidak
memerlukan proses build. Aplikasi juga bisa dipasang dari Chrome Android
melalui menu **Tambahkan ke layar utama** setelah dipublikasikan dengan HTTPS.

## Deploy ke GitHub Pages

1. Unggah `index.html`, `README.md`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, dan `icon-512.png` ke repositori GitHub.
2. Buka **Settings > Pages** pada repositori.
3. Pada **Build and deployment**, pilih branch `main` dan folder `/(root)`.
4. Klik **Save**, lalu tunggu proses publikasi selesai.
5. URL situs akan ditampilkan di bagian **GitHub Pages** pada halaman tersebut.

## Membuat APK Android

Gunakan URL GitHub Pages di [PWABuilder](https://www.pwabuilder.com/), pilih
**Package For Stores > Android**, pilih mode **Web View** agar tidak memakai
bilah alamat browser, lalu unduh paket Android. APK memuat situs dari internet.
