---
name: git-commit
description: Membuat pesan commit dan mengecek diff secara ringkas sebelum commit/push. Gunakan saat task sudah selesai dan siap disimpan ke Git.
---

# Git Commit & Diff Check

1. Cek `git status` dan `git diff --stat` terlebih dahulu (hemat token).
2. Pastikan tidak ada `.env`, secret, log, atau file di luar scope task yang ikut masuk.
3. Gunakan format commit singkat & jelas:
   - `feat: ...` (fitur baru)
   - `fix: ...` (perbaikan bug)
   - `refactor: ...` (perapian kode)
   - `docs: ...` (dokumentasi/PRD)
4. Jangan push ke branch `main`/production tanpa konfirmasi user.
