# 📡 BPS Sulteng Insight AI — Backend API Documentation

API service berbasis **FastAPI** (`web(next.js)/backend/app/main.py`) untuk menyajikan data indikator strategis Badan Pusat Statistik (BPS) Provinsi Sulawesi Tengah (Domain `7200`) serta 13 Kabupaten/Kota, dan hasil pemodelan Machine Learning.

---

## Base URL
- **Local Analytics Backend**: `http://localhost:8000`
- **Production Chatbot Gateway (FloatingChatbot)**: `https://bps-ai-backend.vercel.app`

---

## Endpoints Aktif (`web(next.js)/backend/app/main.py`)

### 1. Health Check & Service Info
`GET /`
- **Response**: Daftar status layanan dan endpoint aktif (`service`, `status`, `version`, `endpoints`).

### 2. Dashboard Executive Summary
`GET /api/dashboard`
- **Description**: Mengembalikan 6 KPI utama Sulawesi Tengah (`penduduk`, `ipm`, `kemiskinan`, `pengangguran`, `pertumbuhan_ekonomi`, `inflasi`) beserta tolok ukur Nasional.

### 3. Data 13 Kabupaten/Kota Sulawesi Tengah
`GET /api/regencies`
- **Description**: Mengembalikan array 13 wilayah (kode BPS `7201`–`7212` dan `7271`) lengkap dengan koordinat (`Lat`, `Lon`), `Penduduk_Ribu`, `PDRB_Triliun`, `Pertumbuhan_PDRB`, `IPM`, `Kemiskinan_Persen`, `Pengangguran_Persen`, dan `NTP`.

### 4. ML Time Series Forecasting (2026–2030)
`GET /api/ml/forecast?kode={kode}&indicator={indicator}`
- **Query Parameters**:
  - `kode` (default: `"7271"`): Kode wilayah BPS (`7201`–`7212`, `7271`).
  - `indicator` (default: `"PDRB_Triliun"`): `PDRB_Triliun`, `IPM`, `Kemiskinan_Persen`, `Pengangguran_Persen`, `Penduduk_Ribu`, `Inflasi_Persen`.
- **Response**: Data historis (2015–2025), prediksi 2026–2030 beserta `upper_bound`/`lower_bound` (95% CI), nilai `mape`, dan narasi insight.

### 5. ML Regional Clustering (K-Means + PCA)
`GET /api/ml/clusters`
- **Response**: Definisi 4 cluster (`cluster_definitions`) dan pemetaan 13 Kabupaten/Kota lengkap dengan koordinat proyeksi `pca_x`, `pca_y`, dan indikator utama.

### 6. ML Anomaly Detection (Isolation Forest)
`GET /api/ml/anomalies`
- **Response**: Ringkasan pemeriksaan 13 wilayah (`total_checked`, `anomalies_detected`, `model`) dan daftar wilayah anomali/normal beserta skor, tingkat severitas, penjelasan, dan rekomendasi kebijakan.

### 7. Policy Impact Simulator (What-If)
`POST /api/ml/simulate-policy`
- **Request Body**:
  ```json
  {
    "edu_invest_miliar": 50.0,
    "infra_invest_miliar": 100.0,
    "industry_projects": 5,
    "umkm_assistance_units": 1000
  }
  ```
- **Response**: Perbandingan `baseline` vs `simulated` (IPM, kemiskinan, pertumbuhan PDRB), `shap_breakdown`, `ai_narrative`, dan `disclaimer`.

### 8. AI Statistical Insight Generator
`POST /api/ai-insight`
- **Request Body**:
  ```json
  {
    "indicator": "PDRB",
    "region": "Kab. Morowali",
    "data_summary": {
      "Pertumbuhan": 24.85,
      "Sektor_Utama": "Industri Pengolahan"
    }
  }
  ```
- **Response**:
  ```json
  {
    "summary": "...",
    "trend": "...",
    "best_region": "...",
    "lowest_region": "...",
    "recommendation": "..."
  }
  ```

---

## Endpoint Terkait (Chatbot Eksternal & Rencana Ekspansi)
- **Production Chatbot RAG**: `POST https://bps-ai-backend.vercel.app/api/v1/chat` dengan payload `{ "query": "...", "history": [...] }`, mengembalikan `response_text` dan `citations`.
- **Rencana Modularisasi Router**: Struktur `app/routers/stats.py` disiapkan untuk perluasan endpoint tematik (`/api/pdrb?region_code=7200`, `/api/ipm`, `/api/population`, `/api/poverty`).
