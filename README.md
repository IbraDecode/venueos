# VenueOS

VenueOS adalah konsep platform B2B untuk menghubungkan ticketing, admission, dan operasi lapangan event melalui cloud dan edge.

## Fokus awal

- Pelanggan sasaran: promotor konser dan penyelenggara event berulang
- Produk awal: konfigurasi event, integrasi/import tiket, admission multi-gate, edge offline, dan rekonsiliasi
- Arah arsitektur: cloud-managed, edge-capable; modular monolith sebelum layanan dipisah
- Prinsip: reliabilitas terukur, integrasi terbuka, privasi, dan auditabilitas

## Status

Repositori ini memuat rancangan awal. Belum ada wawancara pelanggan, pilot, sertifikasi, SLA, atau kemampuan produksi yang tervalidasi. Perlakukan angka dan rencana sebagai hipotesis sampai ada bukti.

## Struktur

- `docs/company/`: strategi dan model operasi
- `docs/research/`: riset kompetitor, prospek, metode discovery
- `docs/product/`: PRD, arah produk, dan redline UI
- `docs/architecture/`: keputusan dan rancangan teknis
- `docs/business/`, `docs/go-to-market/`: model bisnis dan penjualan
- `docs/security/`: threat model awal
- `docs/roadmap.md`, `docs/execution-backlog.md`: tahap dan pekerjaan
- `.opencode/skills/`: alur kerja khusus VenueOS untuk OpenCode
- `.opencode/agents/`: peran riset/review hanya-baca
- `.opencode/commands/`: perintah status proyek
- `opencode.jsonc`: MCP project-local

## OpenCode

Jalankan OpenCode dari root repo. MCP remote yang memerlukan OAuth diselesaikan lewat `/mcps`. MCP lokal Playwright dapat mengunduh dependensi saat pertama dijalankan.

## Keamanan

Jangan commit kredensial, token, data pengunjung, transkrip wawancara teridentifikasi, atau konfigurasi pelanggan. Gunakan data sintetis untuk demo dan tes.

## Lisensi

Belum ditetapkan. Jangan menganggap kode atau dokumen repo boleh digunakan ulang sampai lisensi dipilih.
