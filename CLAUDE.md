# Project Overview
Aplikasi web Next.js 15 (App Router) + Tailwind CSS + TypeScript (Strict) sebagai kado ulang tahun pacar (LDR). Aplikasi dirancang dengan alur interaktif yang terdiri dari 3 fase utama:
1. **Gatekeeper Quiz (Kuis Jebakan)**: Kuis lucu/romantis untuk memverifikasi identitas sang pacar (contoh: "Hutao vs Aku") sebelum bisa masuk ke halaman utama.
2. **Main Dashboard & Photo Gallery**: Grid galeri foto kenangan bersama yang jika diklik membuka modal "Surat Cinta" statis dengan transisi estetik.
3. **Gacha Kupon LDR**: Sistem gacha interaktif bertema game untuk mendapatkan kupon LDR (contoh: "Kupon Temu", "Kupon Bebas Marah", "Kupon VC Seharian").

---

# Tech Stack
- **Framework**: Next.js 15 (App Router)
- **Styling**: Tailwind CSS & Vanilla CSS (untuk custom keyframes/efek glassmorphism)
- **Language**: TypeScript (Strict Mode)
- **State Management**: React State (Local / Context) & LocalStorage (untuk menyimpan progress kuis & kupon gacha)
- **Database/Backend**: Tidak ada (Zero backend, semua data statis/lokal)

---

# Design Guidelines
- **Theme**: *Pinkish, Romantic, and Elegant*
- **Color Palette**:
  - Primary Pink: `#FFB7C5` (Cherry Blossom) / `#FF85A1` (Rose Pink)
  - Soft Background: `#FFF5F7` (Lavender Blush)
  - Elegant Accents: `#D81B60` (Deep Pink) / `#4A154B` (Plum)
  - Glassmorphism: Semi-transparan putih `rgba(255, 255, 255, 0.4)` dengan backdrop-blur dan border soft pink tipis.
- **Typography**: Font Sans Serif bulat yang lucu dan playful (seperti Quicksand) dipadukan dengan aksen tulisan tangan romantis yang lucu (seperti Caveat melalui Google Fonts) untuk header atau kutipan surat.
- **Mobile-Responsive**: Wajib optimal di perangkat mobile (portabel) karena sebagian besar pacar membuka kado ini di handphone.
- **Micro-Animations & Transitions**: Efek hover lembut, transisi fading, modal slide-up, serta floating heart particles (menggunakan CSS/JS sederhana tanpa library berat).

---

# Coding Conventions & Do's/Don'ts
### Do's:
- **Modular Components**: Pisahkan komponen UI secara modular (misal: `QuizCard`, `GalleryGrid`, `GachaSystem`, `CouponModal`).
- **Clean Tailwind**: Gunakan utility classes secara teratur, jika terlalu panjang buat custom utility atau extract ke CSS.
- **TypeScript Type Safety**: Selalu deklarasikan type/interface untuk data kuis, foto, dan kupon gacha.
- **Custom React Hooks**: Gunakan hooks untuk state yang berulang (misalnya untuk state Gacha atau Kuis).

### Don'ts:
- **No Physics Libraries**: Jangan menginstal library fisika yang berat (seperti Matter.js). Cukup gunakan CSS transitions/animations dan SVG untuk partikel hati atau efek gacha.
- **No Over-complicated Backend**: Hindari penggunaan database (seperti Firebase/Supabase) kecuali benar-benar diperlukan. Simpan riwayat gacha pacar di `localStorage`.
- **No Tacky/Norak Designs**: Jaga agar warna pink tidak terlalu mencolok/neon. Gunakan warna pastel lembut dengan kontras teks yang baik agar terlihat premium dan elegan.
- **No Unused Packages**: Minimalkan package pihak ketiga untuk menjaga performa loading aplikasi.
