---
name: VenueOS Edge Review
description: Meninjau rancangan edge, admission, perangkat, dan sinkronisasi VenueOS untuk konsistensi, pemulihan, dan keselamatan operasional
---

# Alur tinjauan edge VenueOS

1. Tentukan authority untuk setiap keputusan dan batas konsistensinya.
2. Telusuri koneksi normal, WAN terputus, LAN terpartisi, edge restart, disk penuh/rusak, dan recovery.
3. Tinjau replay/duplikasi, idempotency, durable write, urutan event, clock drift, schema version, acknowledgement, dan konflik.
4. Nyatakan batas pencabutan tiket saat offline dan umur snapshot konfigurasi.
5. Tinjau autentikasi perangkat, rotasi/pencabutan kunci, tenant scoping, audit, dan minimisasi data.
6. Pastikan akses fisik dan evakuasi tidak bergantung pada VenueOS sebagai satu-satunya mekanisme keselamatan.
7. Usulkan tes runnable untuk setiap risiko nontrivial; jangan membuat klaim availability tanpa hasil uji.

Rujuk `docs/architecture/decisions.md`. Bedakan keputusan produksi dari asumsi PoC.
