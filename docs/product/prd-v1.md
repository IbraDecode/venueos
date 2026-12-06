# VenueOS Event Operations — PRD v1

**Status:** baseline hipotesis, belum divalidasi wawancara.  
**Pembeli sasaran:** promotor konser/EO berulang.  
**Produk:** admission/event-operations control plane yang dapat terhubung ke ticketing yang sudah dipakai.

## Outcome produk

Operator dapat mengkonfigurasi event/gate, memuat credential dari satu sumber tiket, mengoperasikan admission pada authority lokal yang diketahui, melihat status operasi dan sync, lalu merekonsiliasi hasil dengan bukti.

## Bukan tujuan v1

Marketplace konsumen, payment wallet, pemrosesan dana, POS penuh, RFID, turnstile universal, biometrik, staffing ERP, AI crowd prediction, multi-country tax, atau janji anti-fraud.

## Persona

Promoter/event admin, operations director, ticketing lead, gate supervisor/operator, technical lead, finance/auditor. Pengguna tidak selalu pembeli; permission discope per organization/event/gate.

## Requirements

| ID | Kebutuhan | Prioritas | Acceptance criteria |
|---|---|---|---|
| PR-001 | Organisasi dan event terpisah | P0 | User tenant A tak dapat baca/ubah tenant B; tes negatif API lulus |
| PR-002 | Konfigurasi event, gate, kategori akses | P0 | Perubahan punya version ID; scanner menunjukkan versi aktif |
| PR-003 | Impor tiket dari satu provider/CSV yang disetujui | P0 | Import idempotent; invalid row dilaporkan tanpa silent drop |
| PR-004 | Credential opaque, tanpa PII dalam QR | P0 | Credential signature diverifikasi; invalid/expired/wrong-event ditolak |
| PR-005 | Check-in unik pada validation authority yang ditetapkan | P0 | Transaksi serentak credential sama memberi maksimal satu accept pada node/authority test |
| PR-006 | Offline admission terbatas | P0* | Snapshot freshness, authority, revocation limitation, status offline, dan fallback terlihat; hanya aktif setelah PoC lulus |
| PR-007 | Durable event log + idempotent sync | P0 | Restart/retry tidak kehilangan atau menggandakan record test |
| PR-008 | Gate/device status | P1 | Last heartbeat, app/config version, last sync, backlog, dan error terlihat |
| PR-009 | Audit dan rekonsiliasi | P0 | Setiap keputusan punya event ID, actor/device, gate, policy version, result, reason, timestamps lokal/server |
| PR-010 | Export laporan | P1 | Angka aggregate dapat dibandingkan dengan raw event count dan menyertakan waktu pembaruan |

`P0*` hanya jika wawancara mengonfirmasi kebutuhan dan safety/consistency test selesai. Kalau offline tak bernilai, release online dahulu.

## Failure behavior

- Signature invalid atau event scope salah: deny dengan reason code.
- Credential stale/unknown ketika disconnected: hasil sesuai policy eksplisit; jangan diam-diam accept.
- Authority unavailable atau local storage gagal: tandai unavailable, gunakan manual fallback yang disepakati; jangan mengklaim validasi berhasil.
- Sync ACK hilang: kirim ulang stable event ID; consumer idempotent.
- Config stale melewati batas policy: masuk restricted/manual mode sesuai persetujuan operator.
- Sistem bukan life-safety controller dan tidak boleh menghalangi jalur evakuasi.

## Pilot exit criteria (target uji, belum SLA)

Metrik dan hardware ditetapkan dengan partner. Tes: scan normal, duplicate serentak, WAN loss, LAN isolation, restart edge, storage pressure, stale revoke, config update, replay sync, clock drift, database restore. Lulus jika seluruh event uji direkonsiliasi, tidak ada silent data loss, dan setiap exception diketahui operator. Latency target baru dikunci setelah perangkat representative dipilih.

## Keputusan terbuka

Provider pertama, model credential, Android runtime, local authority failover, revocation age, retention, commercial buyer, dan pilot fee belum ditentukan.
