# Panduan & Aturan MCP Hemat Token

**MCP (Model Context Protocol)** memungkinkan AI terhubung langsung ke software/tool lain (misal: GitHub, Database, Figma, Filesystem, Browser, Notion, dll.).

> Catatan penting: MCP bisa **sangat boros token** jika terlalu banyak server aktif atau AI menarik data terlalu besar. Ikuti aturan di bawah ini.

---

## 1. Aturan Hemat Token Saat Menggunakan MCP
1. **Aktifkan Seperlunya**: Hanya nyalakan MCP server yang sedang dipakai untuk task ini. Matikan yang tidak relevan (setiap MCP menambah daftar tool ke konteks).
2. **Batasi Hasil Query / Output**:
   - Database: selalu gunakan `LIMIT` (misal `LIMIT 10-20`), jangan `SELECT *` tanpa batas.
   - Filesystem / Search: cari di folder spesifik, hindari `node_modules`, `dist`, `.git`.
   - API / Web / Browser: ambil bagian/selector yang dibutuhkan saja, bukan seluruh HTML/JSON.
3. **Sebutkan Tool dengan Jelas**: Jika tahu MCP mana yang harus dipakai, langsung sebutkan di prompt (agar AI tidak mencoba-coba tool lain).
4. **Hemat Round-Trip**: Minta AI menggabungkan informasi yang jelas dalam 1 langkah dan **jangan** memanggil ulang tool yang datanya sudah ada di chat.
5. **Keamanan**: Untuk aksi berbahaya (hapus data, push ke production, ubah database langsung), AI **wajib minta konfirmasi** dulu.

---

## 2. Contoh Konfigurasi MCP (Universal)

Sebagian besar AI/IDE yang mendukung MCP (Claude Desktop, Cursor, Antigravity, Gemini CLI, dll.) menggunakan format JSON serupa (`mcp.json` / `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "C:/path/ke/proyek"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ISI_TOKEN_DI_SINI"
      }
    }
  }
}
```

> Simpan token/API key hanya di konfigurasi lokal atau environment variable, jangan di-commit ke Git.

---

## 3. Aturan MCP untuk System Prompt (Copy-Paste)

Tambahkan blok ini ke system prompt kamu jika menggunakan MCP:

```text
ATURAN PENGGUNAAN MCP:
- Gunakan MCP hanya jika diperlukan oleh task saat ini.
- Selalu batasi ukuran data yang diambil (misal pakai LIMIT, filter spesifik, atau baca file terkait saja).
- Jangan memanggil ulang MCP untuk data yang sudah ada di konteks percakapan.
- Ringkas hasil dari MCP sebelum menjawab (jangan tempel seluruh raw JSON/log panjang).
- Minta konfirmasi user sebelum aksi yang menghapus atau mengubah data penting secara permanen.
```
