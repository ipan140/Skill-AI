# Paket Skill AI & PRD Hemat Token

Koleksi **skill** dan **template** ini dirancang agar saat kamu membuat aplikasi dengan AI (Antigravity, Claude Code, Cursor, dll.), AI bekerja **lebih fokus, tidak halusinasi, dan tidak boros token**.

## Struktur Folder

```text
skill and Prd/
├── README.md
├── AGENTS.md                 # Entry point utama di root proyek (lintas-AI)
├── PROMPTS_AI_GENERAL.md     # System prompt universal (Gemini, Claude, OpenAI, Ollama)
├── ATURAN_DEVELOPMENT.md     # Ringkasan aturan masa development
├── MCP_HEMAT_TOKEN.md        # Panduan & aturan hemat token saat sambung MCP
├── rules/                    # Aturan modular (mudah diedit & dipilih per proyek)
│   ├── tech-stack.md         # Tech stack & library (ubah sesuai proyek)
│   ├── security.md           # Keamanan wajib
│   ├── code-quality-dry.md   # DRY, error handling, performa & DB
│   ├── git-workflow.md       # Branch, commit & review
│   ├── ui-ux.md              # Komponen, responsivitas & aksesibilitas
│   └── testing.md            # Standar unit/E2E test & reproduksi bug
├── skills/                   # Workflow AI modular (on-demand SKILL.md)
│   ├── prd-hemat-token/
│   ├── eksekusi-bertahap/
│   ├── debug-hemat-token/
│   ├── memory-konteks/
│   ├── security-review/
│   ├── dry-refactor/
│   ├── testing-cepat/
│   ├── git-commit/
│   └── mcp-hemat-token/
└── templates/                # File siap salin ke proyek baru
    ├── .aiignore             # Rename ke .cursorignore / .codeiumignore / .clineignore / .gitignore
    ├── PRD_TEMPLATE.md
    └── PROJECT_STATUS_TEMPLATE.md
```

## Alur Kerja Hemat Token (Rekomendasi)

1. **Mulai dari PRD Ringkas**: Gunakan skill `prd-hemat-token` untuk membuat `PRD.md` dari ide aplikasimu (target < 150 baris).
2. **Kerjakan Per Fitur Kecil**: Gunakan skill `eksekusi-bertahap`. Minta AI mengerjakan **1 task kecil per giliran**, jangan langsung "buatkan seluruh aplikasi".
3. **Update Status Proyek**: Setiap selesai 1 milestone, gunakan skill `memory-konteks` untuk memperbarui `PROJECT_STATUS.md`.
4. **Pindah Chat Jika Sudah Panjang**: Saat percakapan mulai panjang/lambat, buka chat baru dan cukup berikan `PRD.md` + `PROJECT_STATUS.md`.
5. **Saat Ada Bug**: Gunakan skill `debug-hemat-token` (kirim hanya pesan error + file terkait, bukan seluruh log/proyek).

## Cara Pasang di Agent / Harness

| Agent / Harness | Cara Pasang (Salin dari Repo Ini) |
|---|---|
| **Antigravity (AG)** | Taruh `AGENTS.md` di root proyek; salin folder `skills/*` ke `.agents/skills/` |
| **OpenCode** | Taruh `AGENTS.md` di root proyek; salin folder `skills/*` ke `.opencode/skills/` (atau `~/.config/opencode/skills/` untuk global) |
| **Claude Code** | Salin `AGENTS.md` menjadi `CLAUDE.md` di root proyek; salin `skills/*` ke `.claude/skills/` |
| **Cursor** | Salin `AGENTS.md` ke root proyek (atau `.cursor/rules/`); salin `templates/.cursorignore` ke `.cursorignore` |
| **Codex / Copilot** | Taruh `AGENTS.md` di root proyek (atau `.github/copilot-instructions.md` untuk Copilot) |
| **Gemini / ChatGPT / Ollama** | Copy-paste isi `PROMPTS_AI_GENERAL.md` ke Gems / Custom Instructions / `Modelfile` |

> Untuk **MCP** di harness (OpenCode, AG, Claude Code, Cursor), aktifkan server seperlunya saja dan ikuti aturan di `MCP_HEMAT_TOKEN.md`.
