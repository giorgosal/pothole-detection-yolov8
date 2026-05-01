# Data

This folder holds the datasets used for training and evaluation.
The actual data files are excluded from git (see `.gitignore`).

## Datasets

### 1. Kaggle — Annotated Potholes Dataset
Used in `notebooks/pothole_detection_kaggle.ipynb`

**Source:** https://www.kaggle.com/datasets/chitholian/annotated-potholes-dataset  
**License:** DbCL-1.0  
**Format:** Images (`.jpg`) + Pascal VOC XML annotations

**Download instructions:**
```bash
# Option A — via Kaggle CLI (recommended)
pip install kaggle
# Place your kaggle.json at ~/.kaggle/kaggle.json, then:
kaggle datasets download -d chitholian/annotated-potholes-dataset --unzip -p data/annotated_potholes

# Option B — via environment variables
export KAGGLE_USERNAME=your_username
export KAGGLE_KEY=your_api_key
kaggle datasets download -d chitholian/annotated-potholes-dataset --unzip -p data/annotated_potholes
```

Expected structure after download:
```
data/
└── annotated_potholes/
    └── annotated-images/
        ├── img-1.jpg
        ├── img-1.xml
        └── ...
```

---

### 2. Roboflow — Pothole Detection Dataset
Used in `notebooks/pothole_detection_roboflow.ipynb`

**Source:** Roboflow Universe — `giorgos-rugm2/pothole-detection-qod72`  
**Format:** YOLOv8 (images + YOLO-format `.txt` labels, pre-split)

**Download instructions:**

The notebook downloads it automatically using the Roboflow SDK.
Set your API key as an environment variable before running:

```bash
export ROBOFLOW_API_KEY=your_api_key
```

Or create a `.env` file in the project root:
```
ROBOFLOW_API_KEY=your_api_key
```

Expected structure after download:
```
data/
└── Pothole-Detection-1/
    ├── train/
    │   ├── images/
    │   └── labels/
    ├── valid/
    │   ├── images/
    │   └── labels/
    ├── test/
    │   ├── images/
    │   └── labels/
    └── data.yaml
```
