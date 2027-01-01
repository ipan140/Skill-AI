---
name: mcp-hemat-token
description: Aturan pemanggilan tool MCP agar tetap hemat token dan aman. Gunakan saat harness/agent terhubung ke MCP server (database, GitHub, Figma, browser, filesystem).
---

# MCP Hemat Token

1. Gunakan MCP **hanya jika diperlukan** oleh task saat ini.
2. Selalu **batasi output** (`LIMIT 10-20`, filter folder/field spesifik, hindari `node_modules` / raw HTML penuh).
3. Jangan memanggil ulang MCP untuk data yang sudah ada di percakapan.
4. Ringkas hasil MCP; jangan menempel seluruh raw JSON/log panjang.
5. Wajib **minta konfirmasi user** sebelum aksi hapus/ubah data permanen.
