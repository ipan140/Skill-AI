# Aturan Masa Development (Hemat Token & Anti-Error)

Gunakan aturan ini **selama proses coding / development** agar proyek tetap rapi dan AI tidak boros token.

## 1. Aturan Scope & Perubahan Kode
- **Fokus 1 Fitur**: Selesaikan 1 task sampai jalan sebelum pindah ke task lain.
- **Dilarang Refactor Diam-Diam**: Jangan merapikan/mengubah kode di file lain yang tidak diminta.
- **Diff Minimal**: Ubah baris yang perlu saja. Hindari menulis ulang seluruh file besar.
- **Tanya Sebelum Ubah Banyak File**: Jika task menyentuh lebih dari 3 file, minta daftar filenya dulu.

## 2. Aturan DRY (Kode Berulang Cukup Satu)
- **Cek Sebelum Membuat**: Sebelum bikin fungsi/komponen baru, cek dulu apakah sudah ada di folder `utils/`, `lib/`, atau `components/`.
- **Single Source of Truth**: Simpan logika yang dipakai berulang kali (format tanggal, client API, error handler, tombol UI) di **1 file khusus**.
- **Jangan Over-Abstraction**: Jangan membuat helper/wrapper rumit untuk kode sederhana yang cuma dipakai 1 kali.
- **Ikuti Pola yang Ada**: Tiru gaya kode file yang sedang diedit, jangan mengganti pola proyek diam-diam.

## 3. Aturan Keamanan (Security Wajib)
- **Anti Hardcode Secret**: API key, password, dan token **wajib** di `.env` (jangan pernah ditulis di kode atau di-commit ke Git).
- **Validasi Input**: Semua input dari user atau API wajib divalidasi (tipe, panjang, format) sebelum diproses (misal pakai Zod/Joi/validator).
- **Cegah Injection**: Wajib pakai **ORM / parameterized query** untuk database; jangan menggabungkan string mentah ke SQL atau perintah shell.
- **Cek Hak Akses (Auth)**: Pastikan setiap aksi sensitif (edit/hapus/lihat data privat) mengecek siapa user-nya dan apakah dia berhak.

## 4. Aturan Arsitektur & File
- **Ukuran File Wajar**: Pecah file jika sudah terlalu panjang (> 300 baris) agar AI hemat token saat membacanya.
- **Nama Jelas & Konsisten**: Gunakan nama file/fungsi yang langsung menjelaskan tugasnya.
- **Gunakan Library yang Ada**: Jangan install package baru tanpa alasan kuat & persetujuan user.
- **Serahkan ke Linter/Formatter**: Jangan habiskan token menyuruh AI merapikan spasi/koma; pakai Prettier/ESLint.

## 5. Aturan Error Handling, Performa & Database
- **Dilarang Menelan Error**: Jangan membuat `catch {}` kosong; catat atau lempar ulang error dengan konteks jelas.
- **Fail-Closed untuk Keamanan**: Jika cek auth/permission error atau gagal parse, blokir akses (jangan lolos).
- **Performa & Query DB**: Hindari `SELECT *` tanpa batas, gunakan paginasi, dan cegah query N+1.
- **Migrasi Database Aman**: Tambah kolom/tabel dulu (backward-compatible) dan siapkan script rollback (`down`).

## 6. Aturan Git & Branch
- **Branch Terpisah**: Kerjakan fitur besar/eksperimen di branch baru (misal `feat/nama-fitur`), bukan langsung di `main`.
- **Commit Kecil & Jelas**: Gunakan pesan singkat yang menjelaskan tujuan (misal `feat: tambah validasi login`).

## 7. Aturan Testing & Verifikasi
- **Tes Tiap Selesai 1 Task**: Pastikan tidak error sebelum lanjut ke task berikutnya.
- **Tes Terarah**: Jalankan tes/build yang relevan saja saat iterasi cepat.
- **Jangan Tumpuk Bug**: Jika muncul error, perbaiki dulu sampai beres — jangan lanjut menambah fitur di atas kode yang rusak.
- **Review Singkat Sebelum Accept**: Cek alur input/data dan pastikan tidak ada `catch` kosong atau logika asal tebak.

## 8. Aturan Penggunaan AI Saat Dev
- **Pakai `.cursorignore` / Ignore File**: Blokir `node_modules/`, `dist/`, `.env`, dan log agar tidak memakan token & aman.
- **Jangan Paste Seluruh Log**: Kirim 10-20 baris error inti saja.
- **Jangan Paste Seluruh File Panjang**: Kirim fungsi atau rentang baris yang relevan saja.
- **Update `PROJECT_STATUS.md`**: Setiap selesai 1 milestone, perbarui ringkasan proyek (maks 60 baris).
- **Reset Chat Berkala**: Kalau chat sudah panjang atau AI mulai lupa aturan, buka chat baru dan kirim `PRD.md` + `PROJECT_STATUS.md` saja.

## 9. Checklist Sebelum Selesai / Commit
- [ ] Fitur sesuai `PRD.md` (tidak melebar ke *Non-Goals*).
- [ ] Tidak ada kode duplikat (fungsi berulang sudah disatukan).
- [ ] Tidak ada `console.log` / kode percobaan sisa yang tertinggal.
- [ ] Tidak ada secret / `.env` yang ikut tersimpan di repo.
- [ ] Tidak ada `catch {}` kosong & input sudah divalidasi.
- [ ] Build / test utama berjalan tanpa error.
- [ ] `PROJECT_STATUS.md` sudah diperbarui.
