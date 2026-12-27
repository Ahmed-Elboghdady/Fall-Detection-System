# AI Fall Detection & Alert System

A real-time prototype that combines pose estimation, temporal action classification, and cloud alerts to detect possible falls.

## How it works

1. **YOLOv8-Pose** extracts human keypoints from video frames.
2. A **Vision Transformer (ViT)** analyzes motion sequences to classify fall and non-fall activity.
3. Confirmed events are sent to **Firebase Realtime Database** for alert handling.

## Technology

- Python, PyTorch, Ultralytics YOLOv8-Pose, OpenCV
- Kotlin Android app
- Firebase Realtime Database

## Repository layout

- Ai_Model/ — AI model code
- Firebase_Scripts/ — Firebase-related scripts
- Mobile_App/ — Android application
- requirements.txt — Python dependencies

## Getting started

Clone the repository:

```bash
git clone https://github.com/Ahmed-Elboghdady/Fall-Detection-System.git
cd Fall-Detection-System
pip install -r requirements.txt
```

Set up Firebase and Android app configuration for your own Firebase project before running the alert workflow. Keep private credentials and service configuration out of the repository.
