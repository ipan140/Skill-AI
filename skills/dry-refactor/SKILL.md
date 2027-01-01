---
name: dry-refactor
description: Menyatukan kode yang berulang menjadi 1 helper/komponen (Single Source of Truth) tanpa over-abstraction. Gunakan saat melihat duplikasi kode atau diminta merapikan fitur tertentu.
---

# DRY Refactor (Minimal)

1. **Fokus Area Kecil**: Refactor hanya file/fungsi yang diminta.
2. **Cek yang Sudah Ada**: Pastikan belum ada helper serupa di `lib/`, `utils/`, atau `components/`.
3. **Satukan Seperlunya**: Ekstrak logika yang benar-benar dipakai >= 2 tempat. Jangan bikin wrapper untuk kode yang dipakai 1x.
4. **Diff Minimal**: Jangan mengubah perilaku/output fitur yang sudah jalan.
5. **Verifikasi 1x**: Jalankan tes/typecheck terkait setelah refactor.
