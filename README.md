# PlantVillage AI

Detect plant leaf diseases from a photo. A CNN built from scratch in PyTorch identifies the plant and its condition, and a React web app shows the confidence score and top 3 predictions.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)

![Home page](docs/screenshots/home.png)

<!-- Add your own prediction screenshot (real leaf photo), then remove these comment marks:
![Prediction result](docs/screenshots/result.png)
-->

## Features

- Drag and drop a JPG or PNG leaf photo (up to 10 MB)
- Plant name, disease, healthy/diseased status, confidence and top 3 predictions
- Warning when confidence is below 50%
- Prediction history (last 30), saved in your browser
- Model information page with test metrics and architecture
- REST API with auto-generated docs
- Rejects empty, corrupt, oversized and tiny images

## What It Can Recognise (15 classes)

| Plant | Conditions |
|---|---|
| Bell pepper | Healthy, Bacterial spot |
| Potato | Healthy, Early blight, Late blight |
| Tomato | Healthy, Bacterial spot, Early blight, Late blight, Leaf mold, Septoria leaf spot, Spider mites, Target spot, Yellow leaf curl virus, Mosaic virus |

## Model Performance

Evaluated on a held-out test set (15% of 20,638 images).

**Test accuracy: 91.48%** (validation accuracy: 91.99%)

| Metric | Weighted avg | Macro avg |
|---|---|---|
| Precision | 91.68% | 89.42% |
| Recall | 91.48% | 86.48% |
| F1 score | 91.26% | 86.38% |

![Model information page](docs/screenshots/model-info.png)

## Model

- **Input:** 224×224 RGB, normalised with ImageNet mean and std
- **Feature extractor:** 3 blocks of Conv (32 → 64 → 128 filters) + ReLU + MaxPool
- **Classifier:** Dense 128 → Dense 64 → 15 classes, with dropout
- **Parameters:** about 12.9 million
- **Training:** Adam (lr 0.001), CrossEntropyLoss, batch size 32, 15 epochs (best: 13)
- **Data:** 70/15/15 split, random rotation and horizontal flip on training images

## Tech Stack

| Layer | Tools |
|---|---|
| Model | PyTorch, torchvision |
| Backend | FastAPI, Uvicorn, Pillow |
| Frontend | React 18, Vite, Tailwind CSS, Motion |
| Training | Google Colab, KaggleHub, scikit-learn, Matplotlib |

## Project Structure

```text
PlantVillage-AI/
├── backend/        # main.py (API), predictor.py (model + inference)
├── frontend/       # React app (Vite + Tailwind)
├── models/         # plant_model.pth, class_names.json, metrics.json
├── training/       # plantvillage_cnn.ipynb, model_training.py
├── tests/          # pytest tests and a real-image spot checker
├── requirements.txt
└── requirements-dev.txt
```

## Getting Started

**Prerequisites:** Python 3.10–3.13, Node.js (LTS) and Git.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/PlantVillage-AI.git
cd PlantVillage-AI
```

### 2. Start the backend

```bash
python -m venv venv
venv\Scripts\activate            # Windows
# source venv/bin/activate       # macOS / Linux
pip install -r requirements.txt
python -m uvicorn backend.main:app --reload --port 8000
```

### 3. Start the frontend (in a second terminal)

```bash
cd frontend
npm install
npm run dev
```

Open <http://localhost:5173>. API docs are at <http://localhost:8000/docs>.

### Run as a single server

```bash
cd frontend
npm install
npm run build
cd ..
python -m uvicorn backend.main:app --port 8000
```

The website and API are both served at <http://localhost:8000>.

## API

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/predict` | Send an image (form field `file`), get the prediction |
| GET | `/api/model-info` | Metrics, parameter count and class list |
| GET | `/api/model-assets/{name}` | Training curves or confusion matrix image, if present |
| GET | `/api/health` | Server status |

```bash
curl -F "file=@leaf.jpg" http://localhost:8000/api/predict
```

## Training

1. Open `training/plantvillage_cnn.ipynb` in Google Colab and select a GPU runtime.
2. Run all cells. The dataset is downloaded with KaggleHub.
3. Extract the exported `models_export.zip` into `models/`.

## Tests

```bash
pip install -r requirements-dev.txt
python -m pytest tests -v
```

To spot-check the model on real dataset images:

```bash
python tests/check_dataset_samples.py PATH_TO_DATASET --per-class 5
```

## Deployment

`frontend/dist` is not committed, so the host has to build the frontend (Node.js is needed during the build).

- **Build command:** `pip install -r requirements.txt && cd frontend && npm install && npm run build`
- **Start command:** `uvicorn backend.main:app --host 0.0.0.0 --port $PORT`

## Limitations

- Trained on lab-style photos with plain backgrounds, so accuracy on real field photos can be lower.
- Covers only bell pepper, potato and tomato leaves.
- Always picks one of the 15 classes, even for an image that is not a leaf, and can be very confident while wrong.
- A learning project, not a replacement for an agricultural expert.

## Authors

| Name | Roll Number |
|---|---|
| Muhammad Hayyan | 24F-AI-048 |
| Zain Ali | 24F-AI-010 |
| Ismal | 24F-AI-012 |
| Syed Umer Ahmed | 24F-AI-014 |
| Hassan Zahid | 24F-AI-045 |

BSAI students, Dawood University, Karachi

## Dataset

[PlantVillage on Kaggle](https://www.kaggle.com/datasets/emmarex/plantdisease). Original dataset paper: Hughes and Salathé (2015).

## License

This project is for educational purposes.
