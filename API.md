# ASC Astronomy Space Community API

Base URL saat lokal: `http://localhost:3000`; setelah deploy: domain Vercel kamu.

## Autentikasi
Semua endpoint kecuali `GET /api/health` membutuhkan header:
`x-api-key: YOUR_ASC_API_KEY`

Untuk mengizinkan endpoint GET publik (APOD, ISS, news, events), atur `PUBLIC_READ_ONLY=true`. Endpoint `POST /api/register` adalah endpoint publik untuk formulir website, dengan validasi server dan honeypot anti-bot sederhana; tambahkan rate-limit dan CAPTCHA sebelum digunakan secara luas. **Jangan pernah menaruh ASC_API_KEY atau Supabase service-role key di JavaScript browser.**

## Endpoint
| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/api/health` | Status layanan |
| GET | `/api/apod` | NASA Astronomy Picture of the Day |
| GET | `/api/iss` | Posisi ISS saat ini |
| GET | `/api/news` | Feed berita NASA & ESA |
| GET | `/api/events` | Agenda komunitas dari Supabase |
| POST | `/api/register` | Pendaftaran anggota |

### Contoh
```bash
curl https://DOMAIN-KAMU/api/iss -H "x-api-key: YOUR_ASC_API_KEY"
```
```bash
curl -X POST https://DOMAIN-KAMU/api/register \
  -H "content-type: application/json" -H "x-api-key: YOUR_ASC_API_KEY" \
  -d '{"name":"Budi","age":17,"email":"budi@example.com","class":"11 IPA","hobby":"Astrofotografi","motivation":"Ingin belajar astronomi"}'
```

## Sumber data
- NASA APOD: https://api.nasa.gov/planetary/apod — API key NASA; `DEMO_KEY` hanya untuk uji coba dan memiliki batas penggunaan.
- ISS position: https://wheretheiss.at/w/developer — endpoint posisi satelit ISS (NORAD ID 25544).
- NASA RSS: https://www.nasa.gov/feed/ — berita NASA.
- ESA RSS: https://www.esa.int/rssfeed/Our_Activities/Space_Science — berita sains antariksa ESA.
- Supabase: https://supabase.com/docs — penyimpanan pendaftaran dan event.
- Vercel Functions: https://vercel.com/docs/functions — serverless API.

## Menjalankan
1. Import folder ini ke GitHub.
2. Buat project Supabase, jalankan `supabase/schema.sql` pada SQL Editor.
3. Isi Environment Variables Vercel dari `.env.example`.
4. Deploy ke Vercel. Pastikan `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `ASC_API_KEY`, dan `NASA_API_KEY` diisi.
5. Atur `PUBLIC_READ_ONLY=true` untuk akses baca publik. Untuk registrasi publik yang aman, tambahkan rate limit dan CAPTCHA sebelum membuka form ke publik.
