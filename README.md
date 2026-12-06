# Awesome MCP Servers — Workspace Dokumentasi (Bahasa Indonesia)

Repositori ini merupakan ringkasan dokumentasi **Model Context Protocol (MCP) Servers** dan catatan proyek pribadi dalam **Bahasa Indonesia**, dirapikan agar ringan, mudah dibaca, dan hanya menyimpan struktur folder serta file Markdown (`.md`).

---

## Apa itu MCP (Model Context Protocol)?

**[Model Context Protocol (MCP)](https://modelcontextprotocol.io/)** adalah protokol terbuka yang memungkinkan model AI berinteraksi secara aman dengan sumber daya lokal maupun layanan cloud melalui server terstandarisasi — mulai dari akses file, database, browser automation, desain vektor/presentasi, CAD 3D, hingga integrasi API pihak ketiga.

---

## Struktur Folder Workspace

| Folder / File | Keterangan |
| :--- | :--- |
| [README.md](./README.md) | Panduan utama & daftar ringkas MCP Server dalam Bahasa Indonesia |
| [linkedln/README.md](./linkedln/README.md) | Kurasi portofolio GitHub (`Boerhan06`) & proyek lokal siap pasang untuk LinkedIn |
| [concat/README.md](./concat/README.md) | Catatan alur kerja dan aset editing video dengan Concat |
| `vectorcraft/` | Proyek desain grafis vektor (file biner diabaikan oleh `.gitignore`) |
| `figcraft/` | Proyek desain slide presentasi & UI (file biner diabaikan oleh `.gitignore`) |

---

## Daftar MCP Server yang Digunakan

### 1. Desain, Kreatif & Multimedia
- **VectorCraft** — Desain ilustrasi vektor, poster, dan tipografi langsung via MCP/CLI.
- **FigCraft** — Pembuatan slide presentasi, UI design, dan export PDF/PNG.
- **SolidCraft** — Pemodelan 3D CAD mekanik (contoh: chassis robot Line Follower).
- **Concat** — Editing video timeline, transisi, dan export otomatis.
- **CapCut (VectCutAPI)** — Otomasi pembuatan draft video & subtitle CapCut.

### 2. Pengembangan Web, Kode & Database
- **GitHub MCP** — Manajemen repository, pencarian kode, issue, dan pull request.
- **Playwright MCP** — Otomasi browser, pengujian UI, dan pengambilan screenshot halaman web.
- **PostgreSQL MCP** — Query dan eksplorasi database PostgreSQL secara langsung.
- **Context7 MCP** — Pengambilan dokumentasi library/framework versi terbaru secara real-time.
- **Shadcn MCP** — Pencarian dan pemasangan komponen UI shadcn/ui.

### 3. Otomasi & Integrasi Layanan
- **Zapier MCP** — Menghubungkan agen AI ke ribuan aplikasi eksternal (LinkedIn, Gmail, Notion, Slack, dll.).
- **Vercel MCP** — Deployment, monitoring log, environment variable, dan manajemen proyek Vercel.

---

## Kebijakan `.gitignore` Repositori Ini

Repositori ini sengaja diatur agar tetap sangat ringan saat di-push ke GitHub:
- Hanya melacak **struktur folder**, **`.gitignore`**, dan file **Markdown (`.md`)** berbahasa Indonesia.
- Semua file biner/desain besar (`.vectorcraft`, `.figcraft`, `.png`, `.pdf`, `.mp4`, dll.) serta file README terjemahan bahasa lain otomatis diabaikan.

---

## Referensi Resmi
- Dokumentasi resmi MCP: [modelcontextprotocol.io](https://modelcontextprotocol.io/)
- Direktori global upstream: [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)
- Katalog klien & server MCP: [glama.ai/mcp/servers](https://glama.ai/mcp/servers)
