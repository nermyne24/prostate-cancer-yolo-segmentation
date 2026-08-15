# 🔬 YOLO-Based Detection and Segmentation of Prostate Cancer in Histopathological Images

## 📌 Project Overview
This project presents an AI-assisted system for prostate cancer detection and 
segmentation in histopathological biopsy images. Two lightweight YOLO segmentation 
models, YOLOv8n-seg and YOLO12n-seg, were trained and compared using a cleaned 
subset of the PANDA prostate cancer dataset.

##  Author
- Boufahja Nermyne

**Supervised by:** Mr. Fattouch Sami  
**Institution:** INSAT  
**Year:** 2025–2026

## 📊 Dataset
The dataset used is a resized version of the
**PANDA (Prostate cANcer graDe Assessment)** dataset.

- 🔗 [Kaggle Dataset Link](https://www.kaggle.com/datasets/xhlulu/panda-resized-train-data-512x512)
- After cleaning: **6,810 valid image-label pairs**
- Training set: **5,448 images**
- Validation set: **1,362 images**
- Class: **cancer (class 0)**

## 🤖 Models
| Model | Type |
|---|---|
| YOLOv8n-seg | Lightweight YOLO segmentation model |
| YOLO12n-seg | Lightweight YOLO segmentation model |

Both models were trained under identical conditions:
- Image size: **640×640**
- Epochs: **20**
- Hardware: **Tesla T4 GPU (Google Colab)**

## 📈 Results
| Metric | YOLOv8n-seg | YOLO12n-seg |
|---|---|---|
| Mask mAP50 | **0.8120** | 0.7924 |
| Mask mAP50-95 | **0.5952** | 0.5749 |
| Box mAP50 | **0.8813** | 0.8622 |
| GFLOPs | 11.48 | **9.77** |
| Model Size (MB) | 6.46 | **5.77** |

✅ **YOLOv8n-seg** achieved the best segmentation performance.  
⚡ **YOLO12n-seg** is the lighter alternative for deployment.

## 🖥️ Gradio Interface
The system includes an interactive Gradio interface that allows users to:
- Upload a prostate histopathological image
- Select a trained YOLO model
- Visualize predicted cancer masks and bounding boxes
- Get tumor area percentage, health status, and risk level

### Run the interface:
```bash
pip install ultralytics gradio opencv-python numpy
python interface/app.py
```

## 📦 Pretrained Weights
Due to file size limitations, the trained model weights are available here:
- 🔗 [[Download best.pt — YOLOv8n-seg](your_google_drive_link_here)](https://drive.google.com/file/d/1tLwOVulls3Jo6hZ_FpOWIRH63qgLRHFc/view?usp=drive_link)
- [🔗 [Download best.pt — YOLO12n-seg](your_google_drive_link_here)](https://drive.google.com/file/d/18PZ2j_b2t5QfDOOjAlLXm-3QrwRnX6BM/view?usp=drive_link)



## 🛠️ Requirements
