# sc-ray-builder — repo publik pembangun (jangan taruh kode di sini)

Repo ini **publik** dan **hanya** berisi satu workflow. Tujuannya satu: memakai runner
GitHub Actions yang **gratis tanpa batas** untuk repo publik, sambil tetap menjaga kode
aplikasi di repo **privat**.

```
repo privat rayfc786/sc-ray-v2  --dispatch-->  repo ini  --checkout privat-->  build
      --> hasil (APK / MSI / EXE) diunggah ke repo privat (GitHub Release "apk-latest")
      --> aplikasi/pengguna mengunduh lewat gateway sc-ray-v2 (/api/rilis/apk/download)
```

## Yang tidak boleh ada di repo ini

- kode sumber aplikasi
- kunci, token, atau `.env`
- artifact hasil build
- pemicu `pull_request` / `pull_request_target`

## Secrets yang diperlukan

| Nama | Guna |
|---|---|
| `SUMBER_TOKEN` | PAT fine-grained, **hanya** repo privat, izin Contents: Read |
| `KIRIM_TOKEN` | PAT untuk mengunggah hasil build + menghapus cache botol |
| `CLOUDFLARE_ACCOUNT_ID` | dikirim ke runner untuk keperluan deploy opsional |
| `CLOUDFLARE_API_TOKEN` | idem |
| `FC_PASS` | kunci induk (dipakai `VITE_FC_PASS` saat build) |
| `SC_OCR_API_KEY` | kunci API sc-ray-ocr |
| `CLASPRC_JSON` | kredensial clasp (bila repo privat perlu push GAS) |

Nilai tidak pernah ditulis di repo ini. Semuanya masuk ke **botol** (`botol.tgz`) di
`$RUNNER_TEMP`, dibuka hanya selama job berjalan, lalu dihapus (dan cache-nya dihapus
oleh job terakhir).

## Cara memicu

- Otomatis: push ke repo privat → `trigger.yml` di repo privat mengirim `repository_dispatch`.
- Manual: tab **Actions** → *Tauri 2 Builder* → **Run workflow**.
- Menjaga jadwal tetap aktif: `schedule` mingguan dengan job "heartbeat" (tidak membangun apa pun).

Dokumentasi lengkap: `sc-ray-core/docs/BUILD-TAURI2.md`.
