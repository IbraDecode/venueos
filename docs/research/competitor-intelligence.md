# Riset kompetitor VenueOS

**Status:** desk research awal · **Tanggal akses:** 2026-12-06  
**Cakupan:** produk publik untuk ticketing, promotor, konser/festival, dan operasi onsite. Ini bukan evaluasi demo, uji teknis independen, atau survei pelanggan.

## Ringkasan keputusan

1. **Ticketing Indonesia sudah kompetitif.** LOKET dan GOERS memiliki distribusi dan kemampuan penjualan tiket; Ticket2U memasarkan admission, offline scanning, dan gate control. MVP yang sekadar menjual tiket + QR scanner tidak punya posisi unik.
2. **Offline bukan diferensiasi tunggal.** Ticket2U memasarkan scan offline; LOKET menjanjikan QR tiket tetap dapat dilihat offline (bukan bukti pemindaian offline multi-scanner); Weezevent menawarkan mode offline di access control; WRSTBND dan Tixr memasarkan sistem onsite/door mereka.
3. **Pemain global menggabungkan banyak domain.** Weezevent, Intellitix, Tixr, dan accesso mencakup ticketing atau integrasi tiket, akses, cashless/POS, dan/atau operasi onsite. “Semua dalam satu” bukan klaim yang defensible.
4. **Peluang yang masih hipotesis:** control plane vendor-neutral yang menyatukan status operasi lintas ticketing vendor, gate, perangkat, dan rekonsiliasi. Perlu bukti dari operator serta tes integrasi; belum ada bukti pasar tentang willingness to pay.
5. **Strategi MVP:** jangan menggantikan ticketing yang sudah dipilih promotor. Validasi dahulu import/API ticket data, gate authority, incident/status board, dan rekonsiliasi pada satu integrasi nyata.

## Metode dan batas

- Bukti produk diambil dari situs/dokumentasi vendor yang ditautkan di bawah; klaim vendor ditulis sebagai klaim vendor, bukan hasil pengujian independen.
- Harga hanya dicatat saat muncul di halaman publik; mata uang, negara, pajak, siapa yang menanggung fee, dan tanggal akses berpengaruh besar.
- Tanda **Belum ditemukan** berarti bukti tidak ditemukan pada sumber yang diperiksa, bukan berarti fitur tidak ada.
- Kemampuan deployment, offline, API, dan SLA dapat berubah menurut paket, hardware, kontrak, atau wilayah.

## 20 pemain: peta dan pembacaan kritis

| # | Pemain | Kategori / target | Bukti produk publik | Harga publik | Deployment / celah bukti |
|---:|---|---|---|---|---|
| 1 | LOKET | Ticketing/operasi lokal; creator, EO, promoter | Ticketing, app LOKET X, halaman produk menyebut crowd handling/operasi. Dokumentasi LOKET X membuktikan QR pelanggan dapat ditampilkan saat offline, bukan arsitektur validasi multi-gate offline. | Halaman pricing menyebut fee layanan 3,5%, minimum Rp500.000; rincian tergantung ketentuan transaksi. | Cloud dan aplikasi operasional; detail backend/gate authority/API perlu demo. |
| 2 | Ticket2U | Ticketing dan onsite; event, expo, attraction | Halaman Indonesia menyebut ticket, admission, QR scanning, capacity/gate/turnstile, RFID, offline scan. Ini klaim vendor. | Halaman IDR fee perlu dibaca saat proposal; halaman yang diteliti mencantumkan tier/ketentuan volume dan free events. | Web/cloud + aplikasi/perangkat; model konsistensi offline lintas scanner perlu uji. |
| 3 | GOERS | Ticketing/event & attraction regional | Situs perusahaan memasarkan ticketing/event solutions; halaman pembanding Ticket Fairy menyebut fee 5% atau minimum Rp3.000, perlu konfirmasi langsung ke GOERS. | Bukan kutipan kontrak; validasi vendor wajib. | Detail edge/offline dan hardware belum diverifikasi. |
| 4 | Ticket Fairy | Ticketing promoter/festival | Ticketing, Entry Fairy/door staff, API/webhooks, fitur tim dan event. Halaman Indonesia menyebut integrasi payout melalui Xendit sebagai opsi. | Halaman perbandingan Ticket Fairy menyatakan 10% di Indonesia; sumber ini vendor sendiri dan angka harus dikonfirmasi pada penawaran. | SaaS/cloud; integrasi perangkat onsite dapat melibatkan partner. |
| 5 | Weezevent | Ticketing + festival operations | Ticketing, WeezAccess, WeezPay, WeezCrew; fitur akses menyebut offline, scan smartphone/terminal, QR/NFC, tracking terminal. | Situs UK menyebut 2,5% + £0,99/tiket; harga hanya benchmark wilayah UK, bukan Indonesia. | Cloud + terminal/Box/perangkat lokal. Offline tidak membuktikan konsistensi antar node independen. |
| 6 | Intellitix | Festival access/RFID/cashless | RFID access, cashless POS, vendor sales/settlement, analytics, integrasi ticketing menurut vendor. | Quotation; publik belum ditemukan. | Implementasi onsite/hardware; topologi offline dan harga harus ditanyakan. |
| 7 | WRSTBND | Festival/event operations dan hardware | Access, credentialing, registration, POS/data; vendor memasarkan RFID/NFC/QR dan perangkat operasional. | Quotation; publik belum ditemukan. | Produk hardware-software onsite; protokol, model authority, dan dukungan Indonesia belum diverifikasi. |
| 8 | Billfold | Cashless festival | Vendor memasarkan RFID/NFC cashless dan POS/vendor reporting. | Quotation; publik belum ditemukan. | Fokus commerce; keterkaitan dengan ticketing dan batas offline perlu verifikasi. |
| 9 | MyTicket Asia / TicketSearch | Ticketing, venue/access regional | Situs memasarkan ticketing dan access/turnstile untuk venue/event. | Quotation; publik belum ditemukan. | Detail API, offline, SLA dan pasar Indonesia belum dibuktikan. |
| 10 | Bean Events / WHITEBEAN | Event registration/onsite Malaysia | RSVP, registration, QR check-in, seating, reporting, on-site support menurut vendor. | Proposal/quotation. | Detail offline dan integrasi enterprise belum diverifikasi. |
| 11 | Ticketmaster | Ticketing/event enterprise | Ticketing skala besar, promoter/event tools dan partner ecosystem. Kemampuan tergantung kontrak/produk. | Kontrak khusus. | Deployment dan akses API tidak diasumsikan terbuka. Indonesia coverage/fit perlu verifikasi. |
| 12 | Tixr | Ticketing dan commerce untuk promoter/venue/festival | Vendor menyebut ticketing, commerce, analytics, access; dokumentasi Tixr Door menyatakan scan tanpa Wi-Fi dan sync saat kembali online. | Custom pricing. | Cloud + aplikasi door/perangkat; multi-scanner offline behavior perlu uji. |
| 13 | Eventbrite | Ticketing, event discovery dan check-in | Organizer ticketing, marketing, mobile check-in, reporting. | Fee publik bervariasi menurut negara/paket; jangan salin tarif AS sebagai benchmark Indonesia. | Cloud; bukan bukti vendor-neutral venue edge. |
| 14 | Fienta | Ticketing/register konser, konferensi, theatre | Ticket shop, registration, seating dan check-in menurut vendor. | Situs menyebut komisi 3,5% dan minimum fee untuk sebagian konfigurasi/negara; cek halaman lokal saat membandingkan. | Cloud; detail offline multi-gate perlu verifikasi. |
| 15 | Ticket Tailor | Self-service ticketing untuk organizer | Ticketing, box office, check-in, seating. | Harga flat per tiket dan prepaid credits di situs resmi; tarif tergantung region/mata uang. | Cloud + app scanner; tidak setara platform edge festival. |
| 16 | TicketSpice | Ticketing/box office event | Ticket sales, registration, box office dan event tools. | Model fee per tiket dipublikasikan untuk pasar tertentu; pastikan current pricing di situs vendor. | Cloud; detail offline/hardware belum diteliti. |
| 17 | Tixly | Ticketing/CRM untuk venue/performing arts | Ticketing dan CRM; sumber publik menjelaskan positioning performing arts/venue. | Quote/berbasis kontrak; publik terbatas. | Cloud/hosted menurut materi vendor; kesesuaian konser promoter Indonesia perlu verifikasi. |
| 18 | Front Gate Tickets | Festival ticketing dan admission | Festival ticketing, credentials, admission; detail integrasi bergantung produk/partner. | Custom. | Enterprise/event deployment; offline internal belum diverifikasi. |
| 19 | DICE | Ticketing dan distribusi musik | Aplikasi konsumen dan ticketing agent untuk promoter/venue; fokus kuat distribusi dan discovery musik. | Kontrak/fee khusus. | Cloud/managed; device management offline perlu verifikasi. |
| 20 | accesso ShoWare | Live-event/venue ticketing enterprise | Halaman resmi menyebut SaaS cloud ticketing untuk online, onsite, mobile, social, call center; akses, F&B/POS tersedia di rangkaian produk accesso. | Quotation. | SaaS hosted; bukan bukti edge runtime vendor-neutral. |

### Sumber primer utama

- LOKET Creator pricing: https://www.loket.com/pricing
- LOKET X docs: https://docs.loket.com/panduan/loket-x
- Ticket2U fee: https://www.ticket2u.id/fee
- Ticket2U features: https://www.ticket2u.id/
- GOERS: https://goers.id/
- Ticket Fairy Indonesia comparison/pricing disclosure: https://www.ticketfairy.com/compare/ticketing/indonesia
- Ticket Fairy Entry Fairy: https://www.ticketfairy.com/features/check-in-and-box-office/door-scanning-and-entry
- Weezevent access features/pricing: https://weezevent.com/en-gb/weezaccess/features-prices
- Weezevent overview: https://weezevent.com/en-gb/weezevent-answers
- Intellitix: https://www.intellitix.com/
- WRSTBND: https://wrstbnd.com/
- Billfold: https://www.billfold.tech/
- MyTicket Asia: https://myticket.asia/
- Bean Events: https://events.whitebean.asia/
- Ticketmaster Business: https://business.ticketmaster.com/
- Tixr Door: https://creators.tixr.com/
- Eventbrite Organizer pricing: https://www.eventbrite.com/organizer/pricing/
- Fienta pricing: https://fienta.com/p/pricing
- Ticket Tailor pricing: https://www.tickettailor.com/pricing
- TicketSpice pricing: https://www.ticketspice.com/pricing
- Tixly: https://tixly.com/product/pricing
- Front Gate Tickets: https://www.frontgatetickets.com/
- DICE: https://dice.fm/
- accesso ShoWare: https://accesso.com/capabilities/products/showare

## Competitive implications

### Yang sudah komoditas

QR ticket, ticketing page, check-in app dasar, daftar peserta, dashboard penjualan, dan offline scan yang berdiri sendiri bukan moat.

### Yang perlu diuji sebagai celah

1. Satu status operasi yang menggabungkan vendor ticketing, perangkat gate, dan incident tanpa memaksa promotor mengganti ticketing.
2. Protokol ekspor/import yang teruji dan reconciliation report yang menunjukkan data hilang, duplikat, atau terlambat secara eksplisit.
3. Observability hari-H: status gate/scanner, versi snapshot, last sync, antrean pending, dan tindakan operator.
4. Integrasi lokal Indonesia dan deployment yang dapat dilakukan dengan integrator lokal.

Semua poin tersebut adalah hipotesis produk, belum bukti diferensiasi atau willingness-to-pay.

## Keputusan riset berikutnya

- Minta demo terstruktur dari LOKET, Ticket2U, GOERS, Weezevent, dan Ticket Fairy; isi matriks dari jawaban vendor dan bukti dokumentasi.
- Minta satu promotor memetakan arsitektur event-day aktual dengan nama sistem/vendor (tanpa data rahasia), jumlah gate/scanner, prosedur WAN outage, serta waktu rekonsiliasi.
- Definisikan tes pembanding: 2+ scanner, credential sama secara bersamaan, WAN putus, LAN terpartisi, edge restart, revocation stale, dan sync replay.
- Tunda klaim “edge-first unik”, “mencegah fraud”, “anti-duplikasi”, atau SLA sampai tes dan bukti lapangan lulus.
