---
name: memory-konteks
description: Membuat atau memperbarui ringkasan status proyek (PROJECT_STATUS.md) agar AI tetap paham progres aplikasi tanpa harus membaca ulang seluruh percakapan atau kode. Gunakan saat menyelesaikan milestone atau sebelum membuka chat baru.
---

# Memory Konteks Proyek

Agar token tidak habis karena konteks chat yang terlalu panjang, simpan status proyek saat ini ke dalam `PROJECT_STATUS.md`.

## Aturan Penulisan
1. **Maksimal 60 baris**. Ganti isi lama, jangan terus menumpuk riwayat panjang (append).
2. Hanya catat informasi yang dibutuhkan AI **berikutnya** untuk lanjut bekerja.
3. Sertakan:
   - **Progres Selesai**: Daftar fitur yang sudah beres & teruji.
   - **Sedang Dikerjakan**: Task aktif saat ini.
   - **Task Berikutnya**: 3 langkah selanjutnya.
   - **Keputusan Teknis Penting**: Aturan/konvensi agar tidak dilanggar di chat baru.
   - **Masalah Terbuka (Known Issues)**: Bug/todo singkat jika ada.
   - **File Utama**: Daftar file penting beserta fungsinya (1 baris per file).

## Saat Memulai Chat Baru
Cukup instruksikan user untuk menyertakan `PRD.md` dan `PROJECT_STATUS.md`. AI langsung lanjut dari bagian **Sedang Dikerjakan / Task Berikutnya**.
