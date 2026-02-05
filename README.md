# YOLO Object Detection Project

## 📌 Overview

This project trains and tests an object detection model using **YOLO**.
It includes dataset preparation, annotation instructions, training, and inference steps.

The workflow:

1. Annotate images
2. Prepare dataset
3. Train YOLO model
4. Run testing/inference

---

## 🛠 Requirements

* Python 3.8+
* pip
* GPU recommended (CUDA supported)

Install dependencies:

```bash
pip install -r requirements.txt
```

Or manually:

```bash
pip install ultralytics opencv-python matplotlib
```

---

## 📂 Project Structure

```
project/
│
├── dataset/
│   ├── images/
│   │   ├── train/
│   │   └── val/
│   ├── labels/
│   │   ├── train/
│   │   └── val/
│
├── data.yaml
├── train.py
├── test.py
└── README.md
```

---

## 🖍 Dataset Annotation Guide (Using makesense.ai)

1️⃣ Open the annotation tool
[https://www.makesense.ai/](https://www.makesense.ai/)

2️⃣ Click **Get Started**

3️⃣ Upload your images

4️⃣ Choose **Object Detection**

5️⃣ Add labels/classes
Example:

```
person
car
dog
```

6️⃣ Draw bounding boxes around objects

7️⃣ Export annotations

* Click **Actions → Export**
* Select format:

```
YOLO
```

8️⃣ Extract downloaded ZIP

9️⃣ Move files to project structure

```
images → dataset/images/train
labels → dataset/labels/train
```

Repeat for validation set.

---

## ⚙ Configure Dataset

Edit `data.yaml`

Example:

```yaml
path: dataset
train: images/train
val: images/val

names:
  0: person
  1: car
  2: dog
```

---

## 🚀 Training the Model

Run:

```bash
python train.py
```

OR using ultralytics directly:

```bash
yolo detect train data=data.yaml model=yolov8n.pt epochs=50 imgsz=640
```

Output weights will be saved in:

```
runs/detect/train/
```

---

## 🔍 Testing / Inference

Run:

```bash
python test.py
```

OR:

```bash
yolo detect predict model=runs/detect/train/weights/best.pt source=test.jpg
```

Results will appear in:

```
runs/detect/predict/
```

---

## ✅ Tips for Better Training

* Use 200+ annotated images minimum
* Keep bounding boxes tight
* Balance classes
* Augment data if possible
* Train more epochs for accuracy

---

## 📧 Author

Hemanth
Information Science Engineering
MIT Mysore

---

## ⭐ Future Improvements

* Web interface for inference
* Model optimization
* Real-time detection
* Deployment support
