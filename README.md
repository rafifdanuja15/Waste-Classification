# 🗑️ Klasifikasi Sampah Otomatis dengan ResNet50

Proyek Deep Learning untuk klasifikasi gambar sampah ke dalam 10 kategori menggunakan arsitektur **ResNet50** berbasis Transfer Learning.

---

## 📋 Identitas

| | |
|---|---|
| **Nama** | Muhammad Rafif Danuja |
| **Email** | apip1505rafif@apps.ipb.ac.id |
| **ID Dicoding** | MUHAMMAD RAFIF DANUJA |

---

## 📌 Deskripsi Proyek

Proyek ini mengembangkan sistem klasifikasi sampah otomatis yang mampu mengenali **10 kategori sampah**:

| No | Kategori |
|----|----------|
| 1 | Battery |
| 2 | Biological |
| 3 | Cardboard |
| 4 | Clothes |
| 5 | Glass |
| 6 | Metal |
| 7 | Paper |
| 8 | Plastic |
| 9 | Shoes |
| 10 | Trash |

Model dilatih menggunakan arsitektur **ResNet50** yang telah di-pretrain pada dataset ImageNet (Transfer Learning).

---

## 📊 Dataset

Dataset merupakan gabungan dari dua sumber:

| Dataset | Jumlah Gambar |
|---------|--------------|
| [Garbage Classification V2](https://www.kaggle.com/) | 12.259 gambar |
| [TrashNet](https://www.kaggle.com/) | 2.527 gambar |
| **Total** | **~14.786 gambar** |

### Pembagian Data

```
Train       : 70%
Validasi    : 15%
Testing     : 15%
```

### Preprocessing & Augmentasi

- Preprocessing standar (resize, normalisasi)
- Augmentasi data untuk mengatasi ketidakseimbangan kelas

---

## 🏗️ Arsitektur Model

- **Base Model**: ResNet50 (pretrained ImageNet)
- **Strategi**: Transfer Learning + Fine-tuning
- **Framework**: TensorFlow / Keras

---

## 📈 Hasil Evaluasi

| Metrik | Nilai |
|--------|-------|
| **Test Accuracy** | **96.03%** |
| **Test Loss** | **0.2033** |
| **Macro F1-Score** | **0.96** |

Model berhasil melampaui target minimum yang ditetapkan.

### Per-Class Metrics

| Kelas | Precision | Recall | F1-Score | Support |
|-------|-----------|--------|----------|---------|
| Battery | 0.9911 | 0.9823 | 0.9867 | 113 |
| Biological | 0.9717 | 0.9810 | 0.9763 | 105 |
| Cardboard | 0.9532 | 0.9743 | 0.9636 | 272 |
| Clothes | 0.9858 | 0.9823 | 0.9841 | 283 |
| Glass | 0.9559 | 0.9673 | 0.9615 | 336 |
| Metal | 0.9406 | 0.9453 | 0.9429 | 201 |
| Paper | 0.9749 | 0.9379 | 0.9561 | 290 |
| Plastic | 0.9515 | 0.9423 | 0.9469 | 312 |
| Shoes | 0.9685 | 0.9862 | 0.9773 | 218 |
| Trash | 0.8750 | 0.8750 | 0.8750 | 88 |

---

## 💾 Format Model yang Disimpan

Model akhir diekspor ke tiga format untuk mendukung deployment multi-platform:

| Format | Kegunaan |
|--------|----------|
| `SavedModel` | Deployment di server / TensorFlow Serving |
| `TF-Lite (.tflite)` | Deployment di perangkat mobile |
| `TensorFlow.js` | Deployment di browser / aplikasi web |

---

## 🔍 Contoh Hasil Inferensi

Berikut hasil inferensi pada gambar eksternal:

| Gambar | Prediksi | Confidence | Top 2 | Top 3 |
|--------|----------|------------|-------|-------|
| WhatsApp Image 2026-04-24 at 17.44.11 (1).jpeg | Paper | 95.60% | Cardboard (4.18%) | Plastic (0.15%) |
| WhatsApp Image 2026-04-24 at 17.44.11.jpeg | Glass | 49.22% | Plastic (47.18%) | Metal (1.63%) |
| WhatsApp Image 2026-04-24 at 17.44.12.jpeg | Plastic | 100.00% | Glass (0.00%) | Trash (0.00%) |

---

## 📁 Struktur Output

```
/kaggle/working/
├── best_model_final.keras          # Model terbaik (format Keras)
├── saved_model/                    # Format SavedModel TensorFlow
├── model.tflite                    # Format TF-Lite
├── tfjs_model/                     # Format TensorFlow.js
├── training_history.png            # Grafik akurasi & loss pelatihan
├── confusion_matrix.png            # Confusion matrix evaluasi
├── inference_external_results.png  # Visualisasi hasil inferensi
└── all_files.zip                   # Arsip semua file output
```

---

## 🚀 Cara Menjalankan

### Prasyarat

```bash
pip install tensorflow tensorflowjs pandas numpy matplotlib scikit-learn
```

### Langkah-langkah

1. **Clone / unduh notebook** ke lingkungan Kaggle atau Jupyter lokal.
2. **Pastikan dataset tersedia** — hubungkan dataset berikut di Kaggle:
   - `Garbage Classification V2` (sourceId: 14925046)
   - `TrashNet` (sourceId: 15913927)
   - Dataset tambahan (sourceId: 2828934)
3. **Jalankan notebook** secara berurutan dari sel pertama hingga terakhir.
4. **Hasil** akan tersimpan otomatis di `/kaggle/working/`.

### Rekomendasi Hardware

- GPU: **NVIDIA Tesla T4** (tersedia di Kaggle gratis)
- Tanpa GPU, pelatihan akan jauh lebih lambat.

---

## 📦 Dependencies

| Library | Versi |
|---------|-------|
| Python | 3.12 |
| TensorFlow | 2.19.0 |
| Keras | 3.10.0 |
| TensorFlow.js | 4.22.0 |
| NumPy | 2.0.2 |
| Pandas | latest |
| Matplotlib | latest |
| Scikit-learn | latest |

---

## 📝 Catatan

- Model dijalankan di lingkungan **Kaggle Notebook** dengan GPU Tesla T4.
- Augmentasi data diterapkan untuk mengatasi ketidakseimbangan distribusi kelas.
- Visualisasi inferensi disertakan untuk membuktikan kemampuan generalisasi model pada data baru di luar dataset training.
- Kelas **Trash** memiliki F1-Score terendah (0.875), kemungkinan karena jumlah sampel yang lebih sedikit (88 gambar) dan variasi visual yang tinggi.

---

## 📜 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran (Dicoding). Silakan digunakan sebagai referensi dengan menyertakan atribusi yang sesuai.
