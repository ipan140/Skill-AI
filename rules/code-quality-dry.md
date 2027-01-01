# Aturan Kualitas Kode, DRY & Performa

## DRY (Jangan Duplikasi)
- Cek `lib/`, `utils/`, atau `components/` sebelum membuat fungsi/komponen baru.
- Satu logika penting cukup di **1 file** (*Single Source of Truth*).
- Hindari membuat wrapper/abstraksi berlebihan untuk kode yang hanya dipakai 1x.
- Ikuti gaya kode file yang sedang diedit; jangan refactor file lain diam-diam.

## Error Handling
- Dilarang `catch {}` kosong (menelan error). Log atau lempar ulang dengan konteks jelas.

## Performa & Database
- Hindari `SELECT *` tanpa batas; gunakan paginasi & cegah query N+1.
- Pecah file jika terlalu panjang (> 300 baris) agar hemat token saat dibaca AI.
- Migrasi database harus *backward-compatible* dan punya rollback (`down`).
