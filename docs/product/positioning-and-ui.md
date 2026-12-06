# VenueOS — Arah Produk dan Redline UI

Status: arah desain awal, belum ada antarmuka yang dapat diaudit secara visual.

## Lima baris arah

- **Produk:** Infrastruktur operasional untuk promotor dan penyelenggara event yang menghubungkan admission, gate, perangkat, dan status operasi.
- **Karakter:** tenang, presisi, tangguh.
- **Dunia:** ruang kendali backstage, credential cetak, perangkat lapangan.
- **Momen:** keputusan scan yang terbaca seketika; kondisi gate/sinkronisasi yang benar-benar membantu operator.
- **Tanda khas:** status edge yang menunjukkan konektivitas dan umur sinkronisasi, bukan dekorasi.

## Audit spesifikasi desain yang diberikan

- **Warna —** Indigo, emerald, dan putih murni bersaing; dashboard memakai dua chart berwarna dan beberapa aksen kuat.
- **Warna —** Area chart dengan gradasi menambah efek tanpa nilai data yang terbukti.
- **Layout —** Grid tiga kolom simetris dan “Bento Modular Grid” mengutamakan papan presentasi, bukan alur kerja operator yang nyata.
- **Detail —** Gauge kapasitas dan KPI berulang berisiko menjadi dekorasi sebelum definisi occupancy dan sumber datanya jelas.
- **Visual —** Hardware disebut sebagai ilustrasi produk, belum bukti perangkat kompatibel atau hasil integrasi.
- **Ruang lingkup —** Checkout konsumen, ledger settlement, POS, dan kontrol turnstile memperluas MVP di luar fokus admission.
- **Klaim —** “Zero-friction”, “real-time”, “offline”, dan “valid entry” harus dibatasi pada perilaku yang diuji.

## Arah redline yang disetujui

Pertahankan tiga konteks produk (Pass, Command Center, Gate), tetapi jangan memaksakan semuanya ke satu papan tiga kolom. Gunakan permukaan graphite netral, satu aksen UI yang hemat, tipografi angka tabular, garis batas tipis, fokus keyboard yang terlihat, dan warna semantik hanya saat punya arti. Pertahankan QR dengan bidang putih untuk keterbacaan. Hilangkan gradien chart; gunakan chart hanya jika data dan perbandingan jelas. Layar scanner boleh memakai warna validasi kuat, tetapi status harus tetap terbaca lewat ikon/teks dan tidak mengandalkan warna saja.

Saat layar implementasi tersedia, audit dan render layar aktual sebelum perubahan visual. Jangan ubah fitur atau urutan alur produk tanpa persetujuan.

## Yang belum diputuskan

- Logo, nama merek final, font brand, dan warna merek
- Detail interaksi checkout dan kebijakan biaya
- Definisi kapasitas/occupancy dan sumber datanya
- Hardware yang benar-benar diuji
- Klaim performa, SLA, dan kebijakan offline
