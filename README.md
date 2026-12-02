<div align="center">

# 🏭 Factory Production Line Multiprocessing Tracking System

### *Real-time detection, tracking and counting on factory production lines*

**A fine-tuned YOLOv11m model with parallel video trackers, line-crossing counters and a live Streamlit dashboard**

<br>

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://factory-appuction-line-multiprocessing-tracking-system-wvyohbv.streamlit.app/)

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![YOLOv11](https://img.shields.io/badge/YOLOv11-Ultralytics-7C3AED?style=for-the-badge)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Turso](https://img.shields.io/badge/Turso-Cloud_DB-4FF8D2?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)

<br>

| 🎯 mAP@0.5 | 📐 mAP@0.5:0.95 | ✅ Precision | 🔁 Recall | ⚖️ F1 |
|:---:|:---:|:---:|:---:|:---:|
| **0.944** | **0.76** | **0.95** | **0.87** | **0.90** |

<br>

### 🌐 [**Launch the Live Demo →**](https://factory-appuction-line-multiprocessing-tracking-system-wvyohbv.streamlit.app/)

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#%EF%B8%8F-system-architecture)
- [How It Works](#-how-it-works)
- [Model Training](#-model-training)
- [Sample Results](#-sample-results)
- [Getting Started](#-getting-started)
- [Running Modes](#-running-modes)
- [Configuration](#%EF%B8%8F-configuration)
- [Dashboard](#-dashboard)
- [Database Schema](#-database-schema)
- [Project Structure](#-project-structure)
- [Tech Stack & Dependencies](#-tech-stack--dependencies)
- [Contributing](#-contributing)
- [Contact & Support](#-contact--support)
- [License](#-license)

---

## 🧭 Overview

Counting items by hand on a busy production line is slow and error-prone. This system automates it. A **fine-tuned YOLOv11m** detector finds **boxes** and **cement bags** in production-line video. Each object is tracked from frame to frame and counted when it crosses a virtual line.

Two trackers run **in parallel as separate processes**, so two production stages can be monitored at once. Counts are saved automatically to a **local SQLite database** and to a **Turso cloud database**. You can watch everything live in a **Streamlit dashboard**.

---

## ✨ Key Features

| | Feature | Description |
|:---:|---|---|
| 🎯 | **YOLOv11 Detection** | Fine-tuned YOLOv11m model for the custom classes *box* and *cement bag* |
| 🛰️ | **Real-Time Tracking** | Trajectory-based tracking with configurable counting lines |
| ⚡ | **Parallel Processing** | Python multiprocessing runs both videos at the same time |
| ➖ | **Line-Crossing Counter** | Geometric line intersection gives automatic in/out counts |
| 📊 | **Interactive Dashboard** | Streamlit web app for live video and database records |
| 🗄️ | **Dual Database** | Local SQLite with automatic fallback, plus Turso cloud sync |
| 🛠️ | **YAML Configuration** | Every tracking and display setting lives in one `config.yaml` |
| 🔒 | **Safe Model Loading** | Four fallback strategies for loading fine-tuned weights reliably |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Streamlit Dashboard                        │
│           (Live Video Display & Database Records)               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│               Multiprocessing Controller (main.py)              │
│              (Process Spawning, Monitoring, Cleanup)            │
└─────────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┴───────────────────┐
          ▼                                       ▼
    ┌──────────────┐                        ┌──────────────┐
    │  Tracker 1   │                        │  Tracker 2   │
    │  (Boxes)     │                        │ (Cement Bags)│
    │              │                        │              │
    │ • 3 Counting │                        │ • 1 Counting │
    │   Lines      │                        │   Line       │
    │ • In/Out     │                        │ • Out Count  │
    │   Counting   │                        │   Only       │
    └──────────────┘                        └──────────────┘
          │                                       │
          └───────────────┬───────────────────────┘
                          ▼
              ┌──────────────────────┐
              │   YOLOv11m Model     │
              │   (Fine-tuned)       │
              │   weights/best.pt    │
              └──────────────────────┘
                          │
                          ▼
              ┌──────────────────────┐
              │   Database Manager   │
              │  ┌────────────────┐  │
              │  │ Local SQLite   │  │
              │  └────────────────┘  │
              │  ┌────────────────┐  │
              │  │ Turso Cloud DB │  │
              │  └────────────────┘  │
              └──────────────────────┘
```

---

## 🎯 How It Works

### 🔄 Detection-to-Database Pipeline

```mermaid
flowchart LR
    A[🎥 Video Input<br/>with frame skipping] --> B[🧠 YOLOv11m<br/>Inference]
    B --> C[🛰️ Trajectory<br/>Tracking]
    C --> D[➖ Line-Crossing<br/>Check]
    D --> E[🔢 In / Out<br/>Counters]
    E --> F[(🗄️ SQLite<br/>+ Turso)]
    E --> G[📊 Streamlit<br/>Dashboard]
```

1. **🎥 Video input**: frames are read from each video, skipping frames at a configurable interval to save compute.
2. **🧠 YOLO inference**: the fine-tuned YOLOv11m model draws bounding boxes around each object.
3. **🛰️ Tracking**: each object's trajectory history links its detections across frames.
4. **➖ Line crossing**: a geometric intersection test checks whether an object's movement crossed a counting line.
5. **🗄️ Storage**: counts are saved to SQLite and Turso at a regular interval.

### 🔢 Counting Logic

Each object's movement between two frames is treated as a short line segment. If that segment crosses a counting line, the direction of movement decides whether it counts as **in** or **out**:

```python
# Did the movement vector cross the counting line?
intersects = check_line_intersect(prev_x, prev_y, curr_x, curr_y, line_coords)

if intersects:
    if dy > 0:      # moving down  → leaving
        out_count += 1
    else:           # moving up    → entering
        in_count += 1
```

| Tracker | Object | Counting Lines | Counts |
|---|---|:---:|---|
| **Tracker 1** | 📦 Boxes | 3 | In **and** Out |
| **Tracker 2** | 🧱 Cement Bags | 1 | Out only |

### 🔒 Safe Model Loading

Loading fine-tuned PyTorch weights can fail across library versions. The loader tries four methods in turn, so one failure doesn't stop the app:

```python
# Method 1: Safe globals + monkey patching
# Method 2: Context manager for safe globals
# Method 3: Comprehensive patching approach
# Method 4: Direct loading with warnings suppressed
```

---

## 🧠 Model Training

The detector was fine-tuned on **Kaggle GPUs** with the Ultralytics YOLOv11 framework.

<table>
<tr>
<td valign="top" width="50%">

### ⚙️ Training Configuration

| Parameter | Value |
|---|---|
| **Base model** | YOLOv11m (`yolo11m.pt`) |
| **Image size** | 640 × 640 |
| **Epochs** | 300 (early stopping, patience 100) |
| **Batch size** | Auto (−1) |
| **Optimizer** | Auto |
| **Learning rate** | 0.001 → 0.0001 (cosine) |
| **Momentum** | 0.98 |
| **Weight decay** | 0.005 |
| **Warmup epochs** | 3 |

</td>
<td valign="top" width="50%">

### 🎨 Data Augmentation

| Augmentation | Value |
|---|---|
| Mosaic | 1.0 |
| Flip up–down | 0.9 |
| Flip left–right | 0.9 |
| HSV hue / sat / value | 0.015 / 0.7 / 0.4 |
| Rotation | ±10° |
| Scale | 0.5 |
| Translation | 0.1 |
| Erasing | 0.4 |
| Auto augment | RandAugment |

</td>
</tr>
</table>

### 📦 Dataset

| Class | Instances |
|---|:---:|
| 📦 Box | ~200 |
| 🧱 Cement Bag | ~200 |

### 📈 Model Performance

| Metric | Value |
|---|:---:|
| **mAP@0.5** | 0.944 |
| **mAP@0.5:0.95** | 0.76 |
| **Precision** | 0.95 |
| **Recall** | 0.87 |
| **F1 score** | 0.90 @ confidence 0.136 |

### 📉 Training Convergence

Early stopping ended training after **286 epochs**. All three losses fell steadily:

| Loss | Start | End |
|---|:---:|:---:|
| Box loss | 1.96 | **0.45** |
| Classification loss | 4.21 | **0.27** |
| DFL loss | 2.05 | **0.86** |

### 🧮 Confusion Matrix

```
                     True
              Box    Cement Bag   Background
Predicted
Box           203        0           21
Cement Bag     0         0            0
Background    28         0            -

Box recall = 203 / 231 ≈ 88%  ·  21 background false positives
```

> ℹ️ The validation split contained only **Box** instances, so these metrics describe box detection. See the [Sample Results](#%EF%B8%8F-sample-results) section for the full plots.

📓 The full training pipeline is in [`notebooks/fine-tune-yolov11m-for-real-time-object-detection.ipynb`](notebooks/fine-tune-yolov11m-for-real-time-object-detection.ipynb), and every training output (curves, matrices, `results.csv`, `args.yaml`) is in [`training results/`](training%20results).

---

## 🖼️ Sample Results

> All images come from the [`training results/`](training%20results) folder.

### 📈 Training Progress

<div align="center">
<img src="training%20results/results.png" width="95%" alt="Training and validation losses and metrics per epoch"/>
<br><sub>Losses and metrics for every epoch, from the start of training to the early stop at epoch 286</sub>
</div>

### 🔍 Validation: Ground Truth vs Predictions

<table>
<tr>
<td width="50%" align="center"><img src="training%20results/val_batch0_labels.jpg" alt="Validation ground-truth labels"/><br><sub><b>Ground truth</b></sub></td>
<td width="50%" align="center"><img src="training%20results/val_batch0_pred.jpg" alt="Validation predictions"/><br><sub><b>Model predictions</b></sub></td>
</tr>
</table>

### 📊 Performance Curves

<table>
<tr>
<td width="50%" align="center"><img src="training%20results/PR_curve.png" alt="Precision-recall curve"/><br><sub><b>Precision–recall curve</b></sub></td>
<td width="50%" align="center"><img src="training%20results/F1_curve.png" alt="F1-confidence curve"/><br><sub><b>F1–confidence curve</b></sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="training%20results/P_curve.png" alt="Precision-confidence curve"/><br><sub><b>Precision–confidence curve</b></sub></td>
<td width="50%" align="center"><img src="training%20results/R_curve.png" alt="Recall-confidence curve"/><br><sub><b>Recall–confidence curve</b></sub></td>
</tr>
</table>

### 🧮 Confusion Matrices

<table>
<tr>
<td width="50%" align="center"><img src="training%20results/confusion_matrix.png" alt="Confusion matrix"/><br><sub><b>Raw counts</b></sub></td>
<td width="50%" align="center"><img src="training%20results/confusion_matrix_normalized.png" alt="Normalised confusion matrix"/><br><sub><b>Normalised</b></sub></td>
</tr>
</table>

<details>
<summary><b>🏷️ Dataset label distribution</b></summary>
<br>
<table>
<tr>
<td width="50%" align="center"><img src="training%20results/labels.jpg" alt="Label distribution"/><br><sub><b>Label statistics</b></sub></td>
<td width="50%" align="center"><img src="training%20results/labels_correlogram.jpg" alt="Label correlogram"/><br><sub><b>Label correlogram</b></sub></td>
</tr>
</table>
</details>

<details>
<summary><b>🧩 Training batches (with mosaic augmentation)</b></summary>
<br>
<table>
<tr>
<td width="33%"><img src="training%20results/train_batch0.jpg" alt="Training batch 0"/></td>
<td width="33%"><img src="training%20results/train_batch1.jpg" alt="Training batch 1"/></td>
<td width="33%"><img src="training%20results/train_batch2.jpg" alt="Training batch 2"/></td>
</tr>
</table>
</details>

---

## 🚀 Getting Started

### ✅ Prerequisites

- 🐍 Python 3.8 or higher
- 📦 pip
- 🎮 A GPU is recommended for real-time inference (CPU also works)

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Rayan1088/Factory-Production-Line-Multiprocessing-Tracking-System.git
cd Factory-Production-Line-Multiprocessing-Tracking-System
```

### 2️⃣ Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Add your model and videos

- 🧠 Put your fine-tuned YOLOv11 weights at `weights/best.pt`
- 🎥 Put your video files in the `video data/` folder
- 🛠️ Update the paths in `config.yaml` if needed

### 5️⃣ Run it

```bash
streamlit run app.py      # 🌐 Web dashboard
# or
python main.py            # 🖥️ Local multiprocessing mode
```

Then open **http://localhost:8501** in your browser.

---

## 🔧 Running Modes

<table>
<tr>
<th width="50%">🌐 Streamlit Web App</th>
<th width="50%">🖥️ Local Multiprocessing</th>
</tr>
<tr>
<td>

```bash
streamlit run app.py
```

- Runs in the browser
- Uses the Turso cloud database
- Headless OpenCV, ready for server deployment
- Progress bar and status indicators

</td>
<td>

```bash
python main.py
```

- Full OpenCV GUI windows
- Mouse callback to find line coordinates
- Keyboard controls: **Q** to quit, **S** to save
- True parallel processing with the `spawn` start method

</td>
</tr>
</table>

---

## ⚙️ Configuration

Every parameter lives in **`config.yaml`**:

```yaml
# 🧠 Model and video paths
MODEL_PATH: 'weights/best.pt'
VIDEO_SOURCE_1: 'video data/box.mp4'
VIDEO_SOURCE_2: 'video data/pac.mp4'

# 🎞️ Frame processing
SKIP_FRAMES_FOR_TRACKER_1: 2        # process every 3rd frame
SKIP_FRAMES_FOR_TRACKER_2: 10       # process every 11th frame
FRAME_WIDTH: 800
FRAME_HEIGHT: 500

# 🛰️ Tracking parameters
MAX_HISTORY_FOR_SAVE_IN_DICTIONARY: 100
MAX_FRAMES_MISSING: 30              # drop a track after N missing frames
MINIMUM_MOVEMENT_THRESHOLD: 5       # pixels

# 🗄️ Database
DATABASE_SAVE_TIME_INTERVAL: 60     # auto-save interval (seconds)
LOCAL_DB_PATH: 'tracking_data.db'
TURSO_DB_URL: 'libsql://your-database.turso.io'
TURSO_DB_TOKEN: 'your-token'

# ➖ Counting lines (x1, y1, x2, y2)
HORIZONTAL_LINE_1_FOR_TRACKER_1: [82, 332, 265, 332]
HORIZONTAL_LINE_2_FOR_TRACKER_1: [298, 332, 501, 332]
HORIZONTAL_LINE_3_FOR_TRACKER_1: [536, 332, 740, 332]
COUNTING_LINE_1_FOR_TRACKER_2: [386, 299, 515, 299]
```

> 🔐 **Tip:** keep your real `TURSO_DB_TOKEN` out of Git. Load it from an environment variable or from Streamlit secrets instead.

---

## 📊 Dashboard

| Page | What it shows |
|---|---|
| 🎥 **Video Processing** | Side-by-side live video feeds with tracking overlays |
| 🗄️ **Database Records** | Timestamped counts, downloadable as CSV |

**Controls:**

| Button | Action |
|---|---|
| ▶️ **Start Tracking** | Begin processing both videos |
| ⏹️ **Stop Processing** | Stop and clean up all trackers |
| 🔄 **Refresh Data** | Reload database records |
| 📥 **Download CSV** | Export counts for analysis |

---

## 🗄️ Database Schema

<table>
<tr>
<td valign="top" width="50%">

#### 📦 `tracking_box_counts`

| Column | Type | Description |
|---|---|---|
| `id` | INTEGER | Primary key (auto-increment) |
| `total_box_in` | INTEGER | Boxes moving into the zone |
| `total_box_out` | INTEGER | Boxes moving out of the zone |
| `date_time` | DATETIME | Record timestamp |

</td>
<td valign="top" width="50%">

#### 🧱 `tracking_cement_bag_counts`

| Column | Type | Description |
|---|---|---|
| `id` | INTEGER | Primary key (auto-increment) |
| `total_cement_bag_out` | INTEGER | Bags leaving the line |
| `date_time` | DATETIME | Record timestamp |

</td>
</tr>
</table>

---

## 📁 Project Structure

```
📦 Factory-Production-Line-Multiprocessing-Tracking-System
├── 🌐 app.py                       # Streamlit web application
├── 🚀 main.py                      # Multiprocessing entry point
├── ⚙️ config.yaml                  # Configuration parameters
├── 📋 requirements.txt             # Python dependencies
├── 🗄️ tracking_data.db             # Local SQLite database
├── 📜 LICENSE                      # MIT License
├── 📖 README.md
│
├── 📂 weights/
│   └── best.pt                     # Fine-tuned YOLOv11m model
│
├── 📂 video data/
│   ├── box.mp4                     # Box tracking video
│   └── pac.mp4                     # Cement bag tracking video
│
├── 📂 src/
│   ├── __init__.py
│   ├── tracker_1.py                # Box tracker (3 lines, in/out)
│   ├── tracker_2.py                # Cement bag tracker (1 line)
│   ├── multiprocessing.py          # Process management & monitoring
│   ├── databaseManager.py          # SQLite & Turso handler
│   ├── utils.py                    # YOLO loading, frame processing, drawing
│   ├── logger.py                   # Logging configuration
│   └── exception.py                # Custom exception handling
│
├── 📂 logs/
│   └── log_YYYY-MM-DD.log          # Daily log files
│
├── 📂 notebooks/
│   └── fine-tune-yolov11m-for-real-time-object-detection.ipynb
│
└── 📂 training results/
    ├── results.png / results.csv   # Per-epoch losses and metrics
    ├── PR_curve.png, F1_curve.png, P_curve.png, R_curve.png
    ├── confusion_matrix*.png
    ├── val_batch0_labels.jpg / val_batch0_pred.jpg
    ├── train_batch*.jpg, labels*.jpg
    └── args.yaml                   # Full training arguments
```

---

## 🧰 Tech Stack & Dependencies

| Package | Version | Purpose |
|---|:---:|---|
| `ultralytics` | 8.3.179 | YOLOv11 detection framework |
| `torch` / `torchvision` | — | Deep learning backend |
| `opencv-python-headless` | — | Video processing (headless for cloud) |
| `streamlit` | ≥ 1.28.0 | Web dashboard |
| `pandas` | — | Data handling |
| `numpy` | < 2 | Numerical computing |
| `libsql-client` | — | Turso database connection |
| `lap` | 0.5.12 | Linear assignment for tracking |
| `pyyaml` | — | Config parsing |

---

## 🤝 Contributing

Contributions are welcome! 🎉

1. 🍴 **Fork** the repository
2. 🌿 **Create** a feature branch: `git checkout -b feature/AmazingFeature`
3. 💾 **Commit** your changes: `git commit -m "Add AmazingFeature"`
4. 📤 **Push** the branch: `git push origin feature/AmazingFeature`
5. 🔃 **Open** a pull request

---

## 🙏 Acknowledgments

- [**Ultralytics YOLOv11**](https://docs.ultralytics.com/): state-of-the-art object detection
- [**Streamlit**](https://streamlit.io/): fast web app development
- [**Turso**](https://turso.tech/): edge database for global deployment
- [**OpenCV**](https://opencv.org/): computer vision library
- [**Kaggle**](https://kaggle.com/): GPU resources for model training

---

## 📬 Contact & Support

For questions, technical support, research collaboration or suggestions about this project, feel free to get in touch.

**Developer & Researcher:** Md Rayan

[![Email](https://img.shields.io/badge/Email-mrrayan27%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mrrayan27@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rayan-rayan-b2019a160/)
[![GitHub](https://img.shields.io/badge/GitHub-Rayan1088-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rayan1088)

- 📧 Email: [mrrayan27@gmail.com](mailto:mrrayan27@gmail.com)
- 💼 LinkedIn: [LinkedIn Profile](https://www.linkedin.com/in/rayan-rayan-b2019a160/)

---

## 📜 License

Released under the [MIT License](LICENSE).

<div align="center">

<br>

**Built by [Md Rayan](https://github.com/Rayan1088)**

⭐ *If you found this useful, consider starring the repo!* ⭐

</div>
