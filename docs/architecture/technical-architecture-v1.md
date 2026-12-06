# VenueOS — Arsitektur Teknis v1

**Status:** rancangan awal; belum dibuktikan melalui PoC, load, security, atau pilot. Lihat `decisions.md` dan `docs/product/prd-v1.md`.

## Bentuk sistem

- Cloud modular monolith sebagai control plane: organisasi, event, credential issuance/import, policy, device registry, audit, reporting.
- Edge runtime independen sebagai execution plane hanya untuk operasi admission yang disiapkan dan diizinkan.
- Scanner Android berbicara dengan satu local authority melalui LAN; tidak memanggil cloud untuk keputusan offline.
- PostgreSQL cloud dan SQLite PoC edge. Jangan tambahkan broker terdistribusi sampai pola beban/operasi mengharuskan.
- REST/OpenAPI untuk API; event outbox/inbox untuk sinkronisasi durable.

## Authority matrix

| Data/aksi | Authority |
|---|---|
| Org, event config, issue/revoke | Cloud; versi policy ditandatangani/dipublikasikan |
| Offline credential snapshot | Edge cache; freshness dan scope eksplisit |
| Keputusan scan dalam event offline | Satu local authority untuk scope yang ditentukan |
| Admission event | Edge membuat append-only logical record; cloud ingest/deduplicate dan rekonsiliasi |
| Payment status | PSP berizin atau provider ticketing; VenueOS tidak menganggap POS offline sebagai payment confirmed |
| Device health | Device/edge telemetry; cloud menyimpan observasi berstempel waktu |

Tidak ada multi-writer global saat partition. Dua edge node yang terisolasi tidak dapat menjamin single-use global tanpa protokol koordinasi. Failover authority membutuhkan fencing/lease yang dapat dibuktikan; jika belum ada, stop/restricted/manual mode.

## Sync envelope minimum

`event_id`, `tenant_id`, `event_id`, `edge_id`, `device_id`, `local_sequence`, `schema_version`, `policy_version`, `occurred_at_device`, `received_at_cloud`, `credential_ref`, `gate_id`, `decision`, `reason_code`, `correlation_id`.

Tulis admission decision dan outbox dalam satu transaksi lokal. Cloud simpan inbox dedupe key unik `(tenant_id, event_id)` atau ekuivalen. Jangan hapus outbox sampai ACK persisten. Simpan waktu perangkat dan waktu penerimaan terpisah; jangan urutkan hanya berdasarkan wall clock.

## Revocation dan expiry

Offline berarti edge tak mengetahui revocation terbaru. Policy harus menentukan maximum snapshot age, pre-event synchronization, deny/review behavior saat stale, dan rekonsiliasi setelah kembali online. Tanda tangan membuktikan issuer, bukan unpaid/revoked/unused state.

## Keamanan minimum

- Auth manusia dan perangkat terpisah; device identity dapat dicabut.
- Tenant authorization server-side pada setiap request.
- TLS; keys/secrets tidak dalam repo/log; rotation dan revocation dirancang.
- QR tidak membawa PII; log berisi ID opaque.
- Audit perubahan policy, key, role, dan keputusan admission.
- Backup/restore, dependency review, threat model sebelum pilot.

## Proof of concept berurutan

1. Satu authority lokal, dua scanner, duplicate same credential secara concurrent.
2. Putus WAN; validasi credential cached dan durable log.
3. Kill/restart edge setelah commit sebelum ACK; cek no loss/no duplicate.
4. Simulasikan stale revoke dan config version; cek restricted policy.
5. Putus LAN/scanner dari authority; cek UI unavailable dan manual procedure.
6. Sync replay/ACK loss; cloud dedupe dan reconcile count.
7. Disk full/SQLite corruption; alarm dan safe stop.

Jangan mulai HA cluster, NATS, Kubernetes, POS, atau turnstile real sebelum PoC dan kebutuhan pelanggan.
