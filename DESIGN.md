# DESIGN.md — Bumi Kopi

## 1. Visual Direction & Aesthetic
- **Theme**: Dark Roast Editorial & Split-Screen Roastery
- **Mood**: Hangat, maskulin, otentik roastery spesialti, fokus pada profil sangrai dan origin kopi.
- **Typography**:
  - Display: `Instrument Serif` (elegan, kontras tinggi untuk headline roastery)
  - Body: `Plus Jakarta Sans` (bersih untuk deskripsi dan form)
  - Specs / Data: `JetBrains Mono` (untuk angka ketinggian, rasio blend, dan harga)

## 2. Color Tokens
- `--bg-dark`: `#120D0A` (Espresso gelap untuk hero & footer)
- `--bg-paper`: `#F6F1EA` (Kertas kopi hangat untuk katalog & form)
- `--surface`: `#FFFFFF`
- `--ink-dark`: `#1A130F`
- `--ink-light`: `#F7F3ED`
- `--muted-light`: `#B9ADA3`
- `--muted-dark`: `#6A5B51`
- `--accent`: `#C26D27` (Caramel / Copper Roast)
- `--border-dark`: `#2B211B`
- `--border-light`: `#E2D6C8`

## 3. Layout Architecture (Distinct from Siblings)
- **Navbar**: Dark translucent single-row bar dengan wordmark di kiri, navigasi tengah, `Admin CMS` & `Keranjang` di kanan.
- **Hero**: **50/50 Full-Bleed Dark Split-Viewport** — kiri latar espresso gelap dengan headline besar + spec origin; kanan foto full-height tanpa overlay kartu mengambang.
- **Alur Supply**: Horizontal 4-kolom editorial timeline dengan garis atas tipis (`border-top`), tanpa kotak kartu.
- **Katalog**: **2-Column Horizontal Product Rows** (gambar di kiri 38%, detail origin + dropdown gilingan + harga + tombol di kanan).
- **Prospek B2B**: Full-width warm paper band dengan form kiri dan daftar benefit B2B kanan.
- **Notifikasi Promo**: Floating bottom-left dark copper pill dengan tombol tutup `×`.
