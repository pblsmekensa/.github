<p align="center">
  <a href="https://pblsmekensa.pages.dev/" target="_blank"><img src="https://storage.letterto.site/assets/logostm.svg?v=2" width="120" align="middle" alt="Logo Stm" /></a>
</p>

# PBL Smekensa
Sistem ticketing dan pemindaian tiket untuk acara PBL SMKN 1 Blitar. Organisasi ini berisi seluruh kode sumber yang menyusun sistem tersebut, dan terbuka untuk kontribusi.

[Website](https://pblsmekensa.pages.dev)

## Tentang
Setiap tiket memiliki QR code unik yang dipindai oleh panitia di pintu masuk. Hasil pemindaian disimpan di server dan ditampilkan secara realtime pada dashboard web untuk memantau jumlah pengunjung yang sudah masuk.

## Repositori

| Repo | Deskripsi | Teknologi |
|------|-----------|-----------|
| [PBLFrontend](https://github.com/pblsmekensa/PBLFrontend) | Website dan dashboard | SvelteKit, Cloudflare Pages |
| [PBLBackend](https://github.com/pblsmekensa/PBLBackend) | REST API dan WebSocket | NestJS, PostgreSQL, Drizzle |
| [PBLScanner](https://github.com/pblsmekensa/PBLScanner) | Aplikasi scanner Android | React Native, Expo |
| [TicketCreatorMachine](https://github.com/pblsmekensa/TicketCreatorMachine) | Mesin pembuat tiket | SvelteKit, Cloudflare Pages |
| [PBLScannerIOS](https://github.com/pblsmekensa/PBLScannerIOS) | PWA scanner iOS | NuxtJS, Cloudflare Pages |

## Arsitektur Singkat

```
Aplikasi Scanner ──▶ Backend (NestJS) ──▶ PostgreSQL
                          │
                          └──▶ WebSocket ──▶ Dashboard Web
```

## Kontribusi
Kontribusi dalam bentuk perbaikan bug, peningkatan fitur, maupun dokumentasi sangat diterima. Silakan pilih repositori yang ingin Anda kerjakan, lalu ikuti petunjuk persiapan lingkungan, cara menjalankan di lokal, dan alur Pull Request yang tertulis pada README di repositori tersebut.

Jika Anda menemukan bug atau memiliki saran, silakan buka Issue pada repositori yang bersangkutan.

## Kontak
Untuk pertanyaan atau akses tambahan, silakan hubungi melalui Telegram.

<a href="https://telegram.me/kcpix" target="_blank"><img src="https://storage.letterto.site/assets/telegram-svgrepo-com.svg" width="50" align="middle" alt="Telegram Logo" /></a>

## Thanks
Terima kasih telah ikut membantu berkontribusi dalam proyek ini, mari kita menjaga proyek tetap hidup dan mudah diakses oleh semua orang.
###### aing maung
