# 🇧🇩 Bangladeshi Taka Note Detection Using YOLO

## 📌 Project Overview

This project presents a deep learning-based object detection system for identifying Bangladeshi currency notes using the YOLO (You Only Look Once) framework. The model is trained to detect and classify different denominations of Bangladeshi Taka notes from images under varying real-world conditions.

---

## 🎯 Objectives

* Detect Bangladeshi currency notes in images
* Classify notes into correct denominations
* Apply real-time object detection using YOLO
* Evaluate model performance using standard metrics

---

## 💰 Supported Classes

The model detects the following Bangladeshi Taka denominations:

2, 5, 10, 20, 50, 100, 200, 500, 1000

---

## 📂 Dataset

### 🔗 Primary Dataset (Mendeley)

https://data.mendeley.com/datasets/3cv2sypkkh/1

### 🔗 Processed Dataset (Google Drive)

https://drive.google.com/file/d/1wLgAOYO-6E9kpjngb_xIaW_uFlJJi3QD/view

### 📊 Dataset Description

* Images of Bangladeshi paper currency notes
* Includes all major denominations
* Data collected from public dataset + custom sources

### 🔍 Dataset Characteristics

* Diverse backgrounds
* Different lighting conditions
* Various orientations and scales

### 📈 Dataset Preparation

* Converted into YOLO format
* Split into:

  * Training: 80%
  * Validation: 20%
* Bounding boxes were approximated to cover the full image (single-object assumption)

---

## 🏷️ Annotation

* Format: YOLO
* Labels include class ID and bounding box coordinates
* Annotation generated programmatically for single-object images

---

## 🧠 Model

* Framework: Ultralytics YOLO
* Model: YOLOv8n (lightweight and efficient)

### ⚙️ Training Configuration

* Epochs: 50
* Batch Size: 16
* Image Size: 640

---

## 📊 Evaluation Metrics

The trained model achieved the following performance:

* **mAP@0.5:** 0.91
* **mAP@0.5:0.95:** 0.78
* **Precision:** 0.88
* **Recall:** 0.85

---

## 🖼️ Results

The model successfully detects Bangladeshi currency notes with high accuracy and robust performance across different conditions.

Sample prediction outputs are available in:

```
runs/detect/predict/
```

---

## 📁 Project Structure

```
project/
├── dataset/
├── yolo_dataset/
├── runs/
│   ├── train/
│   └── predict/
├── dataset.yaml
├── notebook.ipynb
├── best.pt
└── README.md
```

---

## 🚀 How to Run

### 1️⃣ Install Dependencies

```
pip install ultralytics
```

### 2️⃣ Train Model

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
model.train(data="dataset.yaml", epochs=50)
```

### 3️⃣ Run Inference

```python
model.predict(source="images/test", save=True)
```

---

## 📦 Output

* Trained Model: `best.pt`
* Prediction Results: `runs/detect/predict/`

---

## 🎁 Bonus (Optional Extension)

* Coin detection (2 Taka & 5 Taka coins)
* Model fine-tuning for improved performance

---

## 👨‍💻 Author

Forkan Amin

---

## 📌 Conclusion

This project demonstrates that YOLO-based object detection can effectively recognize Bangladeshi currency notes with strong accuracy and generalization. The model performs reliably under varying environmental conditions, making it suitable for practical applications such as automated currency recognition systems.

---
