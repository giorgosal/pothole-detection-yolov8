# Pothole Detection with YOLOv8

## Overview

Real-time pothole detection system built on YOLOv8m, trained and evaluated on two independent datasets — one sourced from Kaggle and one from Roboflow. The project covers the full ML pipeline: data preparation, XML-to-YOLO annotation conversion, model training, and inference on both images and video.

## Key Features

- **Two independent experiments** comparing dataset quality and model performance (Kaggle vs Roboflow)
- **Custom XML → YOLO format converter** for Pascal VOC annotations
- **Automated train/val/test split** (80/10/10 and 80/12/8 depending on dataset)
- **YOLOv8m backbone** trained from scratch for 30 epochs at 800×800 resolution
- **Video inference** — real-time pothole detection on road footage
- Strong test-set results:
  - Kaggle dataset: **mAP@50 = 0.861**, Precision = 0.823, Recall = 0.773
  - Roboflow dataset: **mAP@50 = 0.755**, Precision = 0.786, Recall = 0.641

## Tech Stack

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) — detection model
- PyTorch 2.x + CUDA — training backend
- OpenCV — image/video processing
- Roboflow SDK — dataset management
- Kaggle API — dataset download
- scikit-learn — train/val/test splitting
- Google Colab (Tesla T4 GPU) — training environment

## Project Structure

```
pothole-detection-yolov8/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── pothole_detection_kaggle.ipynb    # Experiment 1: Kaggle dataset
│   └── pothole_detection_roboflow.ipynb  # Experiment 2: Roboflow dataset
├── assets/
│   ├── detection_output.png              # Sample detection with bounding boxes
│   └── raw_input.png                     # Raw input frame
├── data/
│   └── README.md                         # Dataset download instructions
├── videos/
│   └── README.md                         # Test video instructions
└── outputs/                              # Training results saved here (gitignored)
```

## Setup & Installation

```bash
git clone https://github.com/YOUR_USERNAME/pothole-detection-yolov8.git
cd pothole-detection-yolov8
pip install -r requirements.txt
```

### API Keys

Both notebooks require API credentials. Set them as environment variables or create a `.env` file:

```bash
# For the Kaggle notebook
export KAGGLE_USERNAME=your_kaggle_username
export KAGGLE_KEY=your_kaggle_api_key

# For the Roboflow notebook
export ROBOFLOW_API_KEY=your_roboflow_api_key
```

> Get your Kaggle key at: https://www.kaggle.com/settings → "API" → "Create New Token"  
> Get your Roboflow key at: https://app.roboflow.com → Settings → Roboflow API

## Usage

### Running locally (Jupyter)

```bash
jupyter notebook notebooks/
```

Open the desired notebook and run all cells.
The notebooks will automatically download the datasets on first run.

### Running on Google Colab

Upload the notebook directly to Colab. Replace the environment variable cells with your actual credentials (do **not** commit them).

### Video Inference

After training, run inference on a video:

```bash
yolo task=detect mode=predict \
  model=outputs/runs/detect/train/weights/best.pt \
  source=videos/potholes1.mp4
```

## Results

| Input | Detection Output |
|-------|-----------------|
| ![Raw road frame](assets/raw_input.png) | ![Model detections](assets/detection_output.png) |

*YOLOv8m detecting multiple potholes with confidence scores on a single frame.*

### Kaggle Dataset (annotated-potholes-dataset)

| Split | Images | mAP@50 | mAP@50-95 | Precision | Recall |
|-------|--------|--------|-----------|-----------|--------|
| Val   | 72     | 0.772  | 0.504     | 0.754     | 0.718  |
| Test  | 67     | **0.861**  | **0.578**     | **0.823**     | **0.773**  |

### Roboflow Dataset (pothole-detection-qod72)

| Split | Images | mAP@50 | mAP@50-95 | Precision | Recall |
|-------|--------|--------|-----------|-----------|--------|
| Val   | 67     | 0.812  | 0.499     | 0.780     | 0.716  |
| Test  | 66     | 0.755  | 0.484     | 0.786     | 0.641  |

Training ran for 30 epochs on a Tesla T4 GPU (~30ms inference per image).

## Notes

- Model weights (`best.pt`) are not included in the repo — they are saved to `outputs/runs/detect/train/weights/` after training.
- Both notebooks are designed to be run sequentially top-to-bottom.
- The Kaggle notebook converts Pascal VOC XML annotations to YOLO format automatically.
- The Roboflow dataset is already in YOLOv8 format and is downloaded directly by the SDK.
- GPU strongly recommended for training (CPU training will be very slow at 800px resolution).
