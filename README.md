# Real-Time Object Detection System

> A computer vision project that brings AI-powered object detection to life through a live webcam feed.

## 🚀 Overview

VisionX AI is a real-time object detection application built using Python, OpenCV and the MobileNet-SSD deep learning model. It captures live video from a webcam, identifies objects in each frame and displays their predicted labels, confidence scores and bounding boxes.

The project explores how pretrained deep learning models can be integrated into practical computer vision applications.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| OpenCV | Image processing, webcam access and visualization |
| MobileNet-SSD | Pretrained object detection model |
| Caffe | Model architecture and trained weights |
| NumPy | Numerical operations and visualization colors |

## ✨ Key Features

- **Real-Time Detection:** Identifies objects directly from a webcam feed.
- **Multiple Object Recognition:** Detects multiple objects within a single frame.
- **Visual Bounding Boxes:** Highlights detected objects with colored rectangles.
- **Confidence Scores:** Displays prediction confidence alongside object labels.
- **Live Video Processing:** Processes continuous camera frames using OpenCV.
- **Pretrained Model Integration:** Uses MobileNet-SSD for object classification and localization.

## 🎮 What You Can Do

- Start the application and access your webcam.
- Show different objects in front of the camera.
- View detected object names in real time.
- Observe bounding boxes around identified objects.
- Check the confidence score associated with each prediction.

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `ESC` | Stop detection and close the application |

## ⚙️ How It Works

1. **Model Loading:** Loads the MobileNet-SSD architecture and pretrained weights from the models directory.
2. **Camera Initialization:** Opens the default webcam using OpenCV.
3. **Frame Capture:** Continuously captures frames from the camera.
4. **Preprocessing:** Resizes frames and converts them into the required input format.
5. **Object Detection:** Passes the processed frames through the MobileNet-SSD model.
6. **Prediction Filtering:** Filters detections using a minimum confidence threshold.
7. **Visualization:** Draws bounding boxes and displays predicted object labels and confidence scores.
8. **Live Output:** Displays the processed video until the user presses ESC.

## ▶️ Getting Started

### Prerequisites

- Python 3.x
- Webcam
- pip package manager

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Divyanand-Straw/VisionX-AI.git
cd VisionX-AI
```

**2. Install dependencies**

```bash
pip install opencv-python numpy
```

**3. Run the application**

```bash
python main.py
```

Make sure the pretrained model files are available inside the `models/` directory.

## 📂 Project Structure

```text
VisionX-AI/
│
├── models/
│   ├── MobileNetSSD_deploy.caffemodel
│   └── MobileNetSSD_deploy.prototxt
│
├── main.py
├── doggy.jpg
├── people.jpg
├── room.jpg
└── street.jpg
```

## 🧠 What I Learned

- Understanding the fundamentals of computer vision and object detection.
- Integrating pretrained deep learning models into Python applications.
- Working with OpenCV's DNN module.
- Accessing and processing live webcam streams.
- Understanding image preprocessing and model inference.
- Working with confidence thresholds and object classification.
- Visualizing model predictions using bounding boxes and labels.

## 🔮 Future Improvements

- Add face detection and facial recognition capabilities.
- Train or fine-tune a model using a custom dataset.
- Improve detection accuracy and confidence filtering.
- Add object tracking across consecutive video frames.
- Build a graphical user interface for camera controls.
- Support image and video file input alongside webcam detection.
- Display detection statistics and object counts.

## 📌 Project Information

**Project:** Real-Time Object Detection  
**Domain:** Artificial Intelligence & Machine Learning  
**Category:** Computer Vision  
**Implementation:** Python

---

*Built as a hands-on exploration of AI, deep learning and real-time computer vision.*
