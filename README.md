# 🌾 Rice Leaf Disease Classification  
## Comparative Benchmarking of YOLOv8n-cls, YOLOv11n-cls, and YOLOv26n-cls on Real-World Bangladeshi Field Images  

**Author:** Kawsar  
**Location:** Dhaka, Bangladesh  
**Year:** 2026  

---

## 📌 Abstract

Rice diseases such as Brown Spot, Leaf Blast, and Neck Blast significantly impact agricultural productivity in Bangladesh. This study conducts a comparative evaluation of three lightweight YOLO classification models (YOLOv8n-cls, YOLOv11n-cls, YOLOv26n-cls) using a custom field-collected dataset. Results demonstrate that YOLOv11n-cls and YOLOv26n-cls achieve superior Top-1 accuracy (92%) compared to YOLOv8n-cls (86%), while maintaining low computational complexity suitable for edge deployment. This work highlights the potential of lightweight deep learning models for practical agricultural AI systems.

---

## 1️⃣ Introduction

Most prior plant disease classification studies rely on laboratory datasets (e.g., PlantVillage), which lack real-world environmental variability such as:

- Natural lighting variation  
- Background clutter  
- Partial occlusion  
- Field noise  

This project addresses this gap by benchmarking modern YOLO classification architectures on real Bangladeshi rice field images.

### 🎯 Contributions

- Creation of a real-field rice disease dataset (855 images)  
- Systematic benchmarking of YOLOv8n, YOLOv11n, and YOLOv26n classification variants  
- Performance vs computational efficiency analysis for edge AI deployment  

---

## 2️⃣ Rice Leaf Disease Dataset

- **Total Images:** 855  
- **Classes (4):**
  - Healthy  
  - Brown Spot  
  - Leaf Blast  
  - Neck Blast  
- **Split:** 705 Train / 100 Validation / 50 Test  
- **Image Size:** 224 × 224  
- **Augmentations:** Horizontal flip, ±15° rotation, ±20% brightness  
- **Collection Period:** 2025 Aman & Boro seasons (Bangladesh)

The dataset captures real-world variability absent in controlled laboratory datasets.

---

## 3️⃣ Methodology

### Model Variants

| Model        | Parameters (M) | GFLOPs |
|-------------|---------------|--------|
| YOLOv8n-cls | 1.44          | 3.3    |
| YOLOv11n-cls| 1.53          | 3.2    |
| YOLOv26n-cls| 1.53          | 3.2    |

### Training Configuration

- Framework: Ultralytics YOLO  
- Pretrained on ImageNet  
- Epochs: 100  
- Batch size: 16  
- Early stopping patience: 20  
- Seed: 42  
- Environment: Google Colab (T4 GPU)  
- Python: 3.12  

### Evaluation Metrics

- Top-1 Accuracy  
- Top-5 Accuracy  
- Precision  
- Recall  
- F1-score (Macro & Weighted)  
- Confusion Matrix  
- Inference Speed  



## 4️⃣ Results

### Quantitative Comparison

| Model        | Top-1 Accuracy (%) | Top-5 Accuracy (%) |
|-------------|------------------|------------------|
| YOLOv8n     | 86               | 98               |
| YOLOv11n    | 92               | 98               |
| YOLOv26n    | 92               | 98               |

### Key Observations

- YOLOv11n and YOLOv26n improved Top-1 accuracy by +6% compared to YOLOv8n.  
- Reduced confusion between Brown Spot and Leaf Blast.  
- YOLOv26n optimized for edge deployment despite slightly slower GPU inference.  

### Visualizations

- Include normalized confusion matrices for each model (`/results/confusion_matrices/`)  
- Include per-class Precision, Recall, F1-score table  
- Bar charts: Top-1 Accuracy & F1-Score per model  
- Training curves: Loss & Accuracy vs Epoch  

---

## 5️⃣ Discussion

- YOLOv11n and YOLOv26n show better feature discrimination under field variability.  
- Small test set (50 images) limits statistical robustness.  
- GPU inference speed may not reflect CPU/edge performance.  
- Cross-season and cross-location validation are future directions.  

---

## 6️⃣ Conclusion

- YOLOv11n-cls and YOLOv26n-cls outperform YOLOv8n-cls on real-world Bangladeshi rice leaf images.  
- YOLOv26n is recommended for lightweight edge/mobile deployment.  
- The study demonstrates that modern YOLO variants can support AI-based agricultural tools for early disease detection.  

---

## 7️⃣ Future Work

- Expand dataset to include multiple seasons and locations.  
- Test models on mobile CPU devices.  
- Develop TFLite export for Android integration.  
- Extend classification to object detection for lesion localization.  
- Conduct ablation study on model efficiency vs accuracy.  

---