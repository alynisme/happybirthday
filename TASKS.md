# Implementation Checklist (TASKS.md)

Pedoman pengerjaan proyek kado ulang tahun LDR interaktif. Ikuti langkah demi langkah untuk setiap fase.

- [x] **Phase 1: Foundation (Setup UI Layout Dasar & Warna)**
  - [x] Setup boilerplate Next.js 15 (App Router) + Tailwind CSS + TypeScript.
  - [x] Konfigurasi `tailwind.config.ts` dengan palet warna custom (Pinkish, Rose, Pastel, Glassmorphism).
  - [x] Tambahkan Google Fonts (Outfit untuk body, Playfair Display atau Great Vibes untuk font romantis).
  - [x] Buat layout dasar aplikasi (Navbar minimalis, background floating particles sederhana, footer romantis).
  - [x] Hubungkan Google Fonts di `app/layout.tsx`.

- [x] **Phase 2: Gatekeeper Quiz (UI Kuis "Hutao vs Aku" & Logika)**
  - [x] Buat data kuis statis berisi pertanyaan lucu seputar hubungan (minimal 3-5 soal, misal: "Siapa yang paling sering ngambek?", "Hutao vs Aku, pilih siapa?").
  - [x] Rancang komponen `QuizCard.tsx` dengan nuansa glassmorphism elegan.
  - [x] Implementasikan logika kuis:
    - [x] Jika jawaban salah atau memicu "jebakan" (misal pilih Hutao), tampilkan modal/alert lucu ("Eits, yakin? Pikirkan baik-baik! 🥺").
    - [x] Jika jawaban benar semua, simpan status sukses ke `localStorage` dan buka akses ke Dashboard Utama.
  - [x] Tambahkan efek transisi halus saat berpindah soal kuis.

- [x] **Phase 3: Main Menu & Gallery (UI Dashboard, Grid Foto, & Surat Cinta)**
  - [x] Rancang halaman dashboard utama yang elegan dengan pesan pembuka romantis.
  - [x] Buat komponen `PhotoGallery.tsx` berupa grid foto masonry-like atau grid card rapi.
  - [x] Tambahkan efek hover premium pada setiap foto (zoom lembut, overlay caption romantis, glow pinkish).
  - [x] Buat komponen `LoveLetterModal.tsx` statis. Saat foto diklik, modal terbuka menampilkan surat cinta romantis yang diformat indah dengan font tulisan tangan.
  - [x] Tambahkan fitur penutup modal yang mulus dengan backdrop blur.

- [ ] **Phase 4: Gacha System (Integrasi Gacha & Kupon LDR)**
  - [ ] Buat daftar kupon LDR statis dengan tingkatan kelangkaan:
    - **Bintang 5 (Super Rare)**: *Kupon Temu/Date Gratis*, *Kupon VC 24 Jam*.
    - **Bintang 4 (Rare)**: *Kupon Bebas Marah*, *Kupon Makanan Gratis*, *Kupon Dengerin Curhat*.
  - [ ] Rancang komponen `GachaSystem.tsx` dengan animasi interaktif:
    - Tombol tarik gacha (Pull 1x / Pull 10x).
    - Animasi transisi mirip game (layar menjadi gelap, muncul bintang jatuh warna emas/ungu).
  - [ ] Buat logika gacha berbasis persentase probabilitas (gacha pool).
  - [ ] Tampilkan hasil gacha dalam bentuk kartu kupon digital yang cantik.
  - [ ] Simpan kupon yang sudah didapatkan pacar ke dalam `localStorage` agar tidak hilang saat reload halaman (Inventory Kupon).

- [ ] **Phase 5: Polish & Pre-Deploy (Animasi, Responsivitas Mobile, & Testing)**
  - [ ] Optimalkan seluruh tampilan UI untuk layar HP (mobile-first design).
  - [ ] Tambahkan background music player opsional (musik lofi/romantis lembut) yang bisa di-toggle (mute/unmute) oleh pacar.
  - [ ] Tambahkan efek taburan kelopak bunga/hati (floating particles) di latar belakang.
  - [ ] Lakukan verifikasi fungsionalitas: kuis, penyimpanan localStorage, transisi halaman, dan modal.
  - [ ] Pastikan tidak ada type error pada TypeScript.
