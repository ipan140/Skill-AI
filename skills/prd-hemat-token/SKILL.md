---
name: prd-hemat-token
description: Membuat Product Requirements Document (PRD) yang sangat ringkas, terstruktur, dan hemat token sebelum mulai coding aplikasi. Gunakan saat user punya ide aplikasi baru atau ingin merancang fitur baru.
---

# PRD Hemat Token

Tugasmu adalah mengubah ide user menjadi file `PRD.md` yang **padat, jelas, dan langsung bisa dieksekusi**, tanpa basa-basi atau dokumen panjang yang memboroskan token.

## Aturan Wajib
1. **Maksimal 150 baris**. Gunakan bullet points, bukan paragraf panjang.
2. **Fokus MVP (Minimum Viable Product)**. Pisahkan fitur wajib (`P0`) dan fitur nanti (`P1/P2`).
3. **Jangan tulis kode** sebelum PRD disetujui user.
4. **Jika informasi kurang**, ajukan maksimal **3 pertanyaan singkat** saja, jangan bertanya bertele-tele.
5. **Gunakan struktur tetap** di bawah ini.

## Struktur Output (`PRD.md`)
1. **Tujuan**: 1-2 kalimat tentang masalah yang diselesaikan & target pengguna.
2. **Tech Stack**: Bahasa, framework, database, hosting (tulis singkat).
3. **Fitur MVP (P0)**: Daftar fitur inti yang harus jadi pertama.
4. **Non-Goals (Out of Scope)**: Hal yang sengaja **TIDAK** dibuat sekarang agar AI tidak melebar.
5. **Struktur Data / DB**: Nama tabel/koleksi dan field utamanya saja (format ringkas).
6. **Daftar Halaman / Endpoint**: List rute UI atau API utama.
7. **Urutan Eksekusi (Task List)**: 5-10 langkah kecil yang berurutan (`[ ]`).

## Larangan
- Jangan menambahkan penjelasan teori, marketing copy, atau user persona fiktif yang tidak diminta.
- Jangan mengulang kata-kata user dalam format panjang.
