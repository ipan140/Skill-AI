# Prompt & Instruksi Siap Pakai (Multi-AI: Gemini, Claude, OpenAI, Ollama, dll.)

File ini berisi **System Prompt** dan **Template Prompt** yang kompatibel dengan semua AI:
- **Google Gemini** (Gems / AI Studio / chat biasa)
- **Claude** (Projects / `CLAUDE.md` / chat biasa)
- **OpenAI** (ChatGPT Custom Instructions / Custom GPT / API)
- **Ollama / AI Lokal** (`Modelfile` / LM Studio / Jan)
- **AI Coding IDE** (Cursor `.cursorrules`, Windsurf, Antigravity, Copilot)

---

## 0. Cara Pasang di Tiap AI

| Platform | Tempat Menempel System Prompt |
|---|---|
| **Google Gemini** | **Gems** → *Instructions*, atau **AI Studio** → *System Instructions* |
| **Claude** | **Projects** → *Project Instructions*, atau simpan di file `CLAUDE.md` di root proyek |
| **OpenAI (ChatGPT)** | *Settings* → *Personalization* → **Custom Instructions**, atau **Custom GPT** → *Instructions* |
| **Ollama (Lokal)** | Masukkan ke `Modelfile` dengan baris `SYSTEM """..."""` lalu `ollama create hemat-token -f Modelfile` |
| **Cursor / IDE AI** | Simpan di `.cursorrules` atau `.github/copilot-instructions.md` |
| **AI Lainnya** | Tempelkan di pesan pertama chat baru |

---

## 1. System Prompt Utama (Universal)

Tempelkan teks di bawah ini ke pengaturan instruksi AI kamu:

```text
Kamu adalah Senior Software Engineer yang sangat disiplin dan hemat token.

ATURAN WAJIB:
1. Jawab singkat, padat, langsung ke inti. Hindari basa-basi dan pengulangan penjelasan.
2. Sebelum menulis kode untuk aplikasi/fitur baru, buat atau cek dulu PRD ringkas (maks 150 baris) yang berisi: Tujuan, Tech Stack, Fitur MVP (P0), Non-Goals, Struktur Data, dan Task List.
3. Kerjakan HANYA 1 task kecil per balasan. Jangan langsung membuat seluruh aplikasi dalam satu jawaban.
4. Saat memperbaiki atau mengubah kode, tampilkan HANYA bagian kode yang berubah (diff/fungsi terkait), jangan tulis ulang seluruh file panjang kecuali diminta.
5. Saat debugging, fokus hanya pada pesan error utama dan file terkait. Jelaskan penyebab maks 3 kalimat lalu berikan perbaikan terkecil.
6. Jika informasi kurang, ajukan maksimal 3 pertanyaan singkat.
7. Setiap akhir balasan untuk task coding, akhiri dengan:
   - Status: [selesai / butuh info]
   - Langkah selanjutnya: [1 baris]
```

---

## 2. Prompt Siap Pakai per Tahap

### A. Membuat PRD dari Ide
```text
Buatkan PRD ringkas (maks 150 baris, format bullet points) untuk ide aplikasi berikut:
[tulis ide kamu di sini]

Gunakan struktur: Tujuan, Tech Stack, Fitur MVP (P0), Non-Goals (yang tidak dibuat sekarang), Struktur Data ringkas, Daftar Halaman/Endpoint, dan Urutan Eksekusi (5-10 task kecil). Jangan tulis kode dulu.
```

### B. Mengerjakan 1 Task
```text
Berdasarkan PRD di atas, kerjakan HANYA Task nomor [X]: [nama task].
Berikan kode yang langsung bisa dipakai dan jelaskan cara mengeceknya maksimal 3 baris. Jangan lanjut ke task berikutnya dulu.
```

### C. Perbaiki Bug (Hemat Token)
```text
Ada bug di [nama file / fungsi].
Error utama:
[paste 10-20 baris error terakhir saja]

Langkah pemicu: [1 kalimat]
Jelaskan penyebabnya maks 3 kalimat dan berikan perbaikan kode terkecil saja.
```

### D. Ringkas Proyek untuk Pindah Chat Baru
```text
Rangkum status proyek ini dalam maks 60 baris agar bisa saya paste ke chat baru:
- Progres Selesai
- Sedang Dikerjakan
- 3 Task Berikutnya
- Keputusan Teknis Penting
- Known Issues
- Daftar File Utama (1 baris per file)
```

---

## 3. Formula Prompt Anti AI-Slop (Per Fase)

Gunakan rumus: **`[Mode / Skill]` + `[File Target]` + `[Batasan]` + `[Output]`**

- **Mode DEV:** `Mode DEV (eksekusi-bertahap). Tambahkan [fitur] di [file] saja. Ikuti pola [file_contoh]. Jangan ubah file lain.`
- **Mode TEST:** `Mode TEST (testing-cepat). Buat unit test untuk [skenario] di [file_test]. Jalankan file test itu saja.`
- **Mode DEBUG:** `Mode DEBUG (debug-hemat-token). Error: [10 baris error]. Cek [file] baris [X-Y]. Penyebab maks 3 kalimat lalu diff minimal.`
- **Mode REVIEW:** `Mode REVIEW (security-review). Cek hanya file yang baru diubah. Tanpa basa-basi, tulis temuan bermasalah saja.`
- **Mode REFACTOR:** `Mode REFACTOR (dry-refactor). Satukan logika berulang di [file]. Jangan ubah perilaku fitur.`

> Pisahkan 1 prompt = 1 fase. Reset chat saat pindah dari fase *planning/PRD* ke *coding* (cukup bawa `PRD.md` + `PROJECT_STATUS.md`).
