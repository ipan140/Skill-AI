# AGENTS.md (Template Siap Pakai di Root Proyek)

> Taruh file ini di **folder utama (root)** proyek kamu agar langsung dibaca otomatis oleh berbagai AI coding (Antigravity, Claude Code, Codex, Cursor, dll.). Untuk Claude Code bisa juga disalin menjadi `CLAUDE.md`.

## Perintah Penting (Isi Sesuai Proyek)
- Install: `[contoh: npm install / pnpm install]`
- Dev: `[contoh: npm run dev]`
- Test / Lint / Typecheck: `[contoh: npm test / npx tsc --noEmit]`

## Aturan Hemat Token & Scope
1. Kerjakan **1 task kecil per giliran**. Jangan refactor file lain yang tidak diminta.
2. Ikuti pola & gaya kode file yang sedang diedit (*show, don't tell*). Jangan menulis ulang seluruh file besar (diff minimal).
3. Baca hanya file yang relevan dengan task saat ini.
4. Sebelum mengedit lebih dari 3 file sekaligus, beri tahu daftar filenya dulu.
5. **Anti AI-Slop**: Tanpa basa-basi, tanpa komentar kode berlebihan, tanpa pengulangan penjelasan, dan jangan mencampur fase (DEV / TEST / DEBUG / REVIEW) dalam 1 giliran.

## Aturan DRY (Jangan Duplikasi Kode)
- Cek helper/utility/komponen yang sudah ada sebelum membuat fungsi baru.
- Satu logika penting cukup di **1 tempat** (Single Source of Truth): misal `src/lib/` atau `src/utils/`.
- Jangan membuat wrapper/abstraksi berlebihan untuk kode yang hanya dipakai 1x.

## Aturan Keamanan (Security)
- **Jangan pernah hardcode** API key, token, atau password; selalu pakai `.env`.
- **Validasi semua input** dari user/API di boundary (misal pakai Zod / schema validator).
- Gunakan **parameterized query / ORM** (dilarang menggabung string SQL/shell mentah).
- Pastikan endpoint privat selalu mengecek **autentikasi & otorisasi** (hak akses).

## Aturan Verifikasi & Error
- Setelah selesai 1 task, jalankan perintah test/typecheck terkait untuk memastikan tidak error.
- Saat debugging, fokus pada error utama & file terkait saja.
- Perbarui `PROJECT_STATUS.md` (maks 60 baris) tiap selesai milestone.
