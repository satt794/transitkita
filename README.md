<div align="center">
  <img src="web/public/transitkita.svg" alt="Logo TransitKita" width="88" />
  <h1>TransitKita</h1>
  <p><strong>Perjalanan Jabodetabek, lebih mudah dipahami.</strong></p>
  <p>Platform informasi transportasi publik dan perencanaan perjalanan untuk komuter serta pengguna yang belum familiar dengan jaringan transportasi Jabodetabek.</p>
  <p>
    <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-171717?logo=nextdotjs" />
    <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" />
    <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi&logoColor=white" />
    <img alt="Release" src="https://img.shields.io/badge/Release-V1%20candidate-64748b" />
  </p>
  <p><a href="https://transitkita-b9m4.vercel.app/"><strong>Live demo</strong></a> · <a href="https://transitkita-ebon.vercel.app/docs">API documentation</a> · <a href="https://github.com/satt794/transitkita/actions">CI results</a></p>
  <p><a href="#fitur-utama">Fitur</a> · <a href="#arsitektur">Arsitektur</a> · <a href="#menjalankan-secara-lokal">Instalasi</a> · <a href="#dokumentasi-api">API</a> · <a href="#pengujian-dan-status-rilis">Quality assurance</a> · <a href="#deployment">Deployment</a> · <a href="#material-ai-assistance">AI disclosure</a></p>
</div>

---

## Tentang TransitKita

Memahami transportasi umum di Jabodetabek bukan hanya soal mengetahui jadwal kereta. Pengguna juga perlu mengenali nama stasiun, arah perjalanan, pilihan moda, titik perpindahan, perkiraan biaya, serta lokasi halte atau tempat penjemputan setelah tiba.

TransitKita dikembangkan untuk menyatukan informasi tersebut dalam satu antarmuka yang sederhana. Fokus utamanya adalah membantu pengguna baru, pendatang, mahasiswa, dan komuter mengambil keputusan perjalanan dengan lebih percaya diri tanpa harus membuka banyak layanan sekaligus.

**Tujuan produk:**
- Mempermudah pencarian perjalanan dengan KRL, MRT, LRT, dan informasi bus Transjakarta.
- Menyediakan informasi yang berguna sebelum, selama, dan setelah perjalanan.
- Menampilkan asal data, estimasi, dan keterbatasan secara transparan; tidak mengklaim jadwal atau tarif yang belum terverifikasi.
- Mengutamakan pengalaman mobile-first, aksesibilitas, dan ketahanan saat sumber eksternal tidak tersedia.

TransitKita adalah proyek independen, bukan aplikasi resmi operator transportasi.

## Fitur utama

| Modul | Kemampuan |
| --- | --- |
| Perencana perjalanan | Pencarian stasiun asal/tujuan, saran nama stasiun, rute KRL, rekomendasi antarmoda kereta dan panduan transit. |
| KRL Commuter Line | Papan keberangkatan, jadwal, detail pemberhentian, dan estimasi berdasarkan data penyedia; snapshot lokal sebagai cadangan. |
| Transjakarta | Direktori rute, pencarian halte, pencarian bus langsung dan alternatif perpindahan berdasarkan topologi GTFS. |
| MRT Jakarta | Panduan operasi serta jadwal Ratangga pertama dan terakhir dari snapshot operator; 12 stasiun terverifikasi dan Bundaran HI ditandai belum tersedia. |
| LRT Jabodebek | Jadwal dari sumber operator, pilihan stasiun dan informasi tarif. |
| Transportasi sekitar | GPS atau koordinat manual, pencarian stasiun/halte/patokan dalam radius 500 meter, peta lokasi, tautan navigasi, pembatalan pencarian dan penghapusan lokasi dari tampilan. |
| Tarif & saldo | Estimasi biaya, pencatatan saldo awal, perjalanan, top up, koreksi, dan kalkulator pulang-pergi. Tidak membaca kartu melalui NFC. |
| Pengalaman pengguna | Jam WIB dengan detik, indikator pola jam sibuk, preferensi tema, riwayat perjalanan lokal, dan dukungan halaman offline. |

## Arsitektur

TransitKita menggunakan monorepo dengan frontend dan backend yang dapat dikembangkan serta dideploy secara terpisah. Next.js menangani antarmuka, proxy API, dan pencarian lokasi; FastAPI menyediakan normalisasi jadwal dan layanan transportasi.

```mermaid
flowchart TD
    U["Pengguna · Browser"] --> W["Next.js · App Router"]
    W --> P["Proxy /api/*"]
    P --> B["FastAPI · REST API"]
    W --> N["POST /api/nearby"]
    N --> O["OpenStreetMap / Overpass"]
    W --> M["Snapshot MRT · JSON"]
    W --> L["Penyimpanan lokal browser"]
    B --> S["Layanan jadwal & cache"]
    S --> K["KAI Commuter / Comuline"]
    S --> F["Snapshot jadwal KRL"]
    B --> G["Topologi GTFS Transjakarta"]
    B --> R["Sumber jadwal LRT Jabodebek"]
```

### Stack teknologi

| Lapisan | Teknologi |
| --- | --- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript 5 |
| Antarmuka | CSS dan CSS Modules, komponen responsif, tema terang/gelap |
| Backend | Python 3.12, FastAPI, Pydantic v2, HTTPX, Uvicorn |
| Data | JSON snapshot, GTFS, OpenStreetMap / Overpass, cache dengan TTL |
| Pengujian | Pytest, Playwright, Lighthouse, npm audit, pip-audit |
| Infrastruktur | GitHub Actions, Vercel (dua project terpisah) |

### Struktur repository

```text
transitkita/
├── .github/workflows/       # CI, QA, verifikasi GTFS dan aset
├── backend/
│   ├── api/index.py       # Entry point Vercel
│   ├── app/
│   │   ├── main.py        # REST API
│   │   ├── config.py      # Konfigurasi environment
│   │   ├── cache.py       # Cache penyedia data
│   │   ├── scrapers/      # Penyedia jadwal KRL
│   │   └── services/      # Logika layanan transportasi
│   ├── data/
│   │   ├── snapshot/      # Data cadangan KRL
│   │   └── transjakarta-topology.json
│   ├── gtfs_topology.py   # Pemrosesan topologi GTFS
│   ├── lrt_schedule.py    # Integrasi jadwal LRT
│   ├── tests/
│   ├── requirements.txt
│   └── vercel.json
├── web/
│   ├── public/           # Aset, service worker, snapshot MRT
│   ├── qa/               # Browser regression dan data integration
│   ├── src/
│   │   ├── app/          # Dashboard, API lokasi, layout
│   │   ├── components/   # Modul UI
│   │   ├── hooks/        # Data fetching dan jam
│   │   └── lib/          # Jaringan, tarif, waktu, validasi data
│   ├── next.config.ts
│   ├── package-lock.json
│   └── package.json
└── README.md
```

## Menjalankan secara lokal

### Prasyarat

Gunakan **Node.js 22**, npm, **Python 3.12**, dan Git agar lingkungan sesuai dengan pengujian CI. Jika repository masih dibatasi, gunakan akun GitHub yang telah diberi akses.

```bash
git clone https://github.com/satt794/transitkita.git
cd transitkita
```

### 1. Backend

Jalankan di terminal pertama (macOS/Linux):

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

Pada Windows, aktivasi virtual environment menggunakan `.venv\Scripts\activate` sesuai shell.

- Health check: [localhost:8000/api/health](http://localhost:8000/api/health)
- OpenAPI / Swagger: [localhost:8000/docs](http://localhost:8000/docs)

### 2. Frontend

Buka terminal kedua dari root repository:

```bash
cd web
npm ci
npm run dev
```

Buka [localhost:3000](http://localhost:3000). Secara default, frontend meneruskan permintaan API ke backend lokal pada port 8000.

### Konfigurasi environment

| Variabel | Lokasi | Keterangan |
| --- | --- | --- |
| `BACKEND_URL` | Frontend | URL backend; default `http://localhost:8000`. Dibaca saat build/dev. |
| `PROVIDERS` | Backend | Urutan penyedia jadwal KRL; default `kci,comuline,snapshot`. |
| `KCI_API_TOKEN` | Backend | Token resmi opsional. Jangan disimpan di repository. |
| `KCI_API_BASE`, `COMULINE_API_BASE` | Backend | Alamat sumber data sesuai konfigurasi. |
| `SNAPSHOT_DIR` | Backend | Direktori snapshot KRL; default `data/snapshot`. |
| `TRANSITKITA_GTFS_PATH` | Backend | Override lokasi topologi GTFS. |
| `CORS_ORIGINS` | Backend | Daftar origin yang diizinkan, dipisahkan koma; batasi sesuai deployment. |
| `HTTP_TIMEOUT`, `SCHEDULE_TTL`, `STATION_TTL`, `ROUTE_TTL` | Backend | Pengaturan timeout dan cache, dalam detik. |

Untuk frontend, buat `web/.env.local` bila perlu. Backend membaca environment proses; contoh konfigurasi tersedia di [backend/.env.example](backend/.env.example). Jangan commit token atau file environment berisi rahasia.

## Dokumentasi API

Endpoint backend berikut dapat diuji melalui Swagger. Semua endpoint dalam tabel menggunakan metode GET, kecuali pencarian sekitar.

| Endpoint | Fungsi |
| --- | --- |
| `/api/health` | Status server dan penyedia jadwal. |
| `/api/stations` | Direktori stasiun KRL. |
| `/api/stations/{station_id}/departures` | Keberangkatan berikutnya pada stasiun. |
| `/api/stations/{station_id}/timetable` | Jadwal stasiun. |
| `/api/trains/{train_id}/route` | Urutan pemberhentian kereta. |
| `/api/trips?from=BKS&to=JNG` | Pencarian perjalanan KRL langsung. |
| `/api/transjakarta/routes` | Direktori layanan bus. |
| `/api/stations/{station_id}/transjakarta` | Informasi integrasi halte dan transfer. |
| `/api/gtfs/stops?q=halte` | Pencarian halte pada dataset GTFS. |
| `/api/gtfs/direct?origin=...&destination=...` | Alternatif bus langsung menggunakan ID halte. |
| `/api/gtfs/transfer?origin=...&destination=...` | Alternatif perpindahan bus. |
| `/api/lrt/schedule` | Jadwal LRT berdasarkan sumber operator. |
| `POST /api/nearby` | Endpoint Next.js: menerima JSON `lat` dan `lon` untuk pencarian radius 500 m. |

Contoh pemeriksaan integrasi:

```bash
curl -fsS http://localhost:8000/api/health
curl -fsS 'http://localhost:8000/api/gtfs/stops?q=halte'
curl -fsS http://localhost:3000/api/health
```

## Sumber data dan ketahanan layanan

| Sumber | Penggunaan |
| --- | --- |
| [KAI Commuter](https://commuterline.id/) / [Comuline](https://comuline.com/) | Jadwal KRL melalui provider yang dikonfigurasi; fallback snapshot lokal. |
| [GTFS Transjakarta](https://gtfs.transjakarta.co.id/files/file_gtfs.zip) | Topologi halte, perjalanan langsung, dan perpindahan bus. |
| [MRT Jakarta](https://jakartamrt.co.id/) | Jadwal pertama/terakhir yang dipublikasikan pada halaman stasiun. |
| [LRT Jabodebek](https://lrtjabodebek.kai.id/jadwal-keberangkatan) | Jadwal keberangkatan dari operator. |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) | Peta dasar, titik transportasi, dan patokan melalui Overpass. |

Snapshot MRT tersimpan di [web/public/mrt-schedule.json](web/public/mrt-schedule.json), mencakup 13 identitas stasiun: 12 dengan jadwal sumber resmi dan satu dengan status `unavailable`. Snapshot bukan feed posisi kereta atau jadwal setiap keberangkatan.

Untuk menyegarkan topologi GTFS:

```bash
curl -fL https://gtfs.transjakarta.co.id/files/file_gtfs.zip -o /tmp/gtfs.zip
python backend/gtfs_topology.py /tmp/gtfs.zip backend/data/transjakarta-topology.json
```

Jalankan kembali validasi dataset dan tes integrasi sebelum menerbitkan snapshot baru. Cache dan snapshot memperbaiki ketahanan, tetapi tidak menjamin jadwal mutakhir ketika operator tidak dapat diakses.

## Pengujian dan status rilis

### Menjalankan pengujian

Backend, dari direktori `backend` dengan virtual environment aktif:

```bash
python -m pip install pytest pip-audit
python -m pytest -q tests test_gtfs_topology.py
python -m pip check
python -m pip_audit -r requirements.txt --strict
```

Frontend, dari direktori `web`:

```bash
npm ci
npm run build
npm audit --omit=dev --audit-level=moderate
npm install --no-save --package-lock=false @playwright/test
npx playwright install chromium
```

Dengan backend dan production build berjalan pada port 8000 serta 3000 (jalankan `npm run start` di terminal terpisah):

```bash
npx playwright test qa/browser.spec.ts --workers=1
```

CI juga mencakup pengujian GTFS asli, sumber jadwal operator, validasi snapshot, dan tiga pengukuran Lighthouse dengan target minimal 96 pada setiap kategori dan setiap run. Lihat [workflow repository](.github/workflows/) untuk detail perintah dan environment yang dipakai.

### Status V1 — 29 November 2026

| Pemeriksaan | Hasil terakhir yang terdokumentasi |
| --- | --- |
| Backend dan integrasi API | [Lulus — a57268a](https://github.com/satt794/transitkita/actions/runs/46228473722) |
| Browser functional regression | 35/35 lulus — a57268a dan 9203497 |
| GTFS standalone | [Lulus — 04e8b31](https://github.com/satt794/transitkita/actions/runs/46228036057) |
| GTFS browser dan sumber rail | Lulus — a57268a |
| MRT snapshot | 12 dari 13 stasiun memiliki jadwal sumber resmi; Bundaran HI belum tersedia |
| Audit dependency | npm audit production: 0 temuan pada pengujian a57268a; audit backend lulus di workflow browser |
| Lighthouse performance | 70 / 97 / 97 pada 9203497; median 97; gate setiap run belum lulus |
| Lighthouse accessibility | 96 / 96 / 96 |
| Lighthouse best practices dan SEO | 100 / 100 / 100 masing-masing |
| Production deployment | Frontend dan backend READY pada a57268a |

Hasil [Browser QA terbaru](https://github.com/satt794/transitkita/actions/runs/46229010855) pada commit dokumentasi `9203497` menunjukkan seluruh 35 tes fungsional lulus, tetapi workflow secara keseluruhan gagal karena performance run pertama (70) di bawah target 96. Pada `a57268a`, [hasil sebelumnya](https://github.com/satt794/transitkita/actions/runs/46228473638) adalah 93/98/97. Pengukuran CI ini bukan pengujian perangkat fisik dan bukan jaminan performa setiap koneksi pengguna. Variasi hasil cold start menunjukkan performa belum konsisten; jangan menganggap satu kenaikan skor sebagai bukti perbaikan kausal.

**Production:** [Frontend](https://transitkita-b9m4.vercel.app/) · [Backend health](https://transitkita-ebon.vercel.app/api/health).

## Deployment

Deploy monorepo sebagai **dua project Vercel terpisah** dari branch `main`.

| Pengaturan | Backend | Frontend |
| --- | --- | --- |
| Project production | `transitkita` | `transitkita-b9m4` |
| Domain production | `transitkita-ebon.vercel.app` | `transitkita-b9m4.vercel.app` |
| Root directory | `backend` | `web` |
| Framework | FastAPI / Python | Next.js |
| Node.js | Tidak diperlukan untuk runtime Python | 22.x |
| Install/build | Deteksi otomatis sesuai konfigurasi Python | `npm ci` / `npm run build` |
| Environment | Token opsional dan konfigurasi backend | `BACKEND_URL=https://<domain-backend>` |

Urutan deployment:

1. Import repository GitHub ke project backend. Pastikan root directory benar dan periksa konfigurasi `backend/vercel.json`.
2. Deploy backend dan verifikasi `/api/health`, `/api/gtfs/stops?q=halte`, dan `/api/lrt/schedule`.
3. Import repository yang sama ke project frontend, dengan root `web`.
4. Atur `BACKEND_URL` menggunakan domain backend yang sudah aktif sebelum build frontend.
5. Verifikasi halaman utama, proxy `/api/health`, snapshot `/mrt-schedule.json`, dan fungsi utama melalui browser desktop/mobile.

Gunakan akses GitHub dan Vercel yang sah. Jangan menyimpan token di source code, mematikan proteksi keamanan tanpa alasan, atau menganggap deployment berstatus READY sebagai pengganti pengujian fungsi.

Push perubahan ke branch `main` memicu build otomatis pada project Vercel yang terhubung. Periksa status kedua deployment, health API dan hasil CI; perubahan kode tidak perlu diunggah manual. READY tidak berarti semua gate QA telah lulus.

## Batasan V1, privasi, dan keamanan

Security headers dasar ditambahkan pada revisi audit: anti-framing, nosniff, referrer policy, pembatasan izin kamera/mikrofon, GPS same-origin, CSP parsial (bukan CSP lengkap), dan no-store untuk API dinamis. Verifikasi perubahan ini pada deployment terbaru; bukan klaim hasil penetration test.

- Informasi jadwal adalah data terbit atau snapshot, bukan pelacakan posisi kendaraan. Peron, tarif, arah, dan waktu aktual harus dikonfirmasi pada operator.
- Peta sekitar bersifat geografis; diagram koridor dan saran perpindahan bukan navigasi lengkap seluruh jaringan bus–kereta.
- Jarak radius 500 meter menggunakan jarak garis lurus, bukan rute jalan kaki atau jaminan akses fisik.
- Indikator jam sibuk mengacu pada pola waktu, bukan pengukuran jumlah penumpang langsung.
- Lokasi hanya diminta saat pengguna mengaktifkan pencarian sekitar. Koordinat dikirim ke endpoint lokasi dan penyedia Overpass untuk pencarian titik; tile peta dimuat dari OpenStreetMap sesuai area lokasi. Tombol Hapus lokasi membatalkan permintaan dan membersihkan koordinat dari tampilan (bukan menghapus catatan pada layanan eksternal). POST browser lintas situs ditolak; ini bukan rate limiting terdistribusi.
- Pencatatan saldo dan riwayat perjalanan menggunakan penyimpanan lokal browser. Saldo merupakan catatan manual, bukan hasil pembacaan kartu elektronik.
- Ketika sumber resmi tidak tersedia, aplikasi menggunakan fallback yang sesuai atau menyatakan data belum tersedia. Jadwal Bundaran HI tidak diisi dengan perkiraan.
- Gate performa belum konsisten pada cold start; pengukuran ulang di lingkungan production masih diperlukan.

## Pengembangan selanjutnya

Prioritas setelah V1 adalah menjaga stabilitas performa cold start, memperbarui data transportasi secara terverifikasi, memperluas integrasi geografis antarmoda, dan memantau ketersediaan sumber operator. Perubahan fitur maupun dataset perlu disertai pengujian regresi dan dokumentasi.

## Kontribusi dan pemeliharaan

Buat branch terpisah untuk perubahan, gunakan commit yang deskriptif, dan sertakan hasil pengujian pada pull request. Untuk melaporkan bug, catat langkah reproduksi, perangkat/browser, hasil aktual, dan hasil yang diharapkan. Jangan sertakan koordinat pribadi, token, atau data sensitif pada laporan.

## Material AI assistance

TransitKita dikembangkan dengan bantuan alat AI sebagai pendamping proses pengembangan. AI tidak digunakan sebagai layanan inferensi pada aplikasi production; pencarian rute dan jadwal menggunakan logika program serta sumber data transportasi.

| Alat | Penggunaan yang diungkapkan |
| --- | --- |
| **ChatGPT (OpenAI)** | Brainstorming, perancangan UI/UX, pengembangan dan refactoring frontend/backend, integrasi API dan data, debugging, penambahan tes regresi, analisis hasil CI, audit teknis, bantuan deployment GitHub/Vercel, serta penyusunan dan revisi dokumentasi/proposal, termasuk penyelarasan proposal semifinal STACK 2026 dengan source code, deployment, dan hasil CI aktual. |
| Claude (Anthropic) | Menurut disclosure proposal tim: review repository, drafting proposal, bantuan pengembangan dan debugging. |
| Gemini (Google) | Menurut disclosure proposal tim: ideasi dan brainstorming. |

Perubahan yang dibantu AI dapat ditelusuri melalui commit GitHub, GitHub Actions dan deployment Vercel. Hasil pengujian hanya diklaim sesuai bukti yang tersedia; kelulusan CI tidak membuktikan seluruh data operator akurat atau seluruh perangkat telah diuji. Tim bertanggung jawab melakukan review manusia, memvalidasi kontribusi masing-masing anggota, memeriksa hak penggunaan data pihak ketiga, dan menyetujui materi sebelum submission. Disclosure ini tidak mengubah pembagian peran yang disepakati tim.

## Atribusi dan lisensi

TransitKita menggunakan informasi publik dari penyedia transportasi dan data peta OpenStreetMap. Logo dan merek operator tetap milik masing-masing pemegang hak. Penggunaan dan redistribusi data pihak ketiga mengikuti ketentuan penyedia masing-masing.

Repository ini belum menyertakan file lisensi sumber terbuka. Repository yang dapat dilihat publik tidak otomatis memberikan izin untuk memodifikasi atau meredistribusi source code. Hak data, merek, dan logo pihak ketiga tetap mengikuti ketentuan penyedia masing-masing. Sebelum mempublikasikan repository, tinjau riwayat Git untuk kredensial dan izin redistribusi aset/data.

---

<p align="center"><strong>TransitKita</strong> — Satu tempat untuk memahami perjalanan transportasi publik Jabodetabek.</p>
