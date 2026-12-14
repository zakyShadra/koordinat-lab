# DESIGN.md - Koordinat Lab

Arah: kertas grafik laboratorium matematika. Terang, presisi, satu aksen tegas.
Bukan dashboard SaaS, bukan gradasi ungu, bukan kaca.

## Warna
- Kertas: #f7f5ef
- Panel: #fffdf7
- Tinta: #1c2430
- Garis grid minor: #d8d2c2
- Garis grid mayor: #b9b09a
- Sumbu poros: #1c2430
- Aksen utama (titik, tombol aktif): #c2410c
- Aksen kedua (hasil transformasi, vektor j): #0f766e
- Aksen ketiga (vektor i): #b91c1c
- Teks redup: #6b7280

## Tipografi
- Judul dan label: system-ui, tegas, ukuran kecil kapital untuk label panel.
- Angka koordinat dan matriks: ui-monospace, tabular.

## Bentuk
- Radius tombol dan input 8px, panel 10px. Bukan pill.
- Border 1px warna garis, bayangan sangat tipis.
- Canvas memenuhi sisa layar, panel kontrol di kanan desktop, di bawah pada HP.

## Perilaku
- Zoom roda mouse dan cubit dua jari, pan seret.
- Mode klik jelas: Geser, Tambah Titik, Poros.
- Animasi transformasi matriks 700ms ease, bisa diulang dan di-reset.
- Semua kontrol bisa disentuh, target sentuh minimal 40px.
