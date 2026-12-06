# VenueOS — Strategi Perusahaan v1

Status: strategi kerja, bukan validasi pasar atau komitmen hukum/finansial.

## Thesis

Promotor live event memakai beberapa sistem dan vendor pada hari-H. VenueOS menguji apakah mereka membutuhkan lapisan operasi yang menghubungkan admission, perangkat, insiden, dan rekonsiliasi tanpa memaksa perpindahan ticketing.

## Pelanggan awal

Promotor konser/EO berulang di Indonesia. Pengguna: ops, ticketing, gate, teknis, finance. Pembeli ekonomi dan proses procurement belum diketahui.

## Produk masuk

Admission operations layer: impor tiket dari satu sumber, konfigurasi gate, satu local validation authority jika terbukti dibutuhkan, status perangkat/sinkronisasi, audit dan reconciliation. Rilis bertahap; tidak membangun marketplace tiket dulu.

## Pembeda yang diuji

Interoperabilitas dan visibilitas operasi vendor-neutral. Klaim edge resilience hanya setelah PoC/pilot membuktikan batasnya. Offline scanning saja bukan diferensiasi.

## Model komersial

Uji event-based, subscription organisasi, dan implementasi/support terukur. Tidak memegang dana atau menerbitkan wallet. Harga belum ditentukan.

## Prinsip perusahaan

- Bukti sebelum klaim; wawancara sebelum scope; pilot sebelum SLA.
- Keselamatan operasional dan fallback di atas otomatisasi.
- Data pelanggan minimal, akses terbatas, ekspor yang dapat diaudit.
- Integrasi dan dokumentasi sebelum custom hardware.
- Pertahankan fokus; jangan membangun fitur karena terdengar enterprise.

## Batas repositori publik

Kode/dokumen repo publik dapat dilihat dan disalin. Jangan menaruh di repo: catatan wawancara teridentifikasi, harga negosiasi, data pengunjung, credential, kontrak, threat details pelanggan, atau rahasia proprietary. Simpan materi sensitif di penyimpanan privat dengan izin yang sesuai; jangan mengubah visibility tanpa keputusan eksplisit pemilik.

## Gate perusahaan

1. Problem validated: beberapa organisasi independen menjelaskan masalah dengan contoh masa lalu.
2. Buyer identified: ada owner anggaran dan jalur procurement.
3. Technical proof: skenario failure kritis lulus pada perangkat nyata.
4. Safe pilot: ruang lingkup terbatas, manual fallback, tanggung jawab dan izin jelas.
5. Repeatable business: event kedua dibayar; biaya dukungan dan margin terukur.

Tidak ada gate yang dianggap tercapai hanya karena dokumen selesai.
