# CuliTrack

Prototipe aplikasi web untuk menilai praktik siswa Tata Boga. Dibuat untuk presentasi seorang guru dan belum dipakai di kelas.

**Demo:** https://culitrack.vercel.app

## Fitur

- Login dengan dua peran: admin dan guru
- Panel admin untuk guru, murid, kelas, mata pelajaran, dan materi praktik
- Form penilaian per murid dengan empat skor, catatan, dan foto hasil
- Nilai akhir otomatis: persiapan 15%, proses 35%, hasil 30%, sikap 20%
- Riwayat penilaian dan unduhan Excel

## Teknologi

Next.js, React, TypeScript, Tailwind CSS, Supabase

## Menjalankan

Butuh Node.js dan proyek Supabase. Isi `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, dan `SUPABASE_SERVICE_ROLE_KEY` di `.env.local`, lalu:

```bash
npm install
npm run dev
```

Kebutuhan produk dan model data ada di [prd.md](prd.md).
