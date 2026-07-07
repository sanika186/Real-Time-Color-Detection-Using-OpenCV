# 🎨 Real-Time Color Detection Using OpenCV

A Computer Vision project that performs real-time color detection using a webcam and the HSV (Hue, Saturation, Value) color space. This project demonstrates how OpenCV can isolate and visualize specific colors such as Red, Green, and Blue using HSV color masking techniques.

---

## 📌 Project Overview

This project captures live video from a webcam and converts each frame from the BGR color space to the HSV color space. Different HSV ranges are used to create masks that detect specific colors in real time.

The project includes individual implementations for Red, Green, and Blue color detection, along with a combined implementation for detecting multiple colors simultaneously.

---

## 🚀 Features

- 📷 Real-time webcam video capture
- 🎨 HSV color space conversion
- 🔴 Red color detection
- 🟢 Green color detection
- 🔵 Blue color detection
- ⚪ Detection of every color except white
- 🖥️ Live visualization using OpenCV
- 🧠 Multiple color detection in a single program

---

## 🛠️ Technologies Used

- Python
- OpenCV
- NumPy

---

## 📂 Project Structure

```
Real-Time-Color-Detection-Using-OpenCV
│
├── output_samples/
│   ├── red_color_detection.png
│   ├── blue_color_detection.png
│   ├── green_color_detection.png
│   
├── CV1_capture_videos.py
├── CV2_Red_Color_Mask.py
├── CV3_Blue_Color_Mask.py
├── CV4_Green_Color_Mask.py
├── CV5_Every_Color_Except_White.py
├── test_HSV_Color.py
├── README.md
└── requirements.txt
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/your-username/Real-Time-Color-Detection-Using-OpenCV.git
```

### Navigate to the project directory

```bash
cd Real-Time-Color-Detection-Using-OpenCV
```

### Install the required dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

Run the required Python file using:

```bash
python filename.py
```

### Available Modules

| File | Description |
|------|-------------|
| CV1_capture_videos.py | Captures live webcam video |
| CV2_Red_Color_Mask.py | Detects red color |
| CV3_Blue_Color_Mask.py | Detects blue color |
| CV4_Green_Color_Mask.py | Detects green color |
| CV5_Every_Color_Except_White.py | Detects every color except white |
| test_HSV_Color.py | Detects multiple colors simultaneously |

Press **ESC** to exit the application.

---

## 📷 Output Samples

The repository includes sample outputs inside the **output_samples** folder.

- 🔴 Red Color Detection
- 🔵 Blue Color Detection
- 🟢 Green Color Detection
- ⚪ Every Color Except White
- 🎨 Combined Color Detection

---

## ⚙️ Working Process

1. Capture live webcam frames.
2. Convert each frame from BGR to HSV color space.
3. Define HSV ranges for the target color.
4. Create a binary mask using `cv2.inRange()`.
5. Apply the mask using `cv2.bitwise_and()`.
6. Display the detected color in real time.

---

## 💡 Applications

- Color-Based Object Detection
- Computer Vision
- Robotics
- Industrial Automation
- Image Processing
- Smart Surveillance
- Object Tracking (Foundation)

---

## 📈 Future Improvements

- Add object tracking using contours
- Draw bounding boxes around detected objects
- Detect additional colors (Yellow, Orange, Purple, etc.)
- Improve detection accuracy under different lighting conditions
- Build a GUI application
- Deploy as a desktop application

---

## 📚 Requirements

- Python 3.x
- OpenCV
- NumPy
- Webcam

---

## 👩‍💻 Author

**Sanika Kulkarni**

B.Tech – Artificial Intelligence and Data Science

---

## ⭐ Support

If you found this project useful, consider giving this repository a ⭐ on GitHub.
