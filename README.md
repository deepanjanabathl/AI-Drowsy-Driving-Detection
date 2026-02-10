# AI-Based Drowsy Driving Detection System

## Description
This project detects driver drowsiness in real time using facial landmark detection and the Eye Aspect Ratio (EAR) algorithm. If prolonged eye closure is detected, an audio alert is triggered to help prevent road accidents.

## Technologies Used
- Python
- OpenCV
- dlib
- NumPy
- Pygame
- Tkinter

## Features
- Real-time face and eye detection
- Eye Aspect Ratio (EAR) based drowsiness detection
- Audio alert system to warn the driver
- Live camera feed monitoring

## How It Works
1. Webcam captures live video feed.
2. Facial landmarks are detected using dlib.
3. Eye Aspect Ratio (EAR) is calculated from eye landmarks.
4. If EAR falls below a fixed threshold (EAR < 0.25) for a continuous duration, the system detects drowsiness.
5. An audio alarm is triggered to alert the driver.

## How to Run
```bash
pip install -r requirements.txt
python main.py
