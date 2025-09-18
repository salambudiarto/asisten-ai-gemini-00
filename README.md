# Asisten AI Gemini
[🌐 Demo / Show , Klik Ini Ya Guys ](https://ch-bt-01.arto.biz.id/)

Aplikasi web modern yang terintegrasi dengan Google Gemini AI untuk berbagai kebutuhan AI seperti chat teks, analisis gambar, dokumen PDF, dan file audio.

## Fitur Utama

- **Chat Teks**: Percakapan dengan AI untuk berbagai topik
- **Analisis Gambar**: Upload dan analisis gambar dengan AI
- **Analisis Dokumen**: Baca dan analisis file PDF
- **Analisis Audio**: Transkripsi dan analisis file audio
- **Multi-Model Fallback**: Otomatis beralih ke model lain jika quota habis

## Cara Memulai

Jika Anda melihat ini, kemungkinan Anda sudah melakukan langkah ini. Selamat!

```sh
# buat proyek baru di direktori saat ini
npx sv create

# buat proyek baru di folder my-app
npx sv create my-app
```

## Pengembangan

Setelah membuat proyek dan menginstal dependensi dengan `npm install` (atau `pnpm install` atau `yarn`), jalankan server pengembangan:

```sh
npm run dev

# atau jalankan server dan buka aplikasi di tab browser baru
npm run dev -- --open
```

## Build

Untuk membuat versi produksi aplikasi Anda:

```sh
npm run build
```

Anda dapat melihat pratinjau build produksi dengan `npm run preview`.

> Untuk deploy aplikasi Anda, mungkin perlu menginstal [adapter](https://svelte.dev/docs/kit/adapters) untuk lingkungan target Anda.

## Setup API Key

1. Kunjungi [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Buat API key baru
3. Masukkan API key di aplikasi
4. Mulai menggunakan berbagai fitur AI

## Catatan Penting

- Tier gratis memiliki quota terbatas
- Aplikasi akan otomatis mencoba model lain jika quota habis
- File maksimal 20MB untuk semua jenis upload
- API key disimpan di local storage browser Anda
