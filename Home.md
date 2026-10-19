# 📖 Selamat Datang di Wiki Anitoki

Dokumentasi resmi untuk pengembangan, arsitektur, deployment, dan otomatisasi platform **[Anitoki](https://anitoki.id)**.

---

## 📑 Daftar Isi

1. [Arsitektur Sistem](#1-arsitektur-sistem)
2. [Tech Stack](#2-tech-stack)
3. [Panduan Instalasi & Menjalankan Proyek](#3-panduan-instalasi--menjalankan-proyek)
4. [Konfigurasi Environment Variables (`.env`)](#4-konfigurasi-environment-variables-env)
5. [Skrip Otomasi & Scraper (`scripts/`)](#5-skrip-otomasi--scraper-scripts)
6. [Aplikasi Mobile Flutter (`mobile/`)](#6-aplikasi-mobile-flutter-mobile)
7. [Integrasi Pihak Ketiga](#7-integrasi-pihak-ketiga)

---

## 1. Arsitektur Sistem

Anitoki dirancang dengan arsitektur monorepo modular:
- **Frontend & Backend API**: Berjalan di atas **Next.js 14 (App Router)** yang mendukung Server Components, Server-Side Rendering (SSR), dan Dynamic Streaming.
- **Database**: **MongoDB Atlas** menggunakan schema terstruktur via Mongoose (`Anime`, `Comment`, `User`).
- **CDN & Storage**: **Cloudflare R2** untuk caching poster anime beresolusi tinggi, serta **DoodStream / Playmogo** untuk video streaming cadangan.
- **Mobile Client**: Aplikasi multiplatform Android & iOS berbasis **Flutter** di direktori `mobile/`.

---

## 2. Tech Stack

| Komponen | Teknologi |
| :--- | :--- |
| **Framework Web** | Next.js 14 (App Router, Node.js runtime) |
| **Styling** | Tailwind CSS 3.4, Vanilla CSS Custom Variables |
| **Database** | MongoDB & Mongoose ORM |
| **Video Player** | HLS.js (Adaptive Bitrate Streaming) |
| **Autentikasi Web** | Firebase Auth & Telegram Widget OAuth |
| **Payment Gateway** | WijayaPay / Saweria QRIS API |
| **Aplikasi Mobile** | Flutter SDK (Provider, Video Player, Dio) |

---

## 3. Panduan Instalasi & Menjalankan Proyek

### Prasyarat
- **Node.js**: v18.17.0 atau lebih tinggi
- **npm** atau **yarn**
- **Flutter SDK**: v3.19+ (jika ingin membangun aplikasi mobile)

### Langkah Menjalankan Web

```bash
# 1. Clone repository
git clone https://github.com/kudanilkuat/anitoki.git
cd anitoki

# 2. Install dependencies
npm install
# atau
yarn install

# 3. Buat file konfigurasi .env
cp .env.example .env

# 4. Jalankan development server
npm run dev
