<div align="center">

# 🗑️ Waste Classification with ResNet50

**Automated waste image classification into 10 categories using Transfer Learning**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.19.0-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-3.10.0-D00000?style=for-the-badge&logo=keras&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-GPU%20T4-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

![Accuracy](https://img.shields.io/badge/Test%20Accuracy-96.03%25-brightgreen?style=for-the-badge)
![F1 Score](https://img.shields.io/badge/Macro%20F1--Score-0.96-brightgreen?style=for-the-badge)
![Classes](https://img.shields.io/badge/Classes-10-blueviolet?style=for-the-badge)

</div>

---

## Overview

This project builds an automated waste image classification system capable of identifying **10 waste categories** using **ResNet50** with Transfer Learning from ImageNet. The model is exported in three deployment-ready formats: SavedModel, TF-Lite, and TensorFlow.js.

> **Submission for:** Dicoding — Deep Learning / Computer Vision track  
> **Author:** Muhammad Rafif Danuja | `apip1505rafif@apps.ipb.ac.id`

---

## Architecture

```
Input Image (224×224×3)
        │
        ▼
┌───────────────────┐
│   ResNet50 Base   │  ← Pretrained on ImageNet (frozen layers)
│   (Feature Extractor)│
└───────────────────┘
        │
        ▼
┌───────────────────┐
│  Custom Head      │  ← GlobalAvgPool → Dense → Dropout → Softmax
└───────────────────┘
        │
        ▼
  10-Class Output
```

**Strategy:** Transfer Learning + selective Fine-tuning  
**Framework:** TensorFlow / Keras (Functional API)

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Python 3.12 |
| **Deep Learning** | TensorFlow 2.19.0 · Keras 3.10.0 |
| **Base Model** | ResNet50 (ImageNet pretrained) |
| **Data Processing** | NumPy 2.0.2 · Pandas |
| **Visualization** | Matplotlib |
| **Evaluation** | Scikit-learn |
| **Mobile Export** | TensorFlow Lite |
| **Web Export** | TensorFlow.js 4.22.0 |
| **Hardware** | NVIDIA Tesla T4 (Kaggle) |

---

## Dataset

| Source | Images |
|---|---|
| Garbage Classification V2 (Kaggle) | 12,259 |
| TrashNet (Kaggle) | 2,527 |
| **Total** | **~14,786** |

**Split:** 70% Train · 15% Validation · 15% Test

**Preprocessing & Augmentation:**
- Resize to 224×224, pixel normalization
- Augmentation applied to address class imbalance (flip, rotation, zoom, brightness)

---

## Classes

| # | Class | # | Class |
|---|---|---|---|
| 1 | 🔋 Battery | 6 | 🔩 Metal |
| 2 | 🍂 Biological | 7 | 📄 Paper |
| 3 | 📦 Cardboard | 8 | 🧴 Plastic |
| 4 | 👕 Clothes | 9 | 👟 Shoes |
| 5 | 🪟 Glass | 10 | 🗑️ Trash |

---

## Evaluation Results

### Overall Metrics

| Metric | Value |
|---|---|
| **Test Accuracy** | **96.03%** |
| **Test Loss** | **0.2033** |
| **Macro F1-Score** | **0.96** |

### Per-Class Performance

| Class | Precision | Recall | F1-Score | Support |
|---|---|---|---|---|
| Battery | 0.9911 | 0.9823 | **0.9867** | 113 |
| Biological | 0.9717 | 0.9810 | **0.9763** | 105 |
| Cardboard | 0.9532 | 0.9743 | **0.9636** | 272 |
| Clothes | 0.9858 | 0.9823 | **0.9841** | 283 |
| Glass | 0.9559 | 0.9673 | **0.9615** | 336 |
| Metal | 0.9406 | 0.9453 | **0.9429** | 201 |
| Paper | 0.9749 | 0.9379 | **0.9561** | 290 |
| Plastic | 0.9515 | 0.9423 | **0.9469** | 312 |
| Shoes | 0.9685 | 0.9862 | **0.9773** | 218 |
| Trash | 0.8750 | 0.8750 | **0.8750** ⚠️ | 88 |

> ⚠️ **Trash** has the lowest F1-Score (0.875), likely due to fewer samples (88) and high visual variability in the "trash" category.

---

## Exported Model Formats

| Format | File | Use Case |
|---|---|---|
| **Keras** | `best_model_final.keras` | Training continuation, evaluation |
| **SavedModel** | `saved_model/` | TensorFlow Serving / server deployment |
| **TF-Lite** | `model.tflite` | Mobile / edge devices |
| **TensorFlow.js** | `tfjs_model/` | Browser / web application |

---

## Inference Examples

| Image | Prediction | Confidence | 2nd Guess | 3rd Guess |
|---|---|---|---|---|
| Sample 1 | **Paper** | 95.60% | Cardboard (4.18%) | Plastic (0.15%) |
| Sample 2 | **Glass** | 49.22% | Plastic (47.18%) | Metal (1.63%) |
| Sample 3 | **Plastic** | 100.00% | Glass (0.00%) | Trash (0.00%) |

---

## 📁 Project Structure

```
/kaggle/working/
├── best_model_final.keras          # Best model checkpoint (Keras format)
├── saved_model/                    # TensorFlow SavedModel
├── model.tflite                    # TF-Lite model for mobile deployment
├── tfjs_model/                     # TensorFlow.js model for web deployment
├── training_history.png            # Accuracy & loss curves
├── confusion_matrix.png            # Confusion matrix heatmap
├── inference_external_results.png  # External inference visualization
└── all_files.zip                   # Archive of all output files
```

---

## Getting Started

### Prerequisites

```bash
pip install tensorflow tensorflowjs pandas numpy matplotlib scikit-learn
```

### Kaggle Setup

Connect the following datasets in your Kaggle notebook:

```
Garbage Classification V2  →  sourceId: 14925046
TrashNet                   →  sourceId: 15913927
Additional Dataset         →  sourceId: 2828934
```

### Run

1. Open the notebook in **Kaggle** (recommended) or Jupyter.
2. Set hardware accelerator to **GPU (Tesla T4)**.
3. Run all cells sequentially — outputs are auto-saved to `/kaggle/working/`.

---

## Notes

- Training was conducted on **Kaggle Notebooks** with Tesla T4 GPU acceleration.
- Without GPU, training time will be significantly longer.
- Data augmentation was applied specifically to address class imbalance.
- External inference results are included to demonstrate generalization beyond the training distribution.

---

## License

This project was developed for educational purposes (Dicoding submission). Feel free to use it as a reference with appropriate attribution.

---

<div align="center">

Made with ❤️ by **Muhammad Rafif Danuja** · IPB University

</div>
