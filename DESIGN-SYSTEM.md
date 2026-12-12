# NusaRasa — Design System

Versi 1.0 | Modern premium Indonesian heritage

## 1. Brand direction
Tagline: Bawa Pulang Rasa Nusantara. Visual hangat, editorial, elegan dan autentik; gunakan fotografi produk dengan tekstur alami, kemasan berkualitas, aksen motif Nusantara yang halus. Hindari gradient berlebihan, ornamen padat, card terlalu kotak, dan shadow berat. Logo wordmark NusaRasa dengan simbol daun atau motif geometris sederhana. Bahasa UI Indonesia, ramah dan ringkas.

## 2. Design tokens
| Token | Hex | Penggunaan |
|---|---|---|
| primary | #98452F | CTA, link aktif |
| primary-hover | #783322 | Hover CTA |
| background | #FAF7F0 | Canvas |
| surface | #FFFFFF | Card, dialog |
| foreground | #29251F | Teks utama |
| muted | #625C53 | Teks sekunder |
| border | #DED5C8 | Divider, dekorasi |
| input-border | #8C8073 | Batas input |
| accent | #C49A52 | Aksen dekoratif |
| success | #276749 | Status berhasil |
| danger | #B42318 | Error |
| warning | #875A12 | Peringatan |
| focus | #276749 | Focus ring |

Gunakan putih pada primary; jangan gunakan accent gold untuk teks kecil di atas cream. Status wajib memiliki label/icon selain warna. Verifikasi kontras WCAG AA pada implementasi.

```css
@import "tailwindcss";
@theme {
  --color-primary: #98452f;
  --color-primary-hover: #783322;
  --color-background: #faf7f0;
  --color-surface: #ffffff;
  --color-foreground: #29251f;
  --color-muted: #625c53;
  --color-border: #ded5c8;
  --color-input-border: #8c8073;
  --color-accent: #c49a52;
  --color-success: #276749;
  --color-danger: #b42318;
  --color-warning: #875a12;
  --color-focus: #276749;
  --font-sans: "Inter", system-ui, sans-serif;
  --font-display: "Playfair Display", Georgia, serif;
}
```
Simpan font lokal jika lisensi mengizinkan; fallback system font jika tidak tersedia. Jangan memerlukan Google Fonts CDN.

## 3. Typography dan layout
| Style | Desktop | Mobile | Weight / line-height |
|---|---|---|---|
| Hero | 56px | 36px | 600 / 1.12, display |
| H1 | 40px | 30px | 600 / 1.2, display |
| H2 | 30px | 24px | 600 / 1.25, display |
| H3 | 20px | 18px | 600 / 1.4, sans |
| Body | 16px | 16px | 400 / 1.6 |
| Small | 14px | 14px | 400 / 1.5 |
| Caption | 12px | 12px | 500 / 1.5 |

Spacing scale 4, 8, 12, 16, 24, 32, 48, 64, 96 px. Radius 8px input, 12px button, 16px card, 24px hero/dialog, full pill. Shadow card ringan `0 4px 20px rgba(41,37,31,.06)`. Container max 1280px; padding horizontal 16px mobile, 24px tablet, 40px desktop. Breakpoints Tailwind sm 640, md 768, lg 1024, xl 1280. Section spacing 40px mobile / 72px desktop. Grid produk 2 kolom mobile, 3 tablet, 4 desktop (katalog dengan sidebar dapat memakai 3 desktop). Gap 12–24px.

## 4. Component specifications
| Component | Visual dan behavior |
|---|---|
| Navbar | Logo, Home, Produk, search, wishlist, cart count, akun; sticky, mobile menu dan search expandable. |
| Button | Primary terracotta, secondary outline, ghost; tinggi 44–48px; hover, focus, disabled, pending. |
| ProductCard | Foto 4:5, badge kategori/stock, wishlist icon, asal, nama, rating, harga, CTA. Nama maksimal 2 baris; tombol wishlist tidak memicu navigasi card. |
| Input | Label di atas, tinggi 48px, placeholder bukan label, error di bawah, focus ring 2px. |
| Filter | Sidebar desktop, drawer mobile, chip filter aktif, reset dan apply pada mobile. |
| QuantityStepper | Minus/plus, angka, min 1 max stok; tombol disabled pada batas. |
| Badge | Pill kecil untuk stok, promo, status; label eksplisit. |
| Dialog/Drawer | Overlay redup, focus trap, Escape, close button, restore focus. |
| Toast | Feedback singkat untuk tambah cart/wishlist, voucher dan profil; error penting tetap inline. |
| EmptyState | Ikon sederhana, judul, deskripsi dan CTA relevan. |
| Footer | Logo, deskripsi, navigasi dan label toko demo; jangan mengarang kontak nyata. |

## 5. Page blueprints
| Halaman | Layout desktop | Adaptasi mobile |
|---|---|---|
| Home | Hero split copy/foto, CTA Jelajahi Produk, kategori 4 tile, featured grid, banner promo, best sellers, footer | Hero stacked, grid 2 kolom, CTA full width bila perlu |
| Katalog | Breadcrumb, heading, search/sort, sidebar 240px, grid dan pagination | Filter drawer, sort compact, grid 2 kolom |
| Detail produk | Breadcrumb, galeri 50%, informasi 50%, harga/stock/stepper/CTA, ulasan dan related products | Galeri atas, informasi bawah, sticky CTA jika tidak menutup konten |
| Keranjang | Item list 65%, summary 35%, voucher dan checkout | Card item stacked, summary di bawah |
| Checkout | Form alamat dan metode 60%, sticky order summary 40% | Satu kolom, total dan CTA di akhir |
| Payment simulation | Dialog atau section instruksi fiktif, konfirmasi dan batal | Full-width dialog dengan scroll |
| Success | Ikon sukses, ID order, ringkasan, CTA Lihat Pesanan dan Belanja Lagi | Centered, CTA stacked |
| Wishlist | Heading, grid card, empty state | Grid 2 kolom |
| Login/Register | Split editorial photo dan form max 440px, link silang | Form single column, foto opsional |
| Riwayat | Account sidebar, order cards dengan tanggal/status/total dan detail | Account tabs, order cards stacked |
| Detail pesanan | Status, item snapshot, alamat, biaya, CTA ulasan jika eligible | Semua section stacked |
| Profil | Account sidebar, form identitas dan alamat default | Tabs dan form single column |
| 404 | Judul Halaman tidak ditemukan, CTA kembali | Centered |

## 6. Interaction dan accessibility
Gunakan semantic HTML, satu H1 per halaman, landmark nav/main/footer, tombol untuk aksi dan link untuk navigasi. Semua icon-only button memiliki aria-label. Target sentuh minimal 44px. Focus terlihat, dialog dapat dioperasikan keyboard, perubahan cart dan error diumumkan via aria-live. Form error terhubung dengan aria-describedby. Animasi 150–250ms opacity/transform, hormati prefers-reduced-motion. Jangan membuat carousel autoplay. Gunakan aspect-ratio dan dimensi gambar agar layout stabil; lazy-load foto di bawah fold.

## 7. Copy dan states
CTA: Jelajahi Produk, Tambah ke Keranjang, Lanjut Checkout, Simulasikan Pembayaran, Lihat Pesanan, Simpan Perubahan. Empty: Belum ada produk favorit; Keranjangmu masih kosong; Tidak ada produk yang cocok. Error: Stok tidak mencukupi; Voucher belum memenuhi minimum belanja. Checkout wajib menampilkan “Ini adalah simulasi. Tidak ada pembayaran atau pengiriman nyata.” Login menampilkan akun demo dan peringatan jangan menggunakan password asli. Sediakan fallback foto lokal dan not-found state; tidak perlu skeleton dengan delay buatan.

## 8. Visual QA
Periksa 360, 390, 768, 1024, 1440px; tidak ada overflow, teks terpotong kritis, CTA tertutup sticky bar, atau kontras rendah. Periksa hover/focus/disabled/error, keyboard-only checkout, produk habis, nama produk panjang, keranjang kosong, voucher gagal, order sukses dan wishlist kosong. Semua halaman harus konsisten dengan token; jangan menambah warna atau font tanpa alasan.
