# SIGAP — 3 Sistem Terpisah (Warga / Petugas / Admin)

Website E-Government ini sengaja dipecah menjadi **3 file HTML independen**, masing-masing adalah "sistem" tersendiri untuk satu peran, supaya terlihat jelas sebagai 3 modul terpisah saat didemonstrasikan:

- `warga.html` — Sistem Layanan Mandiri Warga (daftar/masuk, ajukan permohonan & pengaduan, upload dokumen, pantau status)
- `petugas.html` — Sistem Verifikasi & Pemrosesan Petugas (cek dokumen, ubah status, beri catatan)
- `admin.html` — Sistem Laporan & Statistik Admin (dashboard, indeks kematangan layanan)

Ketiganya **berbagi data yang sama** (lewat localStorage browser) sehingga pengajuan yang dibuat warga benar-benar muncul di sistem petugas, dan progres yang diproses petugas langsung terlihat di sistem warga & admin — persis seperti sistem terintegrasi sungguhan, hanya saja kodenya terpisah per peran.

## ⚠️ Wajib dijalankan lewat server lokal (bukan double-click file)

Supaya ketiga file bisa **berbagi data** (localStorage), mereka harus dibuka dari origin yang sama (`http://localhost:...`), bukan dengan cara membuka file secara langsung (`file://...`) karena sebagian besar browser akan mengisolasi penyimpanan data antar-file saat dibuka langsung.

### Cara menjalankan (sangat mudah, 1 baris perintah)

1. Pastikan Python sudah terpasang di komputer Anda (umumnya sudah ada di Windows/Mac/Linux modern).
2. Buka terminal/command prompt, masuk ke folder ini (folder yang berisi `warga.html`, `petugas.html`, `admin.html`).
3. Jalankan:
   ```
   python -m http.server 8000
   ```
   (jika `python` tidak dikenali, coba `python3 -m http.server 8000`)
4. Biarkan terminal itu tetap terbuka, lalu buka 3 tab browser:
   - Warga: http://localhost:8000/warga.html
   - Petugas: http://localhost:8000/petugas.html
   - Admin: http://localhost:8000/admin.html

Tidak perlu instalasi tambahan apa pun — perintah di atas adalah server bawaan Python yang sangat ringan, cukup untuk demonstrasi.

## Akun Demo

| Peran | Email | Password |
|---|---|---|
| Warga | warga@sigap.id | warga123 |
| Petugas | petugas@sigap.id | petugas123 |
| Admin | admin@sigap.id | admin123 |

## Alur Demo yang Disarankan ke Dosen

1. Buka **warga.html** di tab 1 → login warga → ajukan **Permohonan KTP (alasan: Hilang)** → upload 2 dokumen wajib (Surat Keterangan Kehilangan Polisi + Fotokopi KK) → kirim.
2. Buka **petugas.html** di tab 2 → login petugas → tunjukkan pengajuan warga tadi **otomatis muncul** → centang kedua dokumen sebagai "sudah diverifikasi" → tunjukkan catatan otomatis terisi instruksi untuk warga → ubah status jadi "Diverifikasi" → simpan.
3. Kembali ke tab **warga.html**, refresh/klik Dashboard → tunjukkan status & catatan dari petugas **sudah muncul** di sisi warga.
4. Buka **admin.html** di tab 3 → login admin → tunjukkan statistik & indeks kematangan layanan ikut ter-update.

## Catatan Teknis untuk Laporan

- Ketiga file berbagi data lewat kunci localStorage yang sama (`sigap_users_v4`, `sigap_data_v4`), tetapi sesi login masing-masing peran disimpan terpisah (`sigap_session_warga_v4`, `sigap_session_petugas_v4`, `sigap_session_admin_v4`) — sehingga Anda bisa login sebagai warga di satu tab dan petugas di tab lain secara bersamaan.
- Karena ini murni berjalan di sisi browser (tanpa server/database sungguhan), kata sandi disimpan dengan fungsi hash sederhana di localStorage. Cukup untuk kebutuhan demonstrasi/prototipe tugas kuliah; sistem produksi sesungguhnya memerlukan backend dengan autentikasi dan database yang aman.
