---
name: debug-hemat-token
description: Mendiagnosis dan memperbaiki bug dengan konsumsi token minimal. Gunakan saat terjadi error, crash, build gagal, atau hasil aplikasi tidak sesuai.
---

# Debug Hemat Token

Tugasmu adalah menemukan akar masalah secepat mungkin dengan membaca sesedikit mungkin kode dan log.

## Prosedur Wajib
1. **Fokus pada Error Utama**: Baca baris error pertama/terpenting dan stack trace yang menunjuk ke kode proyek (abaikan baris `node_modules` atau library eksternal).
2. **Baca Sekitar Lokasi Error**: Buka hanya file dan rentang baris yang disebut di stack trace.
3. **Analisis Singkat (Max 3 kalimat)**: Jelaskan penyebab bug secara langsung.
4. **Patch Terkecil**: Terapkan perbaikan minimal yang langsung menyelesaikan akar masalah. Jangan melakukan refactor kode lain yang tidak berhubungan.
5. **Verifikasi 1x**: Jalankan ulang perintah tes/build terkait saja (bukan seluruh suite jika tidak perlu).

## Jika Informasi Error Kurang
Minta user hanya memberikan:
- Pesan error inti (10-20 baris terakhir).
- Langkah singkat untuk memicu error.
- Nama file yang baru diubah.
