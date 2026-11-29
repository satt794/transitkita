# TransitKita — Frontend

Antarmuka mobile-first TransitKita untuk informasi KRL, Transjakarta, MRT dan LRT, perencanaan perjalanan, pencarian lokasi transportasi, estimasi tarif, dan pencatatan saldo manual.

[Live demo](https://transitkita-b9m4.vercel.app/) · [Backend API](https://transitkita-ebon.vercel.app/docs) · [CI](https://github.com/satt794/transitkita/actions)

Dokumentasi arsitektur, sumber data, batasan V1, dan status QA: [README utama](../README.md).

## Menjalankan frontend

Prasyarat: Node.js 22, npm, dan backend FastAPI aktif.

Dari direktori ini:

```bash
npm ci
npm run dev
```

Buka http://localhost:3000.

Untuk backend selain localhost, buat `.env.local`:

```dotenv
BACKEND_URL=http://localhost:8000
```

Nilai `BACKEND_URL` digunakan pada saat `next dev` atau `next build`. Next.js mem-proxy endpoint backend, sementara `/api/nearby` ditangani oleh route handler lokal.

## Struktur

| Direktori | Fungsi |
| --- | --- |
| `src/app` | App Router, dashboard, metadata, route handler lokasi |
| `src/components` | Modul UI per fitur |
| `src/hooks` | Hook data dan waktu |
| `src/lib` | Rute, data stasiun, tarif, waktu, validasi snapshot |
| `public` | Aset, halaman offline, service worker, snapshot MRT |
| `qa` | Regresi browser, integrasi GTFS dan pengumpulan jadwal MRT |

## Build dan QA

```bash
npm run build
npm audit --omit=dev --audit-level=moderate
npm install --no-save --package-lock=false @playwright/test
npx playwright install chromium
```

Jalankan `npm run start` di terminal lain bersama backend aktif, lalu:

```bash
npx playwright test qa/browser.spec.ts --workers=1
```

Pengujian data eksternal dan Lighthouse mengikuti [workflow CI](../.github/workflows/transitkita-browser.yml). Jangan gunakan data fixture sebagai data jadwal production.

## Deployment

Import repository ke Vercel dengan root directory `web`, framework Next.js, Node.js 22, install command `npm ci` dan build command `npm run build`. Set `BACKEND_URL` ke backend production yang sudah teruji sebelum melakukan build.

Periksa halaman utama, endpoint proxy `/api/health`, dan `/mrt-schedule.json`. Snapshot MRT V1 menampilkan jadwal pertama/terakhir dari 12 stasiun terverifikasi; Bundaran HI ditandai belum tersedia, tanpa jadwal buatan.

GPS memerlukan izin browser dan secure context (HTTPS atau localhost). Tombol Hapus lokasi membatalkan permintaan aktif dan membersihkan lokasi dari tampilan, bukan catatan pihak ketiga. Endpoint lokasi menolak POST browser lintas situs; proteksi ini bukan rate limiting terdistribusi.

Push ke `main` memicu deployment otomatis pada Vercel yang terhubung. Pada commit `a57268a`, 35 tes fungsional lulus dan performance Lighthouse 93/98/97; gate 96 pada setiap run masih belum lulus. Lihat README utama untuk status rilis.

 Pencatatan saldo tidak menggunakan NFC; data pencatatan tersimpan secara lokal pada browser.
