# Petunjuk kerja VenueOS

- Gunakan bahasa Indonesia untuk dokumentasi dan komunikasi produk. Pertahankan nama API, kode, dan protokol sesuai bentuk aslinya.
- Bedakan `Bukti`, `Asumsi`, `Hipotesis`, dan `Belum diketahui`. Sertakan sumber primer dan tanggal untuk klaim pasar; jangan mengarang wawancara, pelanggan, harga, atau kemampuan produk.
- Fokus pada event organizer dan promotor konser. Rilis bertahap; jangan mengubah ambisi platform lengkap menjadi MVP yang terlalu luas.
- Hindari klaim SLA, offline guarantee, anti-fraud, atau kesiapan enterprise sebelum ada hasil tes dan bukti operasional.
- Untuk alur gate/offline, tinjau konsistensi multi-perangkat, otoritas lokal, pencabutan tiket saat offline, replay, durable storage, idempotency, pemulihan, audit, dan prosedur manual.
- Lindungi data pengunjung dan rahasia. Jangan menaruh secret di repo, log, fixture, atau prompt MCP. Gunakan data sintetis.
- Jangan menambahkan dependency, layanan cloud, MCP, atau abstraksi tanpa kebutuhan terukur. Minta persetujuan sebelum tindakan yang menimbulkan biaya, memublikasikan data, atau mengubah sistem eksternal.
- Jalankan pemeriksaan relevan setelah perubahan. Untuk perubahan logika nontrivial, tinggalkan satu tes atau pemeriksaan runnable.
- Commit gunakan `Ibra Ramdan <ibradecode@gmail.com>`; jangan mengubah identitas global Git.
