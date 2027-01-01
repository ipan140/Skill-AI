---
name: security-review
description: Audit keamanan cepat pada file/fitur yang baru dibuat (secret, validasi input, injection, auth). Gunakan sebelum commit atau saat mengerjakan endpoint sensitif.
---

# Security Review Cepat

Periksa **hanya file yang baru diubah/ditambahkan**, jangan scan seluruh repo kecuali diminta.

## Checklist Wajib
1. **Secret**: Tidak ada API key, password, token hardcoded (harus di `.env`).
2. **Input Validation**: Semua input user/API divalidasi (tipe, panjang, format) sebelum diproses.
3. **Injection**: Wajib pakai ORM / parameterized query; tidak ada string SQL atau shell mentah.
4. **Auth & Fail-Closed**: Endpoint privat mengecek autentikasi & hak akses; jika error, tolak akses.

## Output (Maks 5 Baris)
Laporkan hanya temuan bermasalah (file + baris + saran perbaikan singkat). Jika aman, jawab: `AMAN — tidak ditemukan celah dasar.`
