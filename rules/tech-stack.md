# Aturan Tech Stack (Edit Sesuai Proyek)

> Pisahkan file ini agar aturan teknis proyek mudah diganti tanpa mengubah aturan global lainnya.

## Stack Aktif
- **Bahasa**: `[contoh: TypeScript / Python / Dart]`
- **Frontend**: `[contoh: Next.js + Tailwind / Flutter]`
- **Backend / API**: `[contoh: Next.js API Routes / Express / FastAPI]`
- **Database / ORM**: `[contoh: PostgreSQL + Prisma / Supabase]`
- **Testing / Lint**: `[contoh: Vitest / ESLint / Prettier]`

## Library yang Diizinkan
- Validasi: `[contoh: Zod / Pydantic]`
- State / Fetching: `[contoh: Zustand / TanStack Query]`

## Dilarang / Hindari
- Jangan menambah library baru tanpa persetujuan user.
- Jangan pakai `any` (TypeScript) atau menonaktifkan tipe/linter dengan `@ts-ignore`.
- Jangan mencampur pola lama dan baru (ikuti versi framework yang terpasang di `package.json`).
