# ASC — Astronomy Space Community

Website komunitas astronomi dengan tampilan responsif, NASA APOD, ISS tracker, feed NASA/ESA, agenda, pendaftaran anggota, dan REST API Vercel.

## Deploy ke Vercel
- Push folder ke GitHub lalu pilih **Add New → Project** di Vercel.
- Framework preset: Other; Build command dikosongkan; Output directory: `.`.
- Tambahkan environment variables berdasarkan `.env.example`.
- Di Supabase SQL Editor jalankan `supabase/schema.sql`.
- Deploy. Setiap perubahan environment variable perlu redeploy.

## Catatan penting keamanan
- `SUPABASE_SERVICE_ROLE_KEY` hanya boleh berada di Environment Variables server Vercel.
- Jangan pernah memasukkan API key rahasia ke `app.js`, HTML, atau repository.
- Endpoint pendaftaran form bersifat publik dengan validasi server dan honeypot sederhana; tambahkan rate limiting dan CAPTCHA sebelum dipakai publik berskala besar. Jangan kirim secret admin ke browser.
- Gunakan `PUBLIC_READ_ONLY=true` hanya untuk endpoint GET yang memang aman dipublikasikan.
- Tambahkan rate limiting, CAPTCHA, kebijakan privasi, dan verifikasi email sebelum menerima pendaftaran publik skala besar.

## Lokal
Install Node.js dan Vercel CLI (`npm i -g vercel`), salin `.env.example` menjadi `.env`, isi variabel, lalu jalankan `vercel dev`.
