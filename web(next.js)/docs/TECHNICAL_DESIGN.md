# 📘 Technical Design Document (TDD)
## STATIX Web — Dashboard Statistik & AI Predictive Analytics BPS Provinsi Sulawesi Tengah (Versi Next.js)

**Repositori:** `https://github.com/AndiFaturrahman/Web_Dashboard_Chatbot_BPSSulteng`  
**Direktori Sistem:** `web(next.js)/`  
**Domain Data:** BPS Provinsi Sulawesi Tengah (`7200`) — 13 Kabupaten/Kota + Tolok Ukur Nasional (`0000`)

---

## 1. Ringkasan Eksekutif & Tujuan Sistem

**STATIX Web (versi Next.js)** adalah aplikasi portal analitik statistik daerah dan kecerdasan buatan berbasis web untuk **Badan Pusat Statistik (BPS) Provinsi Sulawesi Tengah**. Sistem ini mengintegrasikan:
1. **Dashboard Indikator Makro & Sektoral** untuk 13 Kabupaten/Kota (PDRB, IPM, Kemiskinan, Kependudukan, Pengangguran Terbuka/TPT, Inflasi, dan Nilai Tukar Petani/NTP) beserta pembanding Nasional.
2. **Peta Tematik Spasial Interaktif** berbasis vektor SVG untuk memvisualisasikan disparitas dan distribusi capaian antarwilayah.
3. **Empat Modul AI Predictive Analytics** (Time Series Forecasting 2026–2030, K-Means Regional Clustering + 2D PCA, Isolation Forest Anomaly Detection, dan Policy What-If Simulator).
4. **STATIX BPS AI Assistant 2.0** (*Floating Chatbot*) yang terhubung ke layanan RAG + LLM produksi untuk menjawab pertanyaan statistik sekaligus menampilkan kartu metrik (*KeyCards*), grafik dinamis (*Bar / Line / Pie %*), dan sitasi resmi BPS.

Sistem dirancang dengan arsitektur **Resilient Fullstack**: dapat berjalan berpasangan dengan backend lokal **FastAPI**, sekaligus tetap berfungsi **standalone** saat presentasi/demo berkat *seamless client-side fallback* (`lib/ml_data.ts`) dan koneksi langsung ke gateway chatbot produksi.

---

## 2. Arsitektur Sistem & Aliran Data

### 2.1 Diagram Arsitektur Komponen

```mermaid
flowchart TD
    User["Pengguna / Presenter / Pengambil Kebijakan"] --> NextFE["Frontend: Next.js 15 App Router (Tailwind CSS + Framer Motion)"]

    NextFE -->|"GET/POST /api/* (Timeout 3s)"| FastAPI["Local Analytics Backend: FastAPI + Uvicorn (Port 8000)"]
    NextFE -->|"Fallback Otomatis jika Backend Offline"| LocalFallback["Client Fallback Engine (lib/api.ts + lib/ml_data.ts)"]
    NextFE -->|"HTTPS POST /api/v1/chat"| ProdChat["Production AI Chatbot Gateway (bps-ai-backend.vercel.app)"]

    FastAPI --> Cache["TTL Cache Layer (24h / In-Memory)"]
    FastAPI --> MLService["ML Service (app/services/ml_service.py)"]
    FastAPI --> BPSService["BPS Service (app/services/bps_service.py)"]

    MLService --> ModelsJSON["Precomputed ML JSON Models (forecast, kmeans, anomaly, policy)"]
    MLPipeline["Offline ML Pipeline (ml-pipeline/src/train_models.py)"] -->|"Generate & Export"| ModelsJSON

    ProdChat -->|"Fallback Lokal"| ChatFallback["Chatbot Heuristic Fallback (FloatingChatbot.tsx)"]
```

### 2.2 Aliran Request & Strategi Resilience

```mermaid
sequenceDiagram
    participant U as User Browser
    participant FE as Next.js Frontend (lib/api.ts)
    participant BE as FastAPI Local (:8000)
    participant FB as Local Fallback (ml_data.ts)
    participant AI as Vercel RAG Gateway

    U->>FE: Buka halaman /forecasting atau /dashboard
    FE->>BE: Fetch GET /api/ml/forecast (timeout 3000 ms)
    alt Backend Lokal Aktif
        BE-->>FE: JSON dari ml_service / bps_service
    else Backend Offline / Timeout
        FE->>FB: Ambil data precomputed dari ML_FORECAST_DATA
        FB-->>FE: JSON identik (Seamless Fallback)
    end
    FE-->>U: Render Grafik SVG Interaktif + Narasi AI

    U->>FE: Kirim pertanyaan di FloatingChatbot
    FE->>AI: POST https://bps-ai-backend.vercel.app/api/v1/chat
    alt Gateway Aktif
        AI-->>FE: response_text + citations
    else Gateway Gagal / Offline
        FE-->>FE: Bangun fallbackText + KeyCards + Multi-Chart
    end
    FE-->>U: Tampilkan jawaban + Widget Grafik (Bar/Line/Pie)
```

---

## 3. Technology Stack

| Lapisan | Teknologi | Versi (Terverifikasi) | Peran dalam Sistem |
| :--- | :--- | :--- | :--- |
| **Frontend Framework** | Next.js (App Router) | `^15.1.0` | Routing 12 halaman, SSR/CSR hybrid, optimasi bundling |
| **UI Library** | React & React DOM | `^18.3.1` | Komponen interaktif & state management UI |
| **Bahasa Frontend** | TypeScript | `^5.6.3` | Type-safety kontrak data API (`types/index.ts`) |
| **Styling** | Tailwind CSS + `clsx` + `tailwind-merge` | `^3.4.15` | Design system oranye-putih BPS, glassmorphism, responsive layout |
| **Animasi & Ikon** | Framer Motion & Lucide React | `^11.11.11` / `^0.454.0` | Transisi UI dan ikonografi konsisten |
| **Backend Framework** | FastAPI + Uvicorn | `0.115.0` / `0.31.0` | REST API analytics gateway & dokumentasi OpenAPI |
| **Validasi Skema** | Pydantic | `2.9.2` | Validasi payload request (`PolicySimRequest`, `AiInsightRequest`) |
| **AI SDK** | `google-genai` | `0.3.0` | Integrasi model Gemini (`gemini-2.5-flash`) di `gpt_insight.py` |
| **Data & ML Pipeline** | Pandas & NumPy | `2.2.3` / `2.1.2` | Pengolahan dataset historis & generasi artefak JSON ML |
| **Visualisasi Grafik** | Custom Interactive SVG Components | Built-in | 7 komponen grafik interaktif ringan tanpa ketergantungan library berat |

---

## 4. Peta Fitur & Struktur Halaman (12 Routes App Router)

Seluruh halaman dibungkus oleh `RootLayout` (`app/layout.tsx`) dengan `SidebarProvider`, `AppLayoutWrapper` (Navbar + Sidebar desktop *collapsible* + drawer mobile + `MobileBottomNav`), serta `FloatingChatbot` global.

| Kelompok Menu | Route | File Halaman | Fungsionalitas Utama |
| :--- | :--- | :--- | :--- |
| **Menu Utama** | `/` | `app/page.tsx` | Halaman beranda (*Hero Section*) & pengenalan portal STATIX BPS Sulteng |
| | `/dashboard` | `app/dashboard/page.tsx` | 6 KPI utama Sulteng, Tolok Ukur Nasional, Heatmap 13 wilayah, Radar 6 pilar, Donut pangsa ekonomi, AI Briefing |
| | `/peta` | `app/peta/page.tsx` | Peta tematik spasial interaktif 13 Kab/Kota (`InteractiveGeoMap`) dengan 5 switcher metrik: Pertumbuhan PDRB, Kemiskinan, IPM, PDRB, NTP |
| | `/ai-insight` | `app/ai-insight/page.tsx` | Studio ringkasan analisis otomatis per sektor (Morowali, Kota Palu, Donggala) via `AiInsightBox` |
| **AI Predictive Analytics** | `/forecasting` | `app/forecasting/page.tsx` | Proyeksi 2026–2030 untuk 6 indikator × 13 Kab/Kota lengkap dengan pita Confidence Interval 95% dan nilai MAPE |
| | `/clustering` | `app/clustering/page.tsx` | Tipologi wilayah K-Means (4 Cluster A/B/C/D) dengan filter interaktif & scatter plot proyeksi 2D PCA |
| | `/anomaly` | `app/anomaly/page.tsx` | Radar deteksi outlier statistik (`Isolation Forest`): menampilkan jumlah wilayah diperiksa (13), anomali terdeteksi (3), skor, penjelasan AI, dan rekomendasi |
| | `/simulator` | `app/simulator/page.tsx` | Simulator kebijakan *What-If* berbasis slider (Pendidikan, Infrastruktur, Proyek Industri, UMKM) dengan dampak real-time IPM, Kemiskinan, PDRB & SHAP breakdown |
| **Indikator BPS** | `/pdrb` | `app/pdrb/page.tsx` | Analisis PDRB nominal (Triliun Rp) & laju pertumbuhan ekonomi antardaerah |
| | `/ipm` | `app/ipm/page.tsx` | Analisis Indeks Pembangunan Manusia (IPM) & ketimpangan kualitas hidup |
| | `/kemiskinan` | `app/kemiskinan/page.tsx` | Analisis persentase kemiskinan & Nilai Tukar Petani (NTP) |
| | `/penduduk` | `app/penduduk/page.tsx` | Analisis demografi jumlah penduduk & Tingkat Pengangguran Terbuka (TPT) |

---

## 5. Arsitektur Komponen Frontend & Visualisasi

```text
web(next.js)/frontend/
├── app/                          # 12 route pages + layout.tsx + globals.css
├── components/
│   ├── ai/AiInsightBox.tsx       # Kartu ringkasan 5 bagian (summary, trend, best, lowest, recommendation)
│   ├── charts/                   # 7 komponen grafik SVG interaktif kustom:
│   │   ├── InteractiveAreaChart.tsx
│   │   ├── InteractiveBarChart.tsx
│   │   ├── InteractiveDonutChart.tsx
│   │   ├── InteractiveHeatmap.tsx
│   │   ├── InteractiveLineChart.tsx
│   │   ├── InteractiveRadarChart.tsx
│   │   └── InteractiveScatterQuadrant.tsx
│   ├── chatbot/FloatingChatbot.tsx # Widget STATIX 2.0 + ChatInteractiveChart (Bar/Line/Pie %)
│   ├── common/                   # AppLayoutWrapper, ClientOnly, SidebarContext
│   ├── footer/Footer.tsx
│   ├── hero/HeroSection.tsx
│   ├── kpi/                      # KpiCard.tsx, NationalCard.tsx
│   ├── map/                      # InteractiveGeoMap.tsx, SultengMap.tsx
│   ├── navbar/                   # Navbar.tsx, MobileBottomNav.tsx
│   └── sidebar/Sidebar.tsx       # Desktop collapsible sidebar + Mobile drawer
├── lib/
│   ├── api.ts                    # REST client + AbortSignal.timeout(3000) + offline fallback
│   ├── ml_data.ts                # Dataset fallback precomputed (forecast, cluster, anomaly, policy)
│   └── utils.ts                  # Utilitas className Tailwind
└── types/index.ts                # Kontrak interface TypeScript seluruh entitas data
```

### Fitur Kunci `FloatingChatbot.tsx` (STATIX BPS AI Assistant 2.0)
- **Riwayat Konteks Percakapan:** Mengirim hingga 8 pesan terakhir (`newMessages.slice(-8)`) ke endpoint `POST https://bps-ai-backend.vercel.app/api/v1/chat`.
- **Smart Visual Widget Generator (`generateVisualWidgets`):** Mendeteksi kata kunci indikator (*inflasi, ipm, kemiskinan, pdrb/ekonomi, pengangguran/tpt/penduduk*) dan otomatis merender:
  - **2 KeyCards** ringkasan angka kunci.
  - **ChatInteractiveChart** dengan tombol switcher langsung di dalam bubble chat (**Bar**, **Line**, **Pie %**).
- **Sitasi Sumber Resmi:** Menampilkan tautan referensi resmi BPS di bawah jawaban asisten.

---

## 6. Desain Backend API & Kontrak Data

Backend lokal terletak di `web(next.js)/backend/app/main.py` dengan konfigurasi CORS terbuka (`allow_origins=["*"]`) untuk kemudahan integrasi development & presentasi.

| Method & Path | Parameter / Payload | Sumber Data / Service | Output Utama |
| :--- | :--- | :--- | :--- |
| `GET /` | — | `main.py` | Metadata status layanan & daftar endpoint |
| `GET /api/dashboard` | — | `bps_service.get_dashboard_summary()` | `sulteng` (6 KPI) & `nasional` (6 tolok ukur) |
| `GET /api/regencies` | — | `bps_service.REGENCY_DATABASE` | Array 13 `Regency` (`Kode` `7201`–`7212`, `7271`) |
| `GET /api/ml/forecast` | `kode`, `indicator` | `ml_service.get_forecast()` → `forecast_models.json` | Data historis 2015–2025, prediksi 2026–2030, `mape`, `confidence_level` |
| `GET /api/ml/clusters` | — | `ml_service.get_all_clusters()` → `kmeans_clusters.json` | `cluster_definitions` (4 cluster) & `regions` (`pca_x`, `pca_y`, indikator) |
| `GET /api/ml/anomalies` | — | `ml_service.get_all_anomalies()` → `anomaly_results.json` | `total_checked` (13), `anomalies_detected` (3), daftar temuan & rekomendasi |
| `POST /api/ml/simulate-policy` | `PolicySimRequest` | `ml_service.simulate_policy()` → `policy_simulator.json` | `baseline`, `simulated`, `shap_breakdown`, `ai_narrative` |
| `POST /api/ai-insight` | `AiInsightRequest` | `main.py` / `gpt_insight.py` | JSON 5 kunci: `summary`, `trend`, `best_region`, `lowest_region`, `recommendation` |

---

## 7. Desain Pipeline Machine Learning & Ekonometrika

Artefak model dihasilkan oleh skrip pelatihan offline `ml-pipeline/src/train_models.py` dari dataset terkurasi `ml-pipeline/data/processed/master_dataset.csv` (periode 2015–2025 untuk 13 Kabupaten/Kota), lalu diekspor ke `web(next.js)/backend/app/models/*.json` dan disinkronkan ke `web(next.js)/frontend/lib/ml_data.ts`.

### 7.1 Time Series Forecasting (2026–2030)
- **Cakupan:** 13 wilayah × 6 indikator (`PDRB_Triliun`, `IPM`, `Kemiskinan_Persen`, `Pengangguran_Persen`, `Penduduk_Ribu`, `Inflasi_Persen`).
- **Metodologi:** Regresi tren historis dengan batas pengaman domain (*boundary protections*: kemiskinan $\ge 3.5\%$, pengangguran $\ge 1.5\%$, IPM $\in [50.0, 92.0]$, PDRB $\ge 1.0\text{ T}$).
- **Evaluasi & Ketidakpastian:** Menghitung *in-sample* **MAPE** dan interval kepercayaan **95%** ($Z = 1.96$) berdasarkan *standard error* residual dan jarak tahun proyeksi terhadap rata-rata tahun historis.

### 7.2 Regional Clustering (4 Cluster Sosio-Ekonomi + 2D PCA)
Mengelompokkan 13 Kabupaten/Kota menjadi 4 tipologi pada data tahun terbaru:
- **Cluster A (Industri Hilirisasi):** Kab. Morowali (`7203`), Kab. Morowali Utara (`7212`).
- **Cluster B (Pusat Perkotaan & Jasa Modern):** Kota Palu (`7271`).
- **Cluster C (Agraris & Maritim Unggulan):** Kab. Banggai (`7201`), Kab. Parigi Moutong (`7208`), Kab. Poso (`7204`).
- **Cluster D (Prioritas Akselerasi Pembangunan):** Kab. Donggala, Tojo Una-Una, Banggai Kepulauan, Banggai Laut, Tolitoli, Buol, dan Sigi.

### 7.3 Anomaly Detection (Isolation Forest)
- **Konfigurasi:** `Isolation Forest (Contamination=0.20)` memeriksa seluruh 13 entitas wilayah.
- **Temuan Utama:** Terdeteksi **3 wilayah anomali** (*outlier* signifikan maupun disparitas spasial):
  1. **Kabupaten Morowali (`7203`)** — Pertumbuhan PDRB `+24.85%` (anomali positif ekstrem > 3 standar deviasi akibat smelter nikel, skor `-0.84`).
  2. **Kabupaten Morowali Utara (`7212`)** — Pertumbuhan Ekonomi `+21.40%` berturut-turut (skor `-0.76`).
  3. **Kabupaten Donggala (`7205`)** — Tingkat Kemiskinan `16.48%` meski berbatasan langsung dengan Kota Palu (disparitas spasial, skor `-0.58`).

### 7.4 Policy Impact Simulator (What-If Ekonometrik + SHAP Breakdown)
Menghitung perubahan proyeksi terhadap baseline provinsi (`IPM = 71.38`, `Kemiskinan = 11.77%`, `Pertumbuhan PDRB = 11.91%`) berdasarkan 4 parameter intervensi:
- `edu_invest_miliar` (Rp 20–150 Miliar)
- `infra_invest_miliar` (Rp 50–300 Miliar)
- `industry_projects` (proyek hilirisasi)
- `umkm_assistance_units` (unit bantuan UMKM)

Setiap perubahan dipecah ke dalam kontribusi persentase per faktor (`shap_breakdown`) serta dirangkai menjadi narasi kebijakan otomatis (`ai_narrative`).

---

## 8. Keamanan, Keandalan & Strategi Fallback

1. **Perlindungan Kredensial:** Kunci API (`GEMINI_API_KEY`, `BPS_API_KEY`) dibaca melalui variabel lingkungan server (`os.environ.get`) dan tidak pernah ditanam pada kode frontend browser.
2. **Batas Waktu Jaringan & Graceful Degradation:** Seluruh panggilan dari `lib/api.ts` ke endpoint ML menggunakan `AbortSignal.timeout(3000)`. Apabila backend lokal tidak aktif atau mengalami keterlambatan > 3 detik, aplikasi otomatis menampilkan data dari `lib/ml_data.ts` tanpa layar error.
3. **Caching Backend:** Modul `app/cache/redis_cache.py` menyediakan TTL cache 24 jam (`86400` detik) untuk ringkasan dashboard agar respons cepat.

---

## 9. Panduan Instalasi & Alur Demo Presentasi

### 9.1 Langkah Clone & Jalankan
```bash
# 1. Clone repositori
git clone https://github.com/AndiFaturrahman/Web_Dashboard_Chatbot_BPSSulteng.git
cd Web_Dashboard_Chatbot_BPSSulteng

# 2. Jalankan Frontend Next.js (sudah siap demo standalone)
cd "web(next.js)/frontend"
npm install
npm run dev
# Akses di http://localhost:3000

# 3. (Opsional) Jalankan Backend FastAPI di terminal lain
cd "web(next.js)/backend"
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### 9.2 Rekomendasi Alur Demo Presentasi (5–7 Menit)
1. **Beranda (`/`) & Dashboard Eksekutif (`/dashboard`):** Tunjukkan 6 KPI utama Sulawesi Tengah vs Nasional, Heatmap 13 Kabupaten/Kota, dan Spider Radar 6 pilar.
2. **Peta Interaktif (`/peta`):** Klik switching metrik (Pertumbuhan PDRB → Kemiskinan → IPM) lalu klik node **Morowali** dan **Donggala** untuk memperlihatkan kontras ketimpangan wilayah.
3. **AI Predictive Analytics (`/forecasting`, `/clustering`, `/anomaly`):** Perlihatkan proyeksi 2030 dengan Confidence Interval 95%, pengelompokan 4 cluster PCA, dan deteksi anomali Morowali vs Donggala.
4. **Simulator Kebijakan (`/simulator`):** Geser slider anggaran pendidikan & infrastruktur untuk mendemonstrasikan perubahan instan IPM, kemiskinan, dan *SHAP breakdown*.
5. **STATIX AI Assistant 2.0 (Floating Chatbot):** Klik tombol chat di kanan bawah, pilih chip *"📈 Tren Inflasi"* atau *"🥧 Share Kemiskinan %"*, lalu ubah tipe grafik di dalam balasan chat (**Bar → Line → Pie %**).
