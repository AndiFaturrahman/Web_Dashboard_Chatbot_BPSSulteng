# 🏛️ System Architecture — BPS Sulteng Insight AI (STATIX Web Next.js)

```text
[ Frontend: Next.js 15 App Router + Tailwind CSS + Framer Motion ]
         │                                       │
         │ REST API (Port 8000 / Fallback)       │ HTTPS POST /api/v1/chat
         ▼                                       ▼
[ Local Analytics Backend: FastAPI ]    [ Production AI Chatbot Gateway ]
  ├── Precomputed ML Models (.json)       (bps-ai-backend.vercel.app)
  ├── Redis / In-Memory Cache Layer       ├── Gemini LLM + RAG (ChromaDB)
  └── AI Insight Engine (Gemini SDK)      └── Official BPS Citations
         │
         ▼
[ Official BPS Web API & Baseline Dataset ]
  - Domain 7200 (Provinsi Sulawesi Tengah)
  - 13 Sub-Domain Kabupaten & Kota (7201–7212, 7271)
  - Domain 0000 (BPS Pusat Nasional)
  - Key: <BPS_API_KEY via .env>
```

## Security & Reliability
1. **Server-Side API Key**: `BPS_API_KEY` dan `GEMINI_API_KEY` hanya disimpan di environment backend (`.env`), tidak pernah terekspos ke browser client.
2. **24-Hour Smart Cache**: Data publikasi BPS bersifat bulanan/tahunan, sehingga di-cache (TTL 86400 detik) untuk latensi rendah.
3. **Resilience & Offline Fallback Strategy**: Frontend `lib/api.ts` menerapkan `AbortSignal.timeout(3000)` dan otomatis beralih ke dataset baseline lokal (`lib/ml_data.ts`) apabila backend lokal tidak dijalankan atau server eksternal sedang pemeliharaan.
