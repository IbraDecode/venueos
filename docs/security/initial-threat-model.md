# VenueOS — Threat model awal

Status: draft; bukan security assessment.

| Ancaman | Dampak | Kontrol/tes minimum |
|---|---|---|
| QR palsu/replay | Admission salah | Signature, scope/expiry, local single authority, duplicate concurrency test |
| Revocation stale offline | Credential dicabut masih diterima | Snapshot age, policy cutoff, restricted state, stale revoke test |
| Dua edge terpisah | Double accept | Single authority/fencing atau deny/manual; partition test |
| Device spoof/curian | Akses gate tanpa izin | Per-device identity, revoke, assignment scope, lost-device drill |
| Tenant IDOR | Kebocoran organisasi | Server-side authz, isolation tests per API/export |
| Log mengandung PII/token | Kebocoran/retensi berlebih | Opaque IDs, redaction tests, retention |
| Sinkronisasi replay/ACK hilang | Double counts/data loss | Outbox/inbox idempotency, retry test |
| Disk penuh/edge mati | Admission tak tersedia | Health alarm, durable commit, stop/manual fallback, restore drill |
| Insider role misuse | Perubahan akses tak sah | Least privilege, MFA admin, audit role/policy change |
| Supply-chain/runtime update | Edge compromise | Pin dan verifikasi artifact, rollback, signed update sebelum deployment |

Prioritas sebelum pilot: validasi alur data, tenant isolation, device identity, key lifecycle, backup restore, incident response, data retention, review kontrak dan kewajiban PDP/PSE bersama profesional. Jangan mengumpulkan data biometrik.
