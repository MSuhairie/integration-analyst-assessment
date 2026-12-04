# Test Integration Analyst - PT. XYZ

Jawaban test Integration Analyst untuk aplikasi pinjaman online PT. XYZ.

## Isi Repository

| File | Keterangan |
|------|------------|
| `Jawaban Technical Assessment - Integration Analyst.pdf` | Jawaban soal 1 (deskripsi diagram) dan soal 2 (spesifikasi API) |
| `loan-application-api.yaml` | Spesifikasi API dalam format OpenAPI 3.1 |

## Soal 1: Deskripsi Diagram

Diagram menggambarkan arsitektur backend aplikasi pinjaman online berbasis SOA / microservices:
mobile app terhubung ke beberapa microservice Spring Boot, yang berintegrasi dengan Core Banking System lewat API.
Proses di belakang layar ditangani Service Worker, kontrak API memakai OpenAPI 3.1,
deployment otomatis lewat Jenkins, dan log dipantau lewat Kibana.

Penjelasan lengkap ada di file PDF jawaban.

## Soal 2: Spesifikasi API Pengajuan Pinjaman

Fitur yang dirancang: **pengajuan pinjaman online**.

### Endpoint

| Method | Endpoint | Fungsi |
|--------|----------|--------|
| POST | `/loans/simulations` | Simulasi cicilan |
| POST | `/loans/applications` | Ajukan pinjaman |
| GET | `/loans/applications` | Daftar pengajuan milik user |
| GET | `/loans/applications/{id}` | Cek status pengajuan |
| POST | `/loans/applications/{id}/cancel` | Batalkan pengajuan (hanya saat `UNDER_REVIEW`) |

Ada juga webhook `applicationStatusChanged` untuk notifikasi perubahan status.

### Poin desain

- **Autentikasi:** Bearer token (JWT).
- **Idempotency:** header `X-Idempotency-Key` pada pengajuan untuk mencegah pengajuan ganda.
- **Proses asinkron:** pengajuan berstatus `UNDER_REVIEW`, scoring berjalan di background, hasil dikabarkan lewat notifikasi atau webhook.
- **Status:** `UNDER_REVIEW` -> `APPROVED` / `REJECTED` -> `DISBURSED`, atau `CANCELLED`.
- **Error seragam:** `code`, `message`, dan `correlationId` untuk penelusuran log di Kibana.
- **Webhook aman:** tanda tangan HMAC-SHA256 di header `X-Signature`, retry dengan exponential backoff, dan deduplikasi lewat `eventId`.
- **Bunga:** flat 1,5% per bulan. Contoh Rp5.000.000 selama 6 bulan = 833.333 (pokok) + 75.000 (bunga) = **Rp908.333** per bulan.

### Asumsi

- Nama service (Auth, Loan, Payment) adalah asumsi, karena diagram tidak memberi label.
- "Service Worker" dibaca sebagai background worker di sisi backend untuk proses asinkron.
- Nominal dalam Rupiah (integer), waktu memakai format ISO 8601.

## Cara Melihat Spesifikasi API

1. Buka [editor.swagger.io](https://editor.swagger.io).
2. Tempel isi file `loan-application-api.yaml` ke editor di sebelah kiri.
3. Dokumentasi interaktif akan tampil di sebelah kanan.

Catatan: tombol *Try it out* tidak akan mendapat response, karena `api.xyz.co.id` hanyalah alamat contoh.
Repository ini berisi rancangan spesifikasi, bukan implementasi API.
