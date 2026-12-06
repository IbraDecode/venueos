# VenueOS — Roadmap berbasis bukti

Waktu kalender masih terbuka; tahap ditentukan oleh exit gate, bukan tanggal aspiratif.

| Tahap | Pekerjaan | Exit gate |
|---|---|---|
| 0. Validasi | 15 wawancara, 30 akun bersumber, vendor demo, pain ranking | Problem + buyer + budget path terkonfirmasi oleh akun independen |
| 1. PoC | Single local authority, import satu provider, two-scanner tests, durable sync | Failure tests lulus; batas offline terdokumentasi |
| 2. Alpha cloud | tenant/event/config, RBAC, credential, audit, import/report | Tenant isolation dan acceptance tests lulus |
| 3. Edge alpha | local validator, local database, status/freshness, sync/reconcile | Restart/partition/replay/storage recovery lulus |
| 4. Rehearsal | perangkat target, training, manual fallback, runbook | Operator dapat menangani failure drill |
| 5. Pilot | satu event terbatas dengan partner | Tidak ada silent loss; metrik dan review disetujui |
| 6. Commercial | pricing, contract, support rota, onboarding | Event berulang berbayar dan gross margin terukur |
| 7. Expansion | device adapters, accreditation/commerce hanya atas permintaan | Repeatable delivery dan demand nyata |

Jangan implementasikan marketplace, wallet, AI, RFID universal, turnstile automation, atau microservices sebelum keputusan pasar/teknis membenarkan.
