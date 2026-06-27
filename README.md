# 🎯 Object Detection and Tracking Using YOLOv8 & Deep SORT

**CodeAlpha AI Internship — Task 4**

A real-time Object Detection and Multi-Object Tracking system built using **Python**, **YOLOv8**, **Deep SORT**, and **OpenCV**. The application processes a video file, detects multiple objects in each frame, and assigns a unique tracking ID to each detected object for continuous tracking throughout the video.

---

## ✨ Features

* Detects multiple objects using the **YOLOv8** pre-trained model
* Tracks detected objects using **Deep SORT**
* Assigns a **unique tracking ID** to every detected object
* Displays real-time **bounding boxes** with tracking IDs
* Processes video frame-by-frame using **OpenCV**
* Lightweight and suitable for real-time object tracking

---

## 🛠️ Tech Stack

| Component            | Technology           | Purpose                                  |
| -------------------- | -------------------- | ---------------------------------------- |
| Programming Language | Python               | Core development                         |
| Computer Vision      | OpenCV               | Video processing and visualization       |
| Object Detection     | YOLOv8 (Ultralytics) | Detect objects in video frames           |
| Object Tracking      | Deep SORT            | Maintain object identities across frames |

---

## ⚙️ How It Works

1. Load the pre-trained **YOLOv8** model.
2. Initialize the **Deep SORT** tracker.
3. Open the input video using OpenCV.
4. Detect objects in every frame using YOLOv8.
5. Pass detections to Deep SORT.
6. Assign unique tracking IDs to detected objects.
7. Draw bounding boxes and tracking IDs.
8. Display the processed video in real time.
9. Press **Q** to exit the application.

---

## 🚀 How to Run

### Step 1 — Clone the Repository

```bash
git clone https://github.com/codinghub37/Object-Detection-and-Tracking-Using-YOLOv8-and-DeepSORT.git
```

### Step 2 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3 — Place the Video

Put your input video inside the **vedio** folder.

Example:

```text
vedio/video.mp4
```

### Step 4 — Run the Project

```bash
python main.py
```

---

## 📂 Project Structure

```text
Object-Detection-and-Tracking/
│── vedio/
│   └── video.mp4
│── main.py
│── yolov8n.pt
│── requirements.txt
└── README.md
```

---

## 📦 Dependencies

```text
ultralytics
opencv-python
deep-sort-realtime
numpy
```

Install them using:

```bash
pip install -r requirements.txt
```

---

## 📸 Output

The application displays:

* Real-time detected objects
* Bounding boxes
* Unique Tracking IDs
* Live processed video

---

## 🔮 Future Enhancements

* Webcam support
* Save processed output video
* Display object class names with IDs
* Vehicle counting
* Speed estimation
* Line crossing detection
* Streamlit-based web interface

---

## 🙏 Acknowledgements

This project was developed as part of the **CodeAlpha AI Internship – Task 4**.

Special thanks to **CodeAlpha** for providing the opportunity to build practical AI and Computer Vision projects.

---

## 👨‍💻 Author

**GitHub:** eisha younas

If you found this project helpful, consider giving it a ⭐ on GitHub.

---

**#CodeAlpha #Python #YOLOv8 #DeepSORT #OpenCV #ComputerVision #ObjectDetection #ObjectTracking #ArtificialIntelligence #MachineLearning**
