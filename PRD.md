# NusaRasa — Product Requirements Document

Versi 1.0 | MVP | Frontend only

## 1. Product overview
NusaRasa adalah toko oleh-oleh Nusantara dengan tagline **Bawa Pulang Rasa Nusantara**. Pengunjung dapat menemukan makanan, minuman, kerajinan dan hampers khas Indonesia, lalu menyelesaikan simulasi pembelian dalam satu aplikasi web responsif.

## 2. Tujuan dan ruang lingkup
- Menyediakan pengalaman belanja dari discovery hingga riwayat pesanan.
- Mendemonstrasikan routing, form validation, state management dan reusable UI.
- Seluruh data awal berasal dari JSON lokal; perubahan hanya hidup dalam memori selama aplikasi berjalan.
- Tidak ada backend, database, localStorage, sessionStorage, API eksternal, admin dashboard, pembayaran nyata, pengiriman nyata atau autentikasi produksi.
- Bahasa UI Indonesia, mata uang IDR, kode dan identifier bahasa Inggris.

## 3. Pengguna
Customer adalah satu-satunya role. Guest dapat melihat katalog, mencari, memfilter, melihat detail, mengisi keranjang dan wishlist. Login dummy diperlukan untuk checkout, riwayat, profil dan menulis ulasan. Keranjang guest tetap tersedia setelah login. Logout menghapus data sesi pribadi dari tampilan, tetapi mempertahankan data akun dalam memori untuk login kembali; keranjang dan wishlist aktif dikosongkan.

## 4. Functional requirements
| ID | Fitur | Requirement dan acceptance criteria |
|---|---|---|
| FR-01 | Home | Navbar, hero, kategori, produk unggulan, produk terlaris, banner promo dan footer. CTA menuju katalog; kategori membuka katalog dengan filter terkait. |
| FR-02 | Katalog | Grid produk, jumlah hasil, pagination 12 item, sort harga naik/turun, rating dan nama. Produk habis tetap terlihat dengan label habis. |
| FR-03 | Pencarian dan filter | Pencarian case-insensitive nama/deskripsi/daerah; filter kategori, daerah, rentang harga, stok. Filter digabung AND, pilihan dalam satu kategori OR. Reset filter dan empty state tersedia; perubahan filter kembali ke halaman 1. |
| FR-04 | Detail | Foto, nama, asal, harga, deskripsi, stok, rating, ulasan, kuantitas, wishlist, add to cart dan produk terkait. Kuantitas tidak melebihi stok; produk habis tidak dapat dibeli. |
| FR-05 | Keranjang | Tambah produk, ubah kuantitas, hapus, subtotal, voucher dan estimasi total. Produk yang sama digabung; tombol checkout nonaktif jika kosong. |
| FR-06 | Voucher | NUSA10: diskon 10% subtotal, minimum Rp100.000, maksimum Rp25.000. HEMAT15: potongan Rp15.000, minimum Rp150.000. Satu voucher per pesanan, case-insensitive, dapat dihapus; validasi ulang saat keranjang berubah. |
| FR-07 | Checkout | Login diperlukan; form nama penerima, telepon, alamat, kota, provinsi, kode pos; ringkasan biaya; pilih QRIS, transfer bank atau COD simulasi. Tampilkan konfirmasi bahwa tidak ada pembayaran nyata. |
| FR-08 | Pembayaran | QRIS dan transfer menampilkan instruksi fiktif tanpa rekening/QR yang dapat dibayar. Tombol Simulasikan pembayaran membuat pesanan berstatus Paid; COD membuat pesanan Confirmed dengan pembayaran Unpaid. Batal tidak membuat pesanan. |
| FR-09 | Riwayat | Daftar pesanan akun aktif, detail item, alamat, biaya, metode, status dan tanggal. Pesanan baru tampil setelah checkout; empty state menuju katalog. |
| FR-10 | Wishlist | Toggle favorit dari card/detail, daftar favorit, hapus, tambah ke keranjang jika tersedia. |
| FR-11 | Ulasan | Semua pengguna membaca ulasan; customer hanya dapat mengulas produk yang pernah dibeli dalam pesanan Paid atau Confirmed. Rating 1–5, komentar 10–500 karakter, satu ulasan per akun per produk, dapat diedit. Rating agregat diperbarui. |
| FR-12 | Autentikasi dummy | Login/register/logout, validasi email dan password minimal 8 karakter, email unik. Akun demo customer@nusarasa.test / Demo1234. Route terlindungi mengarahkan ke login dan kembali ke tujuan semula. Tidak mengklaim keamanan produksi. |
| FR-13 | Profil | Lihat/edit nama, telepon dan alamat default; email read-only. Perubahan langsung tercermin pada checkout berikutnya. |

## 5. User flows
- Discovery: Home → Katalog → Filter → Detail → Tambah ke keranjang.
- Purchase: Keranjang → Voucher → Login jika guest → Checkout → Simulasi pembayaran → Sukses → Riwayat/detail pesanan.
- Retention: Wishlist → Detail → Keranjang; Riwayat → Detail produk → Ulasan; Profil → Edit → Simpan.
- Error recovery: stok tidak cukup atau voucher tidak valid → pesan inline → koreksi → coba lagi.

## 6. Business rules
- Harga berupa integer rupiah; subtotal = jumlah harga × kuantitas; diskon dibulatkan ke bawah; ongkir flat Rp15.000 untuk keranjang tidak kosong; total = subtotal − diskon + ongkir. Tidak ada pajak tambahan dalam demo.
- Stok dikurangi hanya ketika pesanan berhasil dibuat, bukan ketika barang masuk keranjang. Validasi stok dan voucher kembali sebelum commit. Simpan snapshot nama, harga, kuantitas dan alamat pada order. Cegah submit ganda; kosongkan keranjang dan voucher setelah sukses.
- Semua akun, order, ulasan dan perubahan stok reset saat reload. Navigasi internal tidak mereset state. Data order dan profil hanya ditampilkan untuk akun aktif; isolasi ini bersifat simulasi UI, bukan security boundary.
- Telepon 8–15 digit (boleh awalan +); kode pos 5 digit; field alamat wajib. Password demo tidak boleh menggunakan kredensial asli.

## 7. Seed data
Minimal 24 produk, masing-masing 6 untuk Makanan, Minuman, Kerajinan dan Hampers; minimal 6 daerah (mis. Yogyakarta, Bandung, Bali, Medan, Makassar, Jakarta). Contoh: bakpia, keripik, kopi Gayo, teh, batik, anyaman, hampers Lebaran. Harga, stok, foto lokal, deskripsi, slug unik; minimal 2 produk habis dan 8 produk unggulan. Sertakan akun demo, 2 voucher, 6 ulasan dan 2 pesanan historis demo yang konsisten dengan produk.

## 8. Non-functional requirements
- Responsive 360–1440+ px, keyboard navigation, focus visible, label form, alt text, kontras WCAG AA.
- Tidak ada horizontal overflow; empty/error/loading state yang relevan. Tidak ada loading jaringan palsu yang menghambat.
- Build TypeScript dan Vite berhasil; tidak ada console error pada alur utama.
- Foto produk lokal dengan fallback; tidak bergantung pada koneksi eksternal.

## 9. Definition of done
Semua FR dapat diuji melalui UI; seluruh CTA berfungsi; tidak ada halaman placeholder. Uji guest checkout redirect, login salah/benar, register, filter kosong, stok habis, batas kuantitas, voucher valid/tidak valid, ketiga metode pembayaran, submit ganda, isolasi order antar akun, ulasan eligible/ineligible, logout, reload reset, serta viewport 360/768/1440. Jalankan lint, test dan production build.
