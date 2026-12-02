<div align="center">

<a href="http://pblsmekensa.pages.dev/" target="_blank"><img src="https://storage.letterto.site/assets/logostm.svg" width="120" align="middle" alt="Logo Stm" /></a>

# PBL Smekensa

**Sistem ticketing & scan tiket untuk acara PBL SMKN 1 Blitar**

[Website](https://pblsmekensa.pages.dev) · [Laporkan Masalah](https://github.com/pblsmekensa/.github/issues)

</div>

---

## Tentang

PBL Smekensa adalah sistem ticketing untuk acara PBL SMKN 1 Blitar. Setiap
tiket memiliki QR code unik yang dipindai panitia di pintu masuk, dengan
dashboard realtime untuk memantau jumlah pengunjung yang sudah masuk.

## Fitur Utama

- 🎫 Tiket dengan ID unik dan QR code
- 📷 Scanner cepat lewat aplikasi mobile (Android & iOS)
- ⚡ Dashboard realtime (WebSocket) untuk statistik scan
- 🔒 Sistem izin perangkat: scanner hanya bisa dipakai perangkat yang disetujui admin
- 🚫 Anti double-scan, tiket yang sudah dipindai langsung ditandai

## Repositori

| Repo | Deskripsi | Teknologi |
|------|-----------|-----------|
| [`PBLFrontend`](https://github.com/pblsmekensa/PBLFrontend) | Website & dashboard | SvelteKit, Cloudflare Pages |
| [`PBLBackend`](https://github.com/pblsmekensa/PBLBackend) | REST API & WebSocket | NestJS, PostgreSQL, Redis, Drizzle |
| [`PBLScanner`](https://github.com/pblsmekensa/PBLScanner) | Aplikasi scanner | React Native,  Expo |
| [`TICM`](https://github.com/pblsmekensa/TicketCreatorMachine) | Mesin Pembuat Tiket | SvelteKit, Cloudflare Pages |

## Arsitektur Singkat

```
Aplikasi Scanner ──▶ Backend (NestJS) ──▶ PostgreSQL / Redis
                          │
                          └──▶ WebSocket ──▶ Dashboard Web
```

## Kontribusi

Ingin membantu atau punya saran? Buka [Issue](https://github.com/pblsmekensa/.github/issues)
atau kirim Pull Request.
