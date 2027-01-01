# Aturan Keamanan (Security)

- **Anti Hardcode Secret**: API key, password, dan token **wajib** di `.env` (jangan pernah ditulis di kode atau di-commit).
- **Validasi Input**: Validasi semua input dari user/API di boundary (tipe, panjang, format) sebelum diproses.
- **Cegah Injection**: Wajib pakai **ORM / parameterized query**; dilarang menggabung string SQL atau shell mentah.
- **Hak Akses (Auth)**: Cek autentikasi & otorisasi di setiap endpoint/aksi privat.
- **Fail-Closed**: Jika pengecekan auth/izin mengalami error, tolak akses (jangan diloloskan).
