# AI-Powered Smart Parking System

An **AI-powered smart parking solution** designed to **detect parking slot occupancy and vehicles in real time** using computer vision techniques.
The system leverages **YOLOv8** for object detection and is trained on the **PKLot dataset** to accurately identify parked vehicles under varying lighting and environmental conditions.

---

## Problem Statement

Urban parking management faces challenges such as:
- Inefficient utilization of parking spaces
- Lack of real-time occupancy information
- Manual monitoring and enforcement limitations

This **AI-Powered Smart Parking System** addresses these challenges by providing an **automated, vision-based parking detection system** that can be extended for smart city and intelligent transportation use cases.

---

## Project Objectives

- Detect parked vehicles in parking lot images and video streams
- Identify occupied vs available parking spaces
- Train and evaluate a deep learning model using a real-world dataset
- Visualize detection performance using standard evaluation metrics

---

## Solution Overview

The system uses a **YOLOv8 object detection model** trained on annotated parking lot images from the PKLot dataset.

### High-level workflow:
1. Input parking lot images or video frames
2. YOLOv8 detects vehicles in each frame
3. Detection results are visualized and stored
4. Model performance is evaluated using precision, recall, and F1-score

---

## Tech Stack

- **Programming Language:** Python
- **Deep Learning Framework:** PyTorch
- **Object Detection Model:** YOLOv8 (Ultralytics)
- **Computer Vision:** OpenCV
- **Dataset:** PKLot Parking Lot Dataset
- **Environment:** Jupyter Notebook / VS Code

---

## Dataset Details

- **Dataset Name:** PKLot Dataset
- **Description:**
  PKLot is a publicly available dataset containing labeled images of parking lots captured under different weather and lighting conditions (sunny, cloudy, rainy).

- **Classes Used:**
  - `vehicle`

**Note:**
Due to size constraints, the dataset is **not included in this repository**.

🔗 **Dataset Source:**
https://web.inf.ufpr.br/vri/databases/parking-lot-database/

---

## Project Structure

```text
ai-powered-smart-parking-system/
│
├── notebooks/
│   └── training.ipynb
│
├── data.yaml
├── requirements.txt
├── README.md
│
├── results/
│   ├── results.png
│   ├── confusion_matrix.png
│   ├── BoxPR_curve.png
│   ├── BoxF1_curve.png
│
├── samples/
│   ├── output1.png
│   └── output2.png
│
└── .gitignore
```

---

## Model Training

- **Base Model:** YOLOv8s
- **Image Size:** 416 × 416
- **Epochs:** 100
- **Batch Size:** 16
- **Device:** NVIDIA RTX 3050 GPU

Training was performed using the Ultralytics YOLO API with a custom dataset configuration (`data.yaml`).

---

## Model Evaluation

The following metrics and visualizations are generated after training:

- Precision–Recall Curve
- F1-Score Curve
- Confusion Matrix
- Sample prediction outputs

These artifacts are included in the `results/` directory.

---

## Sample Outputs

Example detection outputs are provided in the `samples/` folder, showing:
- Bounding boxes around detected vehicles
- Confidence scores for detections

---

## How to Run

### 1️ Install dependencies
```bash
pip install -r requirements.txt
```

### 2️ Prepare dataset
- Download PKLot dataset from the official source
- Organize images and labels according to YOLO format
- Update dataset paths in `data.yaml`

### 3️ Train model
Run the training notebook:
```text
notebooks/training.ipynb
```

### 4️ Run inference
Use the trained weights to perform predictions on test images.

---

## Future Enhancements

- Parking slot-level occupancy detection
- License plate recognition integration
- Real-time video stream support (RTSP/IP cameras)
- Dashboard for live parking analytics

---

## Author

**Mujahid Ghouse Mohamed**
B.Tech – Artificial Intelligence & Data Science

🔗 GitHub: https://github.com/MujahidGhouseMohamed
🔗 LinkedIn: https://linkedin.com/in/mujahid-ghouse-mohamed

---

## Contributors

This project was developed as part of a team-based academic final year project.
Repository maintenance and implementation shown here reflect my individual contribution.

---

## License

This project is developed for **academic and learning purposes**.
The PKLot dataset follows its own licensing terms as specified by the dataset authors.

