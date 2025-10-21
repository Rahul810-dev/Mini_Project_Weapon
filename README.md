# Weapon Detection Web App (Flask + YOLOv8)

This project is a weapon detection web application built using **Python Flask** with **HTML, CSS, and JavaScript** for the frontend.  
It uses a custom-trained **YOLOv8 model (best.pt)** to detect weapons like **knives and handguns** in images, videos, and live webcam feeds.  
The goal of this project is to reduce manual human monitoring and enhance public safety by automatically identifying potential weapons in surveillance footage.

---

## Features

- Detects weapons (knife, handgun) using YOLOv8.
- Supports three modes of detection:
  - **Image Upload** – Detects weapons in uploaded images.
  - **Video Upload** – Processes video files frame-by-frame for detection.
  - **Webcam Detection** – Performs real-time weapon detection through a webcam feed.
- Provides **detection results visualization** with bounding boxes.
- Includes **analytics and performance pages** for visual summaries using bar charts.
- Model trained on **4,000+ labeled images** for accurate classification.

---

## Tech Stack

**Backend:** Python Flask  
**Frontend:** HTML, CSS, JavaScript  
**AI Model:** YOLOv8 (Ultralytics)  
**Libraries Used:** OpenCV, Pillow, Torch, NumPy, Flask, Werkzeug

---

## Folder Structure

weapon-detection/
│
├── app.py                  # Main Flask application  
├── best.pt                 # Trained YOLOv8 model weights  
├── templates/              # HTML templates  
│   ├── index.html  
│   ├── image.html  
│   ├── video.html  
│   ├── webcam.html  
│   ├── chart.html  
│   └── performance.html  
├── uploads/                # Stores uploaded files  
├── static/                 # CSS, JS, and images  
├── runs/                   # YOLO output folder (auto-created)  
├── requirements.txt  
└── README.md  

---

## Installation

1. **Clone the repository**
   ```bash

2. Create and activate virtual environment
python -m venv venv
venv\Scripts\activate        # For Windows
source venv/bin/activate     # For Linux/Mac

3. Install dependencies
pip install -r requirements.txt


4. Place the trained model file
Add your best.pt model file to the root directory.

5. Run the application
python app.py --port 5000

6. Open in browser
http://localhost:5000

How It Works:

Image Detection
i.Upload an image on the image page.
ii.The YOLOv8 model detects weapons and returns an annotated image.

Video Detection
i.Upload a .mp4 file.
ii.The system processes each frame and generates an output video with detections.

Webcam Detection
i.Streams webcam feed through /video_feed.
ii.Runs real-time YOLOv8 inference and displays annotated results.

Analytics
i.Detection results are visualized in a bar chart on the analytics page.

Example Routes:
Route	Description
/ or /index	Home page
/image	Image upload and prediction
/video	Video upload page
/webcam	Live webcam detection
/video_feed	Real-time webcam video stream
/chart	Detection analytics page
/performance	Model performance visualization page

Requirements:
flask
ultralytics
torch
opencv-python
pillow
numpy
werkzeug

Future Improvements:
i.Add authentication for admin access.
ii.Store detection history in a database.
iii.Improve chart analytics with more data insights.
iv.Add REST API endpoints for external integration.
v.Deploy with Docker for easier setup.

Ethical and Privacy Considerations: 
i.This project is intended for research and safety enhancement only.
ii.The model may produce false positives or negatives; manual verification is necessary.
iii.Respect local laws and privacy policies when using webcam or surveillance footage.
iv.Dataset sources should be documented to ensure fairness and transparency.

   git clone <repository-url>
   cd weapon-detection
