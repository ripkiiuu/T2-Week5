# T2-Week5 - Penjelasan Kode Portofolio Website
## Identitas

- Nama: Muhammad Rifqy Habibi
- NIM: F1D02410080
- Mata kuliah: Pemrograman Web

## Gambaran Umum Proyek

Website ini adalah halaman portofolio pribadi yang menampilkan:

- Hero section sebagai pembuka halaman
- Profil personal
- Riwayat pendidikan
- Pengalaman organisasi dan kepanitiaan
- Prestasi
- Form kontak
- Footer

Secara umum, HTML dipakai untuk menyusun struktur isi, sedangkan CSS dipakai untuk mengatur warna, layout, tipografi, animasi, hover effect, dan tampilan responsif.

## Struktur File

- `index.html`: struktur utama halaman web
- `style.css`: seluruh styling tambahan di luar Bootstrap
- `FOTO.JPG`: foto profil yang digunakan pada halaman
- `screenshots/`: dokumentasi hasil tampilan halaman
- `README.md`: penjelasan kode dan dokumentasi tugas

## Teknologi yang Digunakan

- HTML5
- CSS3
- Bootstrap 5.3.3 via CDN
- Google Fonts (`Poppins`)

## Penjelasan Struktur `index.html`

### 1. Bagian `head`

Bagian `head` berisi konfigurasi dasar halaman:

- `<!doctype html>` menandakan bahwa dokumen menggunakan standar HTML5.
- `<html lang="id">` memberi tahu browser bahwa bahasa utama halaman adalah Bahasa Indonesia.
- `<meta charset="UTF-8">` memastikan karakter teks bisa dibaca dengan benar.
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">` membuat tampilan menyesuaikan lebar layar perangkat.
- `<title>` memberi judul tab browser.
- Dua `<link rel="preconnect">` dipakai untuk mempercepat koneksi awal ke server Google Fonts.
- Link Google Fonts memuat font `Poppins`.
- Link Bootstrap memuat stylesheet Bootstrap dari CDN.
- `<link rel="stylesheet" href="style.css">` menghubungkan file CSS eksternal buatan sendiri.

Artinya, halaman ini memakai kombinasi Bootstrap untuk class utilitas dan CSS eksternal untuk desain khusus.

### 2. `header` sebagai Hero Section

Bagian berikut:

```html
<header class="hero-section py-5">
```

berfungsi sebagai area pembuka halaman. Class `hero-section` dipakai untuk styling khusus dari `style.css`, sedangkan `py-5` berasal dari Bootstrap untuk memberi padding atas dan bawah.

Di dalamnya ada beberapa elemen penting:

- `.container`: membatasi lebar konten agar rapi di tengah halaman.
- `.row align-items-center gy-4`: memakai sistem grid Bootstrap agar teks dan foto tersusun dua kolom dan tetap responsif.
- `.col-lg-7`: kolom kiri untuk teks hero.
- `.col-lg-5`: kolom kanan untuk foto.
- `.hero-badge`: label kecil bertuliskan "Portfolio Website".
- `<h1>`: nama utama pemilik portofolio.
- `.hero-subtitle`: subjudul profesi atau bidang.
- `.hero-actions`: area tombol aksi.
- `.hero-avatar-wrap` dan `.hero-avatar`: pembungkus dan gambar profil utama.

Dua tombol pada hero menggunakan anchor `href="#kontak"` dan `href="#prestasi"`, jadi saat diklik halaman akan scroll ke section terkait.

### 3. Bagian `nav`

Navbar ditulis seperti ini:

```html
<nav class="navbar navbar-dark sticky-top custom-navbar">
```

Fungsi setiap class:

- `navbar`: class dasar Bootstrap untuk navigasi.
- `navbar-dark`: mengatur varian teks navbar agar cocok di background gelap.
- `sticky-top`: membuat navbar tetap menempel di atas saat halaman di-scroll.
- `custom-navbar`: styling tambahan dari `style.css`.

Isi navbar berupa daftar link menuju ID section:

- `#profil`
- `#pendidikan`
- `#pengalaman`
- `#prestasi`
- `#kontak`

Jadi navbar ini bukan pindah halaman, tetapi navigasi internal satu halaman.

### 4. Bagian `main`

Bagian utama halaman dibungkus oleh:

```html
<main class="container main-shell py-4 py-md-5">
```

Penjelasannya:

- `container`: dari Bootstrap untuk menjaga lebar layout.
- `main-shell`: class custom untuk mengatur lebar maksimum halaman.
- `py-4 py-md-5`: padding vertikal yang menyesuaikan ukuran layar.

Di dalam `main`, semua section utama memakai class `content-card`. Ini membuat setiap section tampil seperti kartu terpisah dengan background, border, shadow, dan jarak yang konsisten.

### 5. Section `#profil`

Section profil berisi:

- Judul `Profil Personal`
- Foto profil kedua dengan class `.profil-img`
- Teks deskripsi diri dalam `.profil-text`
- Kotak `Informasi Kontak` dengan class `.contact-info`
- Kumpulan skill/tag di dalam `.tags`

Bagian berikut penting:

```html
<div class="profil-container">
```

Container ini dipakai agar foto dan teks bisa ditata sejajar menggunakan Flexbox.

Skill ditampilkan dalam banyak `<span class="tag">...</span>`, sehingga tampil seperti chip atau label keterampilan.

### 6. Section `#pendidikan`

Bagian pendidikan memakai tabel agar data tahun, jenjang, dan institusi tersusun rapi.

Struktur utamanya:

- `.table-responsive`: dari Bootstrap, membuat tabel bisa di-scroll horizontal di layar kecil.
- `table table-hover align-middle custom-table`: kombinasi class Bootstrap dan custom CSS.

Artinya:

- `table`: memberi styling dasar tabel Bootstrap.
- `table-hover`: menambah efek hover bawaan.
- `align-middle`: isi sel rata tengah secara vertikal.
- `custom-table`: memberi desain warna dan efek tambahan dari `style.css`.

### 7. Section `#pengalaman`

Section ini dibagi menjadi dua `article`:

- Pengalaman Organisasi
- Riwayat Kepanitiaan Tertinggi

Pemakaian tag `article` membantu memisahkan dua kelompok data yang berbeda tetapi masih berada dalam satu topik besar, yaitu pengalaman.

Masing-masing bagian tetap menggunakan tabel yang sama, sehingga desain visual tetap konsisten.

### 8. Section `#prestasi`

Section prestasi menampilkan paragraf pembuka dan tabel daftar pencapaian. Polanya mirip dengan section pendidikan dan pengalaman, sehingga desain halaman konsisten dan mudah dibaca.

### 9. Section `#kontak`

Bagian kontak berisi formulir HTML:

- Input teks untuk nama atau instansi
- Input email
- Input tanggal
- Radio button untuk tujuan menghubungi
- Checkbox untuk menandai prioritas pesan
- Tombol submit

Form ini ditulis dengan:

```html
<form action="#" method="POST" class="form-shell">
```

Keterangan:

- `action="#"` berarti data belum dikirim ke backend tertentu.
- `method="POST"` menunjukkan jika nantinya terhubung ke server, data akan dikirim dengan metode POST.
- `class="form-shell"` bersifat semantik, walaupun pada CSS yang aktif selector yang dipakai adalah `form`, bukan `.form-shell`.

Artinya, desain form lebih banyak dikontrol oleh selector elemen `form` dan selector `input[type="..."]`.

### 10. Bagian `footer`

Footer menampilkan copyright sederhana. Fungsinya sebagai penutup halaman dan identitas pembuat website.

### 11. Script Bootstrap

Di bagian bawah `body` terdapat script Bootstrap bundle:

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

Script ini diperlukan bila ada komponen Bootstrap interaktif. Pada halaman ini fungsinya belum terlalu dominan, tetapi tetap aman disertakan untuk dukungan komponen Bootstrap jika nanti halaman dikembangkan.

## Peran Class Bootstrap pada HTML

Selain CSS buatan sendiri, banyak layout dibantu oleh class Bootstrap. Beberapa yang paling penting:

- `container`: membatasi lebar konten
- `row` dan `col-lg-*`: sistem grid responsif
- `py-*`, `mb-*`, `gap-*`: spacing utilitas
- `text-center`, `text-lg-start`: alignment teks berdasarkan ukuran layar
- `d-flex`, `flex-wrap`, `justify-content-center`: pengaturan layout fleksibel
- `btn`, `btn-light`, `btn-outline-light`, `btn-lg`, `w-100`: styling dasar tombol
- `table`, `table-hover`, `align-middle`, `table-responsive`: styling tabel
- `form-control`: style bawaan input Bootstrap
- `sticky-top`: navbar tetap menempel di atas

Jadi, desain akhir halaman ini adalah gabungan antara Bootstrap dan CSS custom.

## Penjelasan `style.css`

### 1. Variabel CSS pada `:root`

Di awal file ada blok:

```css
:root {
  --ink: #1f2f46;
  --ink-soft: #355070;
  --peach: #f7a072;
  --mint: #77c9b7;
  --sky: #5fa8d3;
  ...
}
```

Bagian ini mendefinisikan custom properties atau variabel CSS. Fungsinya:

- memudahkan konsistensi warna
- memudahkan perubahan tema
- mengurangi pengulangan penulisan warna dan shadow

Contohnya, `var(--sky)` bisa dipakai berkali-kali tanpa harus menulis kode warna berulang.

### 2. Reset dan pengaturan global

Beberapa selector global yang penting:

- `* { box-sizing: border-box; }`
  Mengubah perhitungan ukuran elemen agar padding dan border masuk ke total width/height. Ini membuat layout lebih mudah dikontrol.

- `html { scroll-behavior: smooth; }`
  Membuat perpindahan ke anchor seperti `#profil` atau `#kontak` menjadi halus.

- `body { ... }`
  Mengatur font utama, line-height, background gradient, dan warna teks dasar.

- `h1, h2, h3 { font-family: "Poppins", sans-serif; }`
  Menyamakan tipografi heading.

- `.main-shell { max-width: 1020px; }`
  Membatasi lebar area utama agar isi tidak terlalu melebar di layar besar.

### 3. Styling Hero Section

Selector `.hero-section` mengatur tampilan pembuka halaman.

Teknik yang dipakai:

- kombinasi `linear-gradient` dan `url(...)` untuk background
- warna teks terang agar kontras dengan background gelap
- `border-bottom` sebagai garis aksen
- `box-shadow` untuk memberi kedalaman

`.hero-badge` membuat label kecil berbentuk pill dengan `border-radius: 999px`.

`header h1` diberi `animation: riseIn 0.8s ease-out;`, artinya judul utama muncul dengan efek naik dari bawah.

`@keyframes riseIn` mendefinisikan animasi dari kondisi:

- `opacity: 0` dan `transform: translateY(24px)`

menuju:

- `opacity: 1` dan `transform: translateY(0)`

Ini membuat tampilan hero terasa lebih hidup.

### 4. Navbar dan efek interaksi

`.custom-navbar` memberi navbar background transparan gelap, efek blur melalui `backdrop-filter`, dan shadow.

Pada `.custom-navbar .nav-link` ada beberapa hal penting:

- `position: relative` dipakai agar pseudo-element `::after` bisa diposisikan relatif terhadap link.
- `transition` membuat perubahan warna dan garis bawah berjalan halus.
- `::after` dipakai untuk membuat garis bawah animatif saat hover.

Logikanya:

- pada kondisi awal, `transform: scaleX(0)` sehingga garis tidak terlihat
- saat hover/focus, garis berubah menjadi `scaleX(1)` sehingga tampak seperti underline yang tumbuh dari kiri ke kanan

Ini adalah contoh penggunaan pseudo-element dan transform untuk efek visual tanpa menambah elemen HTML baru.

### 5. Card konten utama

Selector `.content-card` adalah salah satu komponen inti halaman. Fungsinya:

- memberi padding internal
- memberi `border-radius`
- memberi background panel
- memberi border halus
- memberi shadow
- memberi `scroll-margin-top: 92px`

`scroll-margin-top` penting karena navbar memakai `sticky-top`. Saat link navbar diklik, judul section tidak tertutup navbar.

Pseudo-element `.content-card::before` menambahkan garis dekoratif di bagian atas card. Ini membuat setiap section terlihat lebih modern tanpa menambah elemen HTML baru.

### 6. Pengaturan heading dan paragraf

- `h2` memiliki border bawah, ukuran font responsif dengan `clamp(...)`, dan efek transisi warna.
- `h2::before` dipakai untuk membuat garis aksen tambahan yang melebar saat card di-hover.
- `h3` mengatur subjudul.
- `p` mengatur warna teks dan line-height.
- `strong` diberi warna lebih tegas.
- `em` diberi warna berbeda agar bagian penting lebih menonjol.

### 7. Layout profil dengan Flexbox

Bagian profil memakai:

```css
.profil-container {
  display: flex;
  align-items: flex-start;
  gap: 30px;
  flex-wrap: wrap;
}
```

Penjelasannya:

- `display: flex` membuat foto dan teks bisa sejajar horizontal.
- `gap: 30px` memberi jarak antar elemen.
- `flex-wrap: wrap` membuat elemen bisa turun ke bawah jika ruang tidak cukup.
- `align-items: flex-start` menjaga semua item rata atas.

`.profil-img` mengatur ukuran foto, `object-fit: cover`, shadow, border, dan hover transform. Saat di-hover, foto sedikit naik, membesar, dan berotasi ringan.

`.profil-text` memakai `flex: 1`, artinya area teks akan mengisi sisa ruang yang tersedia.

### 8. Kotak informasi kontak

`.contact-info` dibuat seperti panel kecil di dalam section profil.

Properti penting:

- `background: linear-gradient(...)`
- `border-left: 5px solid var(--sky)`
- `box-shadow`
- `transition`

Saat hover, kotak bergeser sedikit ke kanan melalui `transform: translateX(5px)` dan shadow bertambah. Ini memberi kesan interaktif.

Pada `.contact-info ul`, `list-style-type: none` menghapus bullet bawaan list.

`.contact-info li:last-child` menghapus border bawah item terakhir agar tampilan lebih bersih.

### 9. Skill tags

`.tags` memakai Flexbox agar tag dapat dibungkus ke baris berikutnya.

`.tag` didesain seperti chip dengan:

- background gradient
- border-radius bulat
- shadow
- transisi hover

Saat hover:

- warna background berubah
- teks menjadi putih
- elemen sedikit naik
- shadow bertambah kuat

Ini menunjukkan penggunaan hover effect yang sederhana tetapi efektif.

### 10. Tabel pendidikan, pengalaman, dan prestasi

Selector `table` mengatur lebar dasar dan margin tabel.

`.custom-table th` memberi header tabel warna gelap dengan teks putih.

`.custom-table td` mengatur warna teks dan border isi tabel.

`.custom-table tbody tr:nth-child(even)` memberi warna berbeda pada baris genap. Teknik ini disebut zebra striping, fungsinya agar tabel lebih mudah dibaca.

`.custom-table tbody tr:hover` memberi efek highlight pada baris yang disentuh cursor, ditambah `box-shadow: inset 4px 0 0 var(--sky)` sehingga ada aksen garis di sisi kiri.

### 11. Styling form

Selector `form` mengatur panel form secara keseluruhan.

Bagian penting lain:

- `form label` dan `form p`: mengatur label agar tegas dan mudah dibaca
- `input[type="text"]`, `input[type="email"]`, `input[type="date"]`: mengatur input teks berdasarkan jenisnya
- `:focus`: memberi border, shadow, dan sedikit gerakan ketika input aktif
- `::placeholder`: mengatur warna placeholder

Penggunaan selector atribut seperti `input[type="email"]` membuat styling menjadi spesifik berdasarkan tipe input.

Untuk radio dan checkbox:

- `accent-color: var(--sky)` mengubah warna utama kontrol form modern
- ukuran diatur agar lebih jelas
- hover memberi efek `transform: scale(1.2)`

Selector berikut sangat penting:

```css
input[type="radio"] + label,
input[type="checkbox"] + label
```

Tanda `+` adalah adjacent sibling selector. Artinya CSS diterapkan ke `label` yang berada tepat setelah radio atau checkbox. Ini dipakai agar label ikut punya tampilan interaktif.

### 12. Tombol submit

`.btn-submit` mengatur warna gradient, shadow, uppercase, dan transisi tombol kirim.

Pseudo-element `.btn-submit::before` dipakai untuk membuat efek kilau menyapu tombol. Awalnya posisi elemen ini ada di luar kiri tombol (`left: -100%`), lalu saat hover berpindah ke kanan (`left: 100%`).

Tombol juga punya state:

- `:hover` untuk efek saat pointer diarahkan
- `:active` untuk efek saat tombol ditekan

### 13. Footer

`footer` memakai gradient gelap dan border atas sebagai penutup halaman. Warna dan shadow dibuat konsisten dengan tema utama website.

### 14. Media query untuk responsivitas

Ada dua media query utama:

### a. `@media (max-width: 768px)`

Dipakai untuk tablet dan sebagian besar layar ponsel. Beberapa perubahan yang dilakukan:

- ukuran judul hero diperkecil
- padding card dikurangi
- `.profil-container` diubah menjadi kolom
- foto profil diperkecil
- tag skill dipusatkan
- ukuran tombol dan teks disesuaikan

Ini memastikan layout tetap nyaman dibaca pada layar menengah dan kecil.

### b. `@media (max-width: 480px)`

Dipakai untuk layar ponsel kecil. Penyesuaian lebih lanjut meliputi:

- header lebih ringkas
- font heading diperkecil
- ukuran foto diperkecil lagi
- padding form dan card dipadatkan
- ukuran label, input, tag, dan footer dikecilkan

Hasilnya, halaman tetap proporsional di perangkat mobile.

### 15. Media query untuk cetak

Bagian `@media print` dipakai ketika halaman dicetak.

Perubahannya:

- navbar disembunyikan
- shadow card dihilangkan agar hemat tinta
- tombol submit disembunyikan
- beberapa elemen diatur agar tidak terpotong antar halaman cetak

Ini menunjukkan bahwa stylesheet juga mempertimbangkan kebutuhan print layout.

### 16. Theme override di bagian bawah file CSS

Setelah semua style awal, terdapat komentar:

Di bawah komentar ini ada `:root` kedua dan beberapa selector yang ditulis ulang, misalnya:

- `body`
- `.hero-section`
- `.custom-navbar`
- `.content-card`
- `h2`
- `.contact-info`
- `.tag`
- `.custom-table th`
- `.custom-table td`
- `input[...]`
- `.btn-submit`
- `footer`

Ini penting untuk dijelaskan karena CSS bekerja dengan aturan cascade. Jika selector yang sama muncul lagi di bawah, maka deklarasi yang paling bawah akan menang selama specificity-nya setara.

Jadi, file ini sebenarnya memiliki dua lapisan desain:

1. Tema awal yang lebih terang
2. Tema akhir dark modern yang ditulis di bagian bawah file

Akibatnya:

- struktur layout, spacing, hover, dan animasi dari bagian awal tetap dipakai
- tetapi warna akhir banyak diambil dari blok tema gelap di bagian bawah

Inilah alasan kenapa tampilan final website menjadi gelap modern, walaupun di bagian atas file ada warna-warna tema terang.

### 17. Selector yang bersifat persiapan atau semantik

Ada beberapa class/selector yang menarik untuk dicatat:

- `.hero-grid` ada di HTML, tetapi tidak memiliki aturan khusus di CSS. Layout hero tetap berjalan karena dibantu `row` dan `col-lg-*` dari Bootstrap.
- `.form-shell` ada di HTML, tetapi styling utama form tetap berasal dari selector `form`.
- `.navbar-toggler` di CSS sudah disiapkan, tetapi pada HTML saat ini tidak ada tombol toggler. Ini berarti CSS tersebut bisa dianggap sebagai persiapan jika suatu saat navbar dikembangkan menjadi collapse menu.

Catatan seperti ini penting karena menunjukkan bahwa tidak semua class harus selalu punya selector custom sendiri; kadang class dipakai sebagai penanda struktur, dokumentasi, atau hook pengembangan lanjutan.

## Konsep CSS yang Dipakai dalam Tugas Ini

- External CSS melalui file `style.css`
- CSS variables dengan `:root`
- Box model: margin, padding, border, shadow
- Flexbox pada `.profil-container`, `.tags`, dan beberapa bagian lain
- Bootstrap grid pada hero section
- Pseudo-class: `:hover`, `:focus`, `:active`, `:last-child`, `:nth-child(even)`
- Pseudo-element: `::before`, `::after`
- Transition dan transform untuk efek interaktif
- Animation melalui `@keyframes riseIn`
- Media query untuk responsive design
- Attribute selector seperti `input[type="text"]`
- Smooth scrolling dengan `scroll-behavior: smooth`
- Print stylesheet dengan `@media print`

## Kesimpulan

Secara keseluruhan, `index.html` bertugas menyusun konten portofolio secara terstruktur, sedangkan `style.css` memberikan identitas visual, interaksi, dan responsivitas. Kombinasi Bootstrap dan CSS custom membuat halaman lebih cepat dibangun, tetapi tetap memiliki desain yang khas.

Nilai penting dari tugas ini bukan hanya pada tampilannya, tetapi juga pada penerapan konsep CSS seperti layout responsif, hover effect, pseudo-element, selector spesifik, dan cascade. Bagian paling menarik dari file CSS ini adalah adanya penimpaan tema di bagian bawah, yang menunjukkan bagaimana urutan deklarasi dalam CSS dapat mengubah tampilan akhir halaman.

## Screenshot

### Hero Section

![Hero](./screenshots/HERO.png)

### Profil

![Profil](./screenshots/PROFIL.png)

### Pendidikan

![Pendidikan](./screenshots/PENDIDIKAN.png)

### Pengalaman

![Pengalaman](./screenshots/PENGALAMAN.png)

### Prestasi

![Prestasi](./screenshots/PRESTASI.png)

### Kontak

![Kontak](./screenshots/KONTAK.png)
