# 🎯 Object Detection and Tracking Using YOLOv8 & Deep SORT

**CodeAlpha AI Internship — Task 4**

A real-time Object Detection and Multi-Object Tracking system developed using **Python**, **YOLOv8**, **Deep SORT**, and **OpenCV**. The application processes a video file, detects objects in each frame, and assigns a unique tracking ID to maintain object identities across consecutive frames.

---

# 📌 Project Overview

This project demonstrates how **Computer Vision** and **Artificial Intelligence** can be combined to perform accurate object detection and tracking in videos. The **YOLOv8** model detects objects in each frame, while **Deep SORT** tracks detected objects by assigning unique IDs, enabling continuous tracking throughout the video.

Developed as part of the **CodeAlpha AI Internship – Task 4**.

---

# ✨ Features

* 🚀 Real-time object detection using **YOLOv8**
* 🎯 Multi-object tracking using **Deep SORT**
* 🆔 Assigns a unique tracking ID to every detected object
* 📦 Draws bounding boxes around tracked objects
* 🎥 Processes video files using OpenCV
* ⚡ Lightweight and efficient implementation

---

# 🛠️ Technologies Used

| Technology           | Purpose                          |
| -------------------- | -------------------------------- |
| Python               | Programming Language             |
| OpenCV               | Video Processing & Visualization |
| YOLOv8 (Ultralytics) | Object Detection                 |
| Deep SORT            | Multi-Object Tracking            |
| NumPy                | Numerical Operations             |

---

# 📂 Project Structure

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

# ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/codinghub37/Object-Detection-and-Tracking-Using-YOLOv8-and-DeepSORT.git
```

### 2. Navigate to the Project Directory

```bash
cd Object-Detection-and-Tracking-Using-YOLOv8-and-DeepSORT
```

### 3. Install Required Packages

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Project

Place your input video inside the **vedio** folder.

Run the application:

```bash
python main.py
```

---

# 🔄 Workflow

1. Load the YOLOv8 pre-trained model.
2. Initialize the Deep SORT tracker.
3. Read the input video using OpenCV.
4. Detect objects in each frame.
5. Send detections to Deep SORT.
6. Assign unique tracking IDs.
7. Draw bounding boxes and IDs.
8. Display the processed video.
9. Press **Q** to exit.

---

# 📦 Required Libraries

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

# 📸 Output

The application displays:

* Object Detection
* Bounding Boxes
* Tracking IDs
* Real-time Video Output

---

# 🚀 Future Enhancements

* Webcam support
* Save processed output video
* Display object class names
* Vehicle counting
* Speed estimation
* Line crossing detection
* Streamlit web interface

---

# 🙏 Acknowledgements

This project was developed as part of the **CodeAlpha AI Internship**.

Special thanks to the **CodeAlpha Team** for providing an opportunity to build practical AI and Computer Vision projects.

---

# 👨‍💻 Author

**GitHub:** Eisha Younas

If you found this project helpful, consider giving it a ⭐ on GitHub.

---

## 📄 License

This project is intended for educational and learning purposes as part of the CodeAlpha AI Internship.

---

**#CodeAlpha #ArtificialIntelligence #Python #ComputerVision #YOLOv8 #DeepSORT #OpenCV #ObjectDetection #ObjectTracking #MachineLearning**
