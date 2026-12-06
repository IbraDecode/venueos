# Keputusan arsitektur awal

Status: hipotesis teknis, belum dibuktikan melalui proof of concept.

| ID | Keputusan sementara | Alasan | Pemicu tinjau ulang |
| --- | --- | --- | --- |
| ADR-001 | Modular monolith cloud | Tim awal kecil; kurangi operasi terdistribusi | Deployment atau kepemilikan menjadi hambatan nyata |
| ADR-002 | Cloud-managed, edge-capable | Admission lokal mungkin diperlukan saat WAN gagal | Discovery menunjukkan kebutuhan offline bernilai rendah |
| ADR-003 | PostgreSQL cloud | Transaksi relasional dan batas tenant | Beban terukur membuktikan kebutuhan lain |
| ADR-004 | SQLite untuk PoC edge | Operasi lokal sederhana | Multi-writer, throughput, atau HA menuntut DB lain |
| ADR-005 | REST + OpenAPI | Kontrak integrasi eksplisit | Kebutuhan protokol lain tervalidasi |

## Batasan wajib untuk desain offline

Signature valid tidak membuktikan tiket belum dipakai atau belum dicabut. Banyak scanner terisolasi tidak dapat menjamin pencegahan duplikasi global tanpa koordinasi. Definisikan authority lokal, freshness konfigurasi, kebijakan revocation, durable log, idempotency, rekonsiliasi, serta prosedur fallback sebelum klaim offline dibuat.
