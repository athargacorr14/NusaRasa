# NusaRasa — Frontend Architecture

Versi 1.0 | Mengacu pada PRD.md dan DESIGN-SYSTEM.md

## 1. Stack dan batasan
React + Vite + TypeScript (strict) + Tailwind CSS v4. React Router untuk client routing, Zustand tanpa persist middleware untuk state global, React Hook Form + Zod untuk form, Lucide React untuk ikon, Sonner untuk toast. Vitest dan Testing Library untuk pengujian. Tidak ada server, API, database, browser storage atau layanan berbayar. Gunakan versi stabil yang kompatibel dan commit lockfile.

## 2. Setup
```bash
npm create vite@latest nusarasa -- --template react-ts
cd nusarasa
npm install
npm install tailwindcss @tailwindcss/vite react-router-dom zustand react-hook-form zod @hookform/resolvers lucide-react sonner
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```
Tambahkan plugin `tailwindcss()` ke plugins Vite bersama React, lalu `@import "tailwindcss";` pada CSS utama. Konfigurasi alias `@/` ke `src/` pada Vite dan tsconfig.app.json. Gunakan BrowserRouter; hosting statis harus fallback ke index.html untuk deep link.

## 3. Struktur folder
```text
nusarasa/
├── public/images/products/
├── src/
│   ├── app/                 # App, providers, router
│   ├── assets/              # logo, fonts, banners
│   ├── components/
│   │   ├── ui/              # Button, Input, Dialog, Badge, Toast
│   │   └── shared/          # EmptyState, Price, ProductCard
│   ├── layouts/             # StoreLayout, AuthLayout, AccountLayout
│   ├── features/
│   │   ├── home/
│   │   ├── catalog/
│   │   ├── product/
│   │   ├── cart/
│   │   ├── checkout/
│   │   ├── orders/
│   │   ├── wishlist/
│   │   ├── auth/
│   │   ├── profile/
│   │   └── reviews/
│   ├── data/                # products.json, users.json, vouchers.json,
│   │                        # reviews.json, orders.json, categories.json
│   ├── stores/              # commerce.store.ts, auth.store.ts
│   ├── types/               # domain.ts
│   ├── lib/                 # seed.ts, pricing.ts, selectors.ts
│   ├── utils/               # formatCurrency, formatDate
│   ├── styles/              # index.css, tokens.css
│   ├── test/                # setup.ts, integration tests
│   └── main.tsx
├── PRD.md
├── ARCHITECTURE.md
├── DESIGN-SYSTEM.md
├── README.md
└── vite.config.ts
```
Setiap feature memiliki `pages/`, `components/`, `hooks/`, `schemas/` sesuai kebutuhan, bukan folder kosong. Route page berada di feature pemiliknya. Shared UI tidak mengimpor feature. Feature mengakses domain melalui store/selectors, bukan internal feature lain.

## 4. Routing
| Route | Page | Access |
|---|---|---|
| / | HomePage | Public |
| /products | CatalogPage | Public |
| /products/:slug | ProductDetailPage | Public |
| /cart | CartPage | Public |
| /wishlist | WishlistPage | Public |
| /login | LoginPage | Guest |
| /register | RegisterPage | Guest |
| /checkout | CheckoutPage | Customer |
| /checkout/success/:orderId | OrderSuccessPage | Owner |
| /account/orders | OrdersPage | Customer |
| /account/orders/:orderId | OrderDetailPage | Owner |
| /account/profile | ProfilePage | Customer |
| * | NotFoundPage | Public |

ProtectedRoute memeriksa userId aktif; redirect login menyimpan path internal yang aman. Order route memeriksa ownership; ID tidak valid menampilkan not found. Filter katalog menggunakan URLSearchParams (q, category, region, min, max, inStock, sort, page); URL bukan tempat menyimpan data pribadi.

## 5. Domain model
```ts
export type Category = 'food' | 'drink' | 'craft' | 'hampers';
export interface Product {
  id: string; slug: string; name: string; category: Category;
  region: string; description: string; price: number; stock: number;
  images: string[]; featured: boolean; soldCount: number;
}
export interface Address {
  recipient: string; phone: string; street: string;
  city: string; province: string; postalCode: string;
}
export interface User {
  id: string; name: string; email: string; demoPassword: string;
  phone: string; address?: Address;
}
export interface CartItem { productId: string; quantity: number; }
export interface Voucher {
  code: string; type: 'percent' | 'fixed'; value: number;
  minSubtotal: number; maxDiscount?: number;
}
export interface Review {
  id: string; userId: string; productId: string;
  rating: number; comment: string; createdAt: string;
}
export type PaymentMethod = 'qris' | 'bank_transfer' | 'cod';
export interface OrderItem extends CartItem { name: string; unitPrice: number; image: string; }
export interface Order {
  id: string; userId: string; items: OrderItem[]; address: Address;
  subtotal: number; discount: number; shipping: number; total: number;
  voucherCode?: string; paymentMethod: PaymentMethod;
  paymentStatus: 'paid' | 'unpaid'; status: 'paid' | 'confirmed'; createdAt: string;
}
```
Seed JSON harus sesuai tipe dan divalidasi pada test. Gunakan `structuredClone` saat bootstrap agar seed tidak termutasi. Rating dihitung dari reviews, bukan field duplikat pada produk. ID baru menggunakan crypto.randomUUID().

## 6. State management
- auth store: users, currentUserId, login/register/logout/updateProfile. Password hanya dummy dan tidak ditampilkan di UI; jangan gunakan password nyata.
- commerce store: products, cart, wishlistIds, activeVoucherCode, orders, reviews. Aksi add/update/remove cart, toggle wishlist, apply/remove voucher, placeOrder, upsertReview, clearSessionShopping.
- Local state: modal, galeri aktif, form, menu mobile; URL state untuk filter. Derived selectors: cartCount, totals, filteredProducts, rating, ordersByUser. Jangan simpan total terpisah dari sumbernya.
- Logout mengosongkan cart/wishlist/voucher; data akun dan order tetap di memori. Login mempertahankan cart/wishlist guest. Reload menginisialisasi semua store dari seed.

## 7. Data flow dan checkout
```mermaid
flowchart TD
  A[Local JSON seeds] --> B[In-memory stores]
  B --> C[Selectors]
  C --> D[React UI]
  D --> E[User actions]
  E --> B
  E --> F[Validation and pricing]
  F --> B
```
`placeOrder` menerima userId, address, paymentMethod. Dalam satu synchronous Zustand set transaction, periksa user aktif, cart nonempty, kuantitas, stok dan voucher; hitung pricing melalui fungsi murni; buat snapshot order; kurangi stok; tambah order; kosongkan cart/voucher. Return order ID atau typed error. UI memakai submit lock dan navigasi replace ke success. Pembayaran QRIS/transfer hanya commit setelah konfirmasi simulasi; COD commit setelah konfirmasi order. Jangan gunakan effect untuk membuat order.

## 8. Validation dan conventions
Zod schema untuk login/register, address, profile, review; business rules juga divalidasi pada store. Gunakan integer IDR, Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', maximumFractionDigits: 0 }), tanggal ISO. Komponen PascalCase, hooks useCamelCase, helper camelCase, file domain kebab-case. Hindari any, mutation langsung, prop drilling panjang, komponen monolitik. UI error inline dan toast untuk feedback aksi. Tidak perlu mock HTTP atau artificial latency.

## 9. Testing dan deployment
Tambahkan script `test: vitest run`, `test:watch: vitest`. Unit test pricing, voucher, filter, stock dan review eligibility; integration test login, checkout, order ownership dan reset seed. Jalankan `npm run lint`, `npm run test`, `npm run build`, `npm run preview`. Deploy dist/ ke static hosting; untuk Vercel gunakan rewrite SPA `{"rewrites":[{"source":"/(.*)","destination":"/index.html"}]}`. Tidak perlu env secrets. README berisi setup, akun demo, fitur dan keterbatasan simulasi.
