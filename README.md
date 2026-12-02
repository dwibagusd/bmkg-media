<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

## Proyek Website BMKG Media Center

Website BMKG Media Center adalah proyek web untuk mendukung layanan informasi media BMKG, terutama pengajuan wawancara. Pengunjung dapat melihat informasi cuaca dan peringatan dini, membaca siaran pers, serta mengajukan permohonan wawancara melalui portal. Aplikasi juga menyediakan halaman login untuk pengelolaan layanan.

Proyek ini dibuat dengan Python dan Flask, dengan antarmuka berbasis template HTML dan aset statis. Aplikasi dapat dilihat di [bmkg-media.vercel.app](https://bmkg-media.vercel.app/) dan kode sumbernya tersedia di [GitHub](https://github.com/dwibagusd/bmkg-media).

This contains everything you need to run your app locally.
https://ai.studio/apps/e60782ae-43f2-4f42-84bd-e0f6013b0583

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`
