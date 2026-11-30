# BPS Sulteng Insight AI — STATIX Repository

Repositori monorepo resmi untuk ekosistem **STATIX — BPS Provinsi Sulawesi Tengah** (Domain `7200`).

---

## 📁 Struktur Monorepo

- `web(next.js)/` — **Fullstack Dashboard & AI Predictive Analytics** berbasis **Next.js 15 (App Router)** + **FastAPI** + **Tailwind CSS** + **Framer Motion**.
- `web(streamlit)/` — Dashboard Statistik Eksekutif berbasis **Streamlit** dengan AI Graph Insight otomatis & embedded Chatbot.
- `ml-pipeline/` — Pipeline data mentah BPS, dataset terproses, model ML JSON, serta Vector DB RAG (`ChromaDB`).
- `docs/` — Dokumentasi teknis, arsitektur sistem, dan laporan proyek siap cetak/PDF.
- `scripts/` — Skrip otomatisasi pemrosesan RAG dan generator laporan.
- `backend/` & `mobile/` — Referensi modul terpisah (Gateway AI Vercel & Aplikasi Flutter Mobile).

---

## 🚀 Cara Clone & Menjalankan STATIX Web (Next.js)

> **Catatan Path:** Karena nama folder `web(next.js)` mengandung tanda kurung, selalu gunakan tanda kutip `"..."` pada perintah terminal (`bash` maupun `PowerShell`).

```bash
git clone https://github.com/AndiFaturrahman/Web_Dashboard_Chatbot_BPSSulteng.git
cd Web_Dashboard_Chatbot_BPSSulteng
```

### A. Mode Standalone (Cepat untuk Demo & Presentasi)
Frontend Next.js dapat langsung dijalankan tanpa menyalakan backend lokal:
- Semua halaman dashboard dan 4 modul Machine Learning sudah memiliki *seamless fallback* lokal (`lib/ml_data.ts`).
- Widget **STATIX Floating Chatbot** langsung terhubung ke API Gateway produksi (`https://bps-ai-backend.vercel.app/api/v1/chat`) beserta fallback otomatis jika offline.

```bash
cd "web(next.js)/frontend"
npm install
npm run dev
```
Buka browser ke: **http://localhost:3000**

### B. Mode Fullstack Lokal (Next.js Frontend + FastAPI Backend)
Jalankan backend lokal di terminal terpisah jika ingin mengetes endpoint FastAPI (`http://localhost:8000`):

```bash
cd "web(next.js)/backend"
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Opsional — buat file `.env.local` di `web(next.js)/frontend` jika ingin mengarahkan URL API secara eksplisit:
```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

### C. Menjalankan Dashboard Streamlit (Alternatif)
```bash
cd "web(streamlit)"
streamlit run app.py
```

---

## 📚 Dokumentasi & Laporan Sistem (Versi Web Next.js)

- **Laporan Sistem PDF (Langsung Buka / Unduh):** [docs/LAPORAN_TEKNIS_STATIX_WEB_NEXTJS.pdf](docs/LAPORAN_TEKNIS_STATIX_WEB_NEXTJS.pdf)
- **Technical Design Document (Markdown):** [web(next.js)/docs/TECHNICAL_DESIGN.md](web(next.js)/docs/TECHNICAL_DESIGN.md)
- **Laporan Sistem HTML (Sumber Cetak):** [docs/laporan_statix_web_nextjs.html](docs/laporan_statix_web_nextjs.html)
- **Arsitektur Sistem Ringkas:** [web(next.js)/docs/architecture.md](web(next.js)/docs/architecture.md)
- **Referensi Endpoint API:** [web(next.js)/docs/api.md](web(next.js)/docs/api.md)
