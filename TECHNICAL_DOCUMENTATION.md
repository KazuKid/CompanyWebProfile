# Dokumentasi Teknis & PRD: Law Firm Profile

## 1. Product Requirements Document (PRD)

### 1.1 Ringkasan Eksekutif
Aplikasi company profile untuk firma hukum (Rusdi & Co. / Law Firm) yang dirancang untuk menampilkan tingkat profesionalisme, keandalan, dan deskripsi pelayanan hukum yang komprehensif. Aplikasi berjalan di peramban web dan bertujuan untuk membangun kredibilitas dengan calon klien serta memudahkan mereka untuk menghubungi firma.

### 1.2 Tujuan Produk
- Menyediakan platform online yang representatif dan tampak premium.
- Memberikan informasi rinci mengenai area praktik hukum (Practice Areas).
- Membangun kepercayaan melalui halaman "About Us".
- Memudahkan calon klien untuk meminta konsultasi melalui halaman "Contact".

### 1.3 Target Pengguna
- **Klien Individu**: Mencari bantuan hukum personal (misal: Hukum Keluarga, Perdata).
- **Klien Korporat**: Mencari representasi hukum komersial, merger & akuisisi (Corporate Law).

### 1.4 Fitur Utama (Requirements)
1. **Navigasi Global**: Navbar responsif dengan menu yang jelas ke semua halaman utama.
2. **Halaman Beranda (Home)**: Menampilkan *Hero Section*, pengantar firma, sorot area praktik utama, serta CTA (Call-to-Action) untuk konsultasi.
3. **Halaman Tentang Kami (About)**: Menjelaskan sejarah panjang firma, nilai-nilai etika, dan keunggulan.
4. **Halaman Area Praktik (Practice Areas)**: Daftaran layanan secara lengkap (Corporate Law, Civil Litigation, Family Law) menggunakan *Service Card*.
5. **Halaman Kontak (Contact)**: Alamat fisik, email, telepon, formulir interaktif (rencana) untuk komunikasi langsung.
6. **UI/UX & Animasi**: 
   - Transisi halaman yang mulus.
   - Animasi mikro seperti *fade-in* dan *slide-up*.
   - Tema Premium menggunakan palet deep-navy dan warna emas elegan.

---

## 2. Dokumentasi Teknis (Technical Architecture Document)

### 2.1 Stack Teknologi
- **Framework Frontend**: Vue.js 3 (Composition API menggunakan sintaks `<script setup>`)
- **Pembangun Aplikasi (Build Tool)**: Vite (Menjamin *hot module replacement* dan *build* cepat)
- **Routing**: Vue Router 4 (Sejarah HTML5 rute web)
- **Styling**: Vanilla CSS murni dengan integrasi CSS Variables (Custom Properties)
- **Manajer Paket**: npm (Node Package Manager)

### 2.2 Arsitektur dan Struktur Struktur Proyek
Aplikasi mengikuti konvensi tata letak Vue.js standar yang difasilitasi Vite:

```text
lawfirm-profile/
├── index.html           # Entry point utama aplikasi
├── package.json         # Konfigurasi dependensi (Vue 3, vue-router 4) dan skrip npm
├── vite.config.js       # Konfigurasi pembangun Vite dan plugin @vitejs/plugin-vue
└── src/
    ├── main.js          # Inisialisasi Root Vue instance, memasang (mounting) router dan global CSS
    ├── App.vue          # Layot basis hierarki (Memuat Navbar, RouterView, dan Footer)
    ├── style.css        # Sistem desain CSS Global
    ├── router/
    │   └── index.js     # Definisi peta rute (Routing Map) dan lazy-loading komponen pages
    ├── components/      # Komponen mandiri pendukung (UI Reusable)
    │   ├── NavBar.vue   # Menu navigasi header
    │   ├── FooterSection.vue # Bagian footer dengan tautan profil
    │   ├── HeroSection.vue   # Banner Hero besar pada halaman Beranda
    │   └── ServiceCard.vue   # Komponen kartu presentasi layanan/praktik
    └── views/           # Halaman yang dipetakan langsung dengan URL rute
        ├── HomeView.vue         # Rute: "/"
        ├── AboutView.vue        # Rute: "/about"
        ├── PracticeAreasView.vue# Rute: "/practice-areas"
        └── ContactView.vue      # Rute: "/contact"
```

### 2.3 Sistem Desain & Konvensi Styling (Design System)
Pola desain terpusat di `src/style.css` menggunakan variabel `:root`. Penggunaan file eksternal seperti *TailwindCSS* tidak diikutsertakan; struktur UI bergantung pada kelas semantik dan utilitas mandiri.

- **Palet Warna**:
  - `Primary (Deep Navy)`: `#0F172A`
  - `Accent (Gold)`: `#D4AF37`
  - `Background`: `#FAFAFA` (Light) dan `#FFFFFF` (White)
  - `Text`: `#333333` (Gelap Charcol) & `#64748B` (Muted)
- **Tipografi**:
  - Heading font (H1-H6): *Playfair Display*, serif.
  - Body font: *Inter*, sans-serif.
- **Animasi & Elemen Dinamis**:
  - Transisi rute halaman dilindungi dalam `<transition name="fade" mode="out-in">` di `App.vue`.
  - CSS Keyframes seperti `@keyframes fadeIn` dan `@keyframes slideUp` terpasang di kelas `.fade-in` dan `.slide-up`.

### 2.4 Alur Routing (Routing Flow)
Didefinisikan dalam `src/router/index.js`, arsitektur rute mengutamakan performa dengan *Code Splitting*:
1. Rute utama `HomeView.vue` dimuat sinkron pada *initial load*.
2. Rute sisanya (`/about`, `/practice-areas`, `/contact`) menggunakan strategi _Lazy Loading_ `() => import(...)`, yang berarti bundel JavaScript untuk halaman spesifik baru akan diunduh saat rute dituju.
3. Fungsi **Scroll Behavior** khusus disematkan supaya setiap berpindah rute, posisi halaman tereset ke puncak *windows* (`top: 0`), atau navigasi *smooth* ke spesifik elemen bila memiliki *hash link*.

### 2.5 Perintah Tersedia (CLI Scripts)
Skrip bawaan dikonfigurasi pada environment Node.js:
- `npm run dev`: Meluncurkan server *development* Vite (localhost).
- `npm run build`: Membangun asset minified dan *code-splitting* untuk ditayangkan di *production* ke folder `/dist`.
- `npm run preview`: Membuka server untuk menguji hasil direktori folder `/dist` di komputer *local* seakan menyerupai format produksi.
