#  Real-Time Facial & Hand Landmark Detection using MediaPipe

##  Description
This project implements **real-time facial and hand landmark detection** using the **MediaPipe Holistic model** and **OpenCV**.  
It captures live video from a webcam and accurately detects **face mesh landmarks**, **left hand landmarks**, and **right hand landmarks**, while displaying the **real-time FPS**.

This project highlights practical skills in **computer vision**, **real-time video processing**, and **Python-based AI applications**, making it suitable for **internship and job portfolios**.

---

##  Features
-  Live webcam video capture  
-  Facial landmark detection (Face Mesh)  
-  Left and right hand landmark detection  
-  Real-time FPS display  
-  Clean and smooth landmark visualization  

---

## Tech Stack
- **Python**
- **OpenCV**
- **MediaPipe**
- **Time Module**

---

##  Project Structure

---

##  Installation

### Step 1: Clone the Repository
```bash
git clone https://github.com/your-username/facial-hand-landmark-detection.git
cd facial-hand-landmark-detection
````
### Step 2: Install Required Libraries
```bash
pip install opencv-python mediapipe
````
### To Run the project
````bash
python landmark_detection.py
````

---

##  How to Run the Project

- Webcam opens automatically  
- Facial and hand landmarks appear in real time  
- FPS is shown on the top-left corner  
- Press **`q`** to exit the application  

---

##  How the Project Works

1. Captures live video frames using **OpenCV**.  
2. Converts frames from **BGR to RGB** for **MediaPipe** processing.  
3. MediaPipe Holistic model detects:
   - Facial landmarks  
   - Left hand landmarks  
   - Right hand landmarks  
4. Detected landmarks are drawn using MediaPipe drawing utilities.  
5. FPS is calculated using frame time difference and displayed on the screen.  

---

##  Applications

- Gesture recognition systems  
- Face and hand tracking applications  
- Human–Computer Interaction (HCI)  
- Computer vision learning projects  
- AR/VR preprocessing pipelines  

---

##  Future Enhancements

- Add full-body pose landmark detection  
- Implement gesture recognition logic  
- Save landmark data for analysis  
- Integrate machine learning models  
