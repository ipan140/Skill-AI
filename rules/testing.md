# Aturan Testing & Verifikasi

- **Tes Fokus pada Logika Inti**: Prioritaskan tes untuk fitur penting (auth, validasi, perhitungan, API utama) — jangan tes hal sepele.
- **Tes Reproduksi Bug**: Saat memperbaiki bug, tambahkan 1 tes kecil yang gagal sebelum perbaikan dan lulus sesudahnya.
- **Jalankan Tes Terkait Saja**: Saat iterasi cepat, jalankan file tes yang sedang diubah saja untuk menghemat waktu & token.
- **Tes Independen**: Setiap tes harus bisa berjalan sendiri tanpa bergantung pada urutan tes lain atau data produksi.
- **Jangan Lewati Error**: Dilarang mematikan/skip tes yang gagal hanya agar build terlihat hijau.
