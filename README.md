# 🐾 The Serverless Odyssey — Petshop Catalog

Aplikasi katalog petshop berbasis **Full-Stack Serverless** dengan dua peran pengguna: **Owner** (mengelola produk) dan **Customer** (menjelajahi katalog).

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

## 📌 Fitur Utama

| Peran | Kemampuan |
|-------|-----------|
| **Customer** | Melihat katalog, mencari & memfilter produk (makanan, aksesori, perawatan), melihat detail produk |
| **Owner** | Login, tambah / ubah / hapus produk, unggah foto produk, kelola stok & harga |

## 🏛️ Arsitektur 4 Pilar

| Pilar | Teknologi | Peran |
|-------|-----------|-------|
| **1. Presentation & Compute** | Next.js 16 (App Router) | UI, Server Components, Server Actions |
| **2. Data & Auth** | Supabase (PostgreSQL + Auth + RLS) | Data produk, akun, pembatasan hak akses Owner vs Customer |
| **3. Media Delivery** | Cloudinary CDN | Penyimpanan & optimasi foto produk |
| **4. Delivery & Edge** | Vercel + GitHub | CI/CD otomatis, hosting di Edge Network |

```
Browser ──► Vercel Edge (Next.js 16) ──► Supabase PostgreSQL (RLS)
                    │
                    └──────────────────► Cloudinary CDN (gambar)
```

## ⚙️ Panduan Setup Lokal

**Prasyarat:** Node.js 20+, akun Supabase, akun Cloudinary.

```bash
# 1. Clone repositori
git clone https://github.com/<username>/<nama-repo>.git
cd <nama-repo>

# 2. Install dependensi
npm install

# 3. Siapkan environment variable
cp .env.example .env.local
# Lalu isi semua nilai di .env.local

# 4. Jalankan server development
npm run dev
```

Buka <http://localhost:3000>.

> ⚠️ **Jangan pernah commit `.env.local`.** File ini sudah dilindungi `.gitignore`.

## 🌿 Aturan Git Branch (4 Langkah)

1. **Sinkronisasi** — `git checkout dev && git pull origin dev`
2. **Buat branch fitur** — `git checkout -b feature/<nama-fitur>` (contoh: `feature/katalog-produk`)
3. **Commit kecil & jelas** — gunakan format `feat:`, `fix:`, `docs:`, `chore:`
4. **Pull Request** — push branch, buka PR ke `dev`, setelah review merge ke `main` (otomatis deploy ke Vercel)

Branch `main` selalu stabil dan tidak boleh di-push langsung.

## 🔐 Keamanan

- Secret hanya disimpan di `.env.local` (lokal) dan Environment Variables Vercel (produksi).
- Row Level Security (RLS) Supabase aktif: Customer hanya boleh membaca, Owner boleh menulis.
- `SUPABASE_SERVICE_ROLE_KEY` dan `CLOUDINARY_API_SECRET` hanya dipakai di sisi server.

## 📄 Lisensi

Proyek perkuliahan — untuk tujuan edukasi.