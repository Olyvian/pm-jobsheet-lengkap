# Jobsheet Praktikum Pembelajaran Mesin 2025/2026

Kumpulan notebook praktikum mata kuliah **Pembelajaran Mesin** (Jurusan Teknologi Informasi, Politeknik Negeri Malang), dikerjakan ulang lengkap dari modul:

<https://polinema.gitbook.io/jti-modul-praktikum-pembelajaran-mesin-2025-2026>

Setiap notebook berisi uraian singkat teori, langkah kerja, kode, dan analisis hasil dalam bahasa Indonesia.

## Daftar Modul

| Folder | Topik | Notebook |
|---|---|---|
| `JS01-Pengenalan` | Pengenalan pembelajaran mesin, instalasi library, etika AI | `Praktikum1`, `Tugas1` |
| `JS02-Data-Preprocessing` | Pembersihan data, imputasi, encoding, splitting | `Praktikum1`–`4`, `Tugas` |
| `JS03-EkstraksiFitur` | Ekstraksi fitur tabular dan citra, seleksi fitur, cross validation | `Praktikum1`–`4`, `Tugas` |
| `JS04-Klasterisasi` | K-Means, elbow method, evaluasi klaster | `Praktikum1`–`3`, `Tugas` |
| `JS05-KlasterisasiHierarki` | DBSCAN, HDBSCAN, evaluasi klaster | `Praktikum1`–`2`, `Tugas` |
| `JS06-ANN` | Approximate Nearest Neighbors: Annoy, FAISS, HNSW | `Praktikum1`–`6`, `Tugas` |
| `JS06-Regresi` | Regresi linier, SVR, regresi berganda | `Praktikum1`–`2`, `Tugas` |
| `JS09-Klasifikasi` | kNN, Naive Bayes, klasifikasi teks | `Praktikum1`–`3`, `Tugas1`–`2` |
| `JS11-Klasifikasi2` | SVM: margin, kernel trick, tuning `C`, klasifikasi wajah dan siang/malam | `Praktikum1`–`5`, `Tugas` |
| `JS13-ANN` | JST backpropagation manual, Keras, regresi | `Praktikum1`–`3`, `Tugas` |
| `JS14-CNN` | CNN Cat vs Dog, CIFAR-10, MNIST | `Praktikum1`–`2`, `Tugas` |
| `JS15-Pipeline-Deployment` | HOG + NN, ekspor model, deployment Flask + Docker ke Hugging Face | `Praktikum1`–`2`, `Tugas` |

## Struktur

```
JS02-Data-Preprocessing/
├── Praktikum1.ipynb
├── ...
└── data/
    └── ...
```

Notebook memakai path relatif (`data/...`), jadi **jalankan dari dalam folder modulnya**.

## Dataset

Semua dataset yang dipakai sudah disertakan di folder `data/` agar notebook bisa langsung dijalankan.

| Dataset | Berkas | Ukuran | Sumber |
|---|---|---|---|
| Titanic | `Titanic-Dataset.csv` | 891 × 12 | [datasciencedojo/datasets](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv) |
| Medical Cost Personal | `insurance.csv` | 1338 × 7 | [stedy/Machine-Learning-with-R-datasets](https://github.com/stedy/Machine-Learning-with-R-datasets/blob/master/insurance.csv) |
| Mall Customers | `Mall_Customers.csv` | 200 × 5 | Kaggle *Mall Customer Segmentation* (mirror) |
| Iris | `Iris.csv`, `iris.csv` | 150 × 6 / 150 × 5 | [UCI Iris](https://archive.ics.uci.edu/dataset/53/iris) via scikit-learn |
| Position Salaries | `Position_Salaries.csv` | 10 × 3 | [Kaggle *Position Salaries*](https://www.kaggle.com/datasets/akram24/position-salaries) |
| Ecommerce Customers | `Ecommerce_Customers.csv` | 500 × 8 | [markumreed/data_science_for_everyone](https://github.com/markumreed/data_science_for_everyone/blob/master/machine_learning_python/data/ecommerce_customers.csv) |
| Spotify Songs | `spotify_songs.csv` | 32.833 × 23 | [TidyTuesday 2020-01-21](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-01-21) |
| SMS Spam Collection | `spam.csv` | 5572 × 5 | [Kaggle SMS Spam Collection](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset) |
| Voice Gender | `voice.csv` | 3168 × 21 | [primaryobjects/voice-gender](https://github.com/primaryobjects/voice-gender) |

Berkas turunan dibuat oleh notebook dan ikut disertakan agar praktikum berikutnya dapat dijalankan tanpa mengulang langkah sebelumnya:

* `JS02-Data-Preprocessing/data/Titanic-Dataset-fixed.csv` — Titanic setelah imputasi.
* `JS03-EkstraksiFitur/data/Titanic-Dataset-selected.csv` — lima kolom terpilih hasil Praktikum JS03.

### Dataset yang dibuat saat runtime

* **CIFAR-10** dan **MNIST** diunduh otomatis oleh TensorFlow/Keras.
* **LFW** (JS11 Praktikum 4) diunduh otomatis oleh scikit-learn (±200 MB).
* **Cat vs Dog** (JS14) dan **Day vs Night** (JS11, JS15): tautan Google Drive pada modul tidak dapat diakses publik. Notebook membuat **dataset demo sintetis** dengan struktur folder yang sama, lalu memberi catatan cara menggantinya dengan dataset asli. Angka akurasi pada dataset demo tidak bermakna.

## Kebutuhan Library

Library inti:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn statsmodels pillow opencv-python
```

Untuk modul tertentu:

| Modul | Library tambahan |
|---|---|
| JS05 | `hdbscan` (HDBSCAN tidak ada di scikit-learn) |
| JS06-ANN | `annoy`, `faiss-cpu`, `hnswlib` |
| JS13, JS14, JS15 | `tensorflow` (atau `tensorflow-cpu`) |
| JS15 | `scikit-image`, `flask` (untuk deployment) |

`hnswlib` membutuhkan compiler C++ dan tidak tersedia untuk semua versi Python. Bila gagal dipasang, sel HNSW dapat dilewati tanpa memengaruhi sel lain.

## Menjalankan

```bash
pip install jupyter
jupyter notebook
```

Buka notebook, jalankan sel dari atas ke bawah (`Run All`). Notebook disimpan **tanpa output** agar ukuran repositori kecil; output akan muncul saat dijalankan.

## Catatan

* Notebook ditulis ulang dari modul, bukan salinan, dengan perbaikan pada beberapa bug modul (mis. `mode()` tanpa `[0]`, `plt.plot` setelah `show()`, dan pemakaian API yang sudah dihapus).
* `load_boston` pada JS13 diganti **California Housing** karena dataset Boston sudah dihapus dari scikit-learn.
* Notebook JS14/JS15 memakai API `ImageDataGenerator` sesuai modul; pada TensorFlow baru API ini *deprecated* dan dapat diganti `image_dataset_from_directory`.
