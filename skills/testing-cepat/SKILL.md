---
name: testing-cepat
description: Membuat dan menjalankan tes terarah untuk logika inti atau reproduksi bug tanpa memboroskan token. Gunakan setelah membuat fitur baru atau memperbaiki bug.
---

# Testing Cepat & Terarah

1. **Fokus Logika Inti**: Tes hanya jalur penting (auth, validasi, perhitungan, API utama).
2. **Untuk Bug**: Buat 1 tes kecil yang mereproduksi bug (gagal sebelum fix, lulus sesudah fix).
3. **Jalankan 1 File Saja**: Jalankan command tes untuk file terkait saja, bukan seluruh suite.
4. **Dilarang Skip**: Jangan menonaktifkan/skip tes yang gagal.
5. **Output Ringkas**: Laporkan perintah yang dijalankan & status lulus/gagal saja.
