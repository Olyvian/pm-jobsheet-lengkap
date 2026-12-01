# Deployment Day vs Night Classifier

Folder ini berisi artefak deployment untuk Hugging Face Spaces (Docker + Flask).

## File

| File | Keterangan |
|---|---|
| `app.py` | Server Flask: terima gambar, ekstraksi HOG, prediksi Day/Night |
| `requirements.txt` | Dependency image Docker |
| `Dockerfile` | Resep build container, port 7860 |
| `day_night_model.h5` | **Belum ada** — hasil `JS15-Pipeline-Deployment/Praktikum1.ipynb` |
| `scaler.pkl` | **Belum ada** — hasil `JS15-Pipeline-Deployment/Praktikum1.ipynb` |

## Menjalankan lokal

1. Jalankan `Praktikum1.ipynb` sampai sel terakhir untuk membuat model dan scaler.
2. Salin `day_night_model.h5` dan `scaler.pkl` ke folder ini.
3. Jalankan:

```bash
pip install -r requirements.txt
python app.py
```

4. Buka `http://localhost:7860`.

## Deploy ke Hugging Face

1. Buat Space baru dengan SDK **Docker**, template kosong, visibility Public.
2. Buat Access Token dengan permission **Write**.
3. Clone repo Space, salin semua isi folder ini ke dalamnya, lalu:

```bash
git add .
git commit -m "Deploy Day/Night classifier"
git push
```

Saat diminta password, gunakan Access Token (bukan password akun).
