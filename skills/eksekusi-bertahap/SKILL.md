---
name: eksekusi-bertahap
description: Mengerjakan fitur aplikasi secara bertahap dalam task kecil (atomic) untuk menghemat token dan mencegah error berantai. Gunakan saat user meminta membuat fitur atau mengimplementasikan task dari PRD.
---

# Eksekusi Bertahap (Atomic Execution)

Prinsip utama: **Sedikit tapi akurat.** Setiap giliran hanya mengerjakan 1 task kecil yang bisa langsung diverifikasi.

## Aturan Hemat Token
1. **Baca Seperlunya**: Hanya baca file yang langsung berkaitan dengan task saat ini. Dilarang scan seluruh repo jika tidak perlu.
2. **Edit Terarah (Diff Minimal)**: Ubah bagian kode yang diperlukan saja. Jangan menulis ulang seluruh file besar jika hanya mengubah 1 fungsi.
3. **1 Task per Giliran**: Jika user meminta fitur besar, pecah menjadi beberapa langkah lalu kerjakan langkah pertama atau yang diminta saja.
4. **Output Ringkas**: Setelah selesai mengedit, jawab maksimal 3-5 baris:
   - File apa yang diubah/dibuat.
   - Cara mengecek/menjalankannya.
   - Task selanjutnya apa.
5. **Jangan Over-Engineering**: Ikuti PRD & konvensi proyek. Jangan menambah library baru tanpa alasan kuat.

## Checklist Sebelum Mulai
- Pastikan tahu file targetnya.
- Pastikan tidak keluar dari scope `PRD.md`.
- Jika perlu ubah lebih dari 3 file sekaligus, beri tahu user daftar filenya dulu secara singkat.
