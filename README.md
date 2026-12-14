# Koordinat Lab

Web statis buat belajar proyeksi koordinat Kartesius dan transformasi matriks 2x2.

## Fitur
- Canvas grid kotak yang bisa di-zoom (roda mouse, cubit, slider) dan digeser.
- Tambah titik dengan klik canvas atau input x dan y, lengkap dengan label dan daftar titik.
- Poros atau sumbu acuan bisa dipindah ke titik mana pun, koordinat dihitung relatif terhadap poros.
- Background bisa diganti: grid kotak, grid titik, polos, bidang vektor i dan j.
- Matriks 2x2 dengan preset rotasi, refleksi, skala, shear, dan proyeksi, lengkap dengan animasi, determinan, dan invers.
- Jalan di HP dan desktop, satu file `index.html` tanpa build.

## Cara pakai
Buka `index.html` di browser, atau kunjungi versi GitHub Pages-nya.

Desain mengikuti `DESIGN.md`.
- Shortcut keyboard lengkap, ditampilkan di panel, tidak bentrok saat mengetik input.
- Warna tiap titik dan garis penghubung antar titik, lengkap dengan panjang dan titik tengah garis.
- Mode praktek midpoint circle algorithm langkah demi langkah, 8 simetri oktan dan decision parameter tiap langkah, bisa play otomatis.
- Interaksi canvas mengalir tanpa ganti tools: klik kosong tambah titik, seret titik pindah titik, seret kosong geser canvas, roda mouse atau cubit zoom.
- Toolbar vertikal melayang di sisi kiri canvas, toolbar kontekstual dekat titik terpilih (warna, poros, garis, bentuk, hapus), panel bisa disembunyikan.
- Pewarnaan bidang bentuk: alat poligon ala GeoGebra, klik titik sudut berurutan lalu klik titik pertama lagi buat menutup, bidang di dalam garis terisi warna transparan yang bisa diganti warna dan tingkat isinya. Rangkaian garis yang sudah tertutup juga bisa diwarnai otomatis.
- Luas bentuk dihitung dan tampil di canvas, daftar bentuk, dan daftar objek. Sesudah transformasi matriks, luas sesudahnya tampil sebagai luas awal dikali |det|.
- Daftar objek ala algebra view GeoGebra: titik, garis, dan bentuk dengan nilai, panjang, atau luasnya, bisa dipilih dari daftar. Nama titik dan bentuk bisa diganti, titik sudut bentuk bebas diseret dan bidang serta luasnya mengikuti.
