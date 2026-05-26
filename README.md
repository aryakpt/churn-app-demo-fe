# 🔮 Churn Predictor — Netlify + Hugging Face Spaces

Arsitektur pemisahan FE dan BE:

```
[Browser / Netlify]  ──HTTP POST──►  [Hugging Face Spaces / FastAPI]
   index.html                              main.py
   Vanilla JS                              PyTorch model
```

---

## 📁 Struktur Project

```
churn-app/
├── frontend/               → Deploy ke Netlify
│   ├── index.html          → UI utama
│   └── netlify.toml        → Konfigurasi Netlify
│
└── backend/                → Deploy ke Hugging Face Spaces
    ├── main.py             → FastAPI app
    ├── train_model.py      → Training model (dijalankan saat Docker build)
    ├── requirements.txt    → Python dependencies
    ├── Dockerfile          → Container untuk HF Spaces
    └── README.md           → Wajib ada (berisi metadata HF Space)
```

---

## 🚀 PROSEDUR DEPLOYMENT

### BAGIAN 1 — Deploy Backend ke Hugging Face Spaces

#### Langkah 1 — Buat akun Hugging Face
Daftar di https://huggingface.co (gratis)

#### Langkah 2 — Buat Space baru
1. Buka https://huggingface.co/new-space
2. Isi:
   - Space name: `churn-predictor-api` (bebas)
   - License: MIT
   - SDK: **Docker**  ← PENTING, pilih Docker bukan Gradio/Streamlit
3. Klik **Create Space**

#### Langkah 3 — Upload file backend
Ada 2 cara:

**Cara A — Lewat web UI (termudah):**
1. Di halaman Space, klik tab **Files**
2. Klik **Add file → Upload files**
3. Upload semua file dari folder `backend/`:
   - `main.py`
   - `train_model.py`
   - `requirements.txt`
   - `Dockerfile`
   - `README.md`
4. Klik **Commit changes**

**Cara B — Lewat Git:**
```bash
# Clone repo Space yang baru dibuat
git clone https://huggingface.co/spaces/USERNAME/churn-predictor-api
cd churn-predictor-api

# Copy semua file backend
cp -r /path/to/churn-app/backend/* .

# Push
git add .
git commit -m "Add FastAPI churn predictor"
git push
```

#### Langkah 4 — Tunggu build selesai
- HF Spaces otomatis build Docker image setelah file di-push
- Proses ~5-10 menit (karena install torch)
- Pantau di tab **Logs** di halaman Space
- Status berubah jadi hijau "Running" kalau berhasil

#### Langkah 5 — Catat URL API
URL Space kamu akan berbentuk:
```
https://USERNAME-churn-predictor-api.hf.space
```
Cek di: `https://USERNAME-churn-predictor-api.hf.space/docs`
Kalau muncul Swagger UI → backend berhasil ✅

---

### BAGIAN 2 — Deploy Frontend ke Netlify

#### Langkah 1 — Update API_URL di index.html
Buka `frontend/index.html`, cari baris ini:
```javascript
const API_URL = "https://USERNAME-SPACENAME.hf.space"; // ← GANTI INI
```
Ganti dengan URL HF Space kamu dari langkah di atas:
```javascript
const API_URL = "https://johndoe-churn-predictor-api.hf.space";
```

#### Langkah 2 — Deploy ke Netlify
Ada 2 cara:

**Cara A — Drag & Drop (termudah, tanpa akun GitHub):**
1. Buka https://app.netlify.com
2. Login / daftar gratis
3. Drag folder `frontend/` ke area **"Deploy manually"**
   (ada di bagian bawah dashboard)
4. Selesai! URL langsung jadi, contoh: `https://amazing-name-123.netlify.app`

**Cara B — Connect GitHub (otomatis deploy saat push):**
1. Push folder `frontend/` ke GitHub repo
2. Di Netlify: **Add new site → Import an existing project**
3. Connect GitHub → pilih repo
4. Build settings:
   - Base directory: `frontend`
   - Publish directory: `frontend`
   - Build command: (kosongkan)
5. Klik **Deploy site**

#### Langkah 3 — Ganti nama domain (opsional)
Di Netlify: **Site settings → Domain management → Options → Edit site name**

---

## ✅ Cek Apakah Berhasil

1. Buka URL Netlify kamu
2. Lihat indikator di bawah judul — harus hijau **"API online & model siap"**
3. Isi form → klik **Prediksi Sekarang**
4. Hasil prediksi muncul di sebelah kanan ✅

---

## ⚠️ Troubleshooting

| Masalah | Solusi |
|---------|--------|
| API offline (merah) | Cek tab Logs di HF Space, mungkin masih building |
| CORS error di browser | Pastikan `allow_origins=["*"]` ada di `main.py` |
| Model tidak load | Cek Logs HF Space, pastikan `train_model.py` berhasil dijalankan |
| HF Space tidur (cold start) | Space gratis tidur setelah tidak aktif, tunggu ~30 detik |

---

## 💡 Catatan Penting

- **HF Space gratis** akan "tidur" setelah tidak ada request selama beberapa menit
  → request pertama setelah tidur butuh ~30 detik (cold start)
- Untuk production, upgrade ke HF Pro atau pakai persistent storage
- Ganti `allow_origins=["*"]` dengan domain Netlify spesifik untuk keamanan lebih baik
