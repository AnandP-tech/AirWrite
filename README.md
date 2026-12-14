# AirWrite – Virtual Handwriting System

AirWrite is a computer vision-based virtual drawing application that allows users to draw and erase on a digital canvas using hand gestures in front of a webcam.

The project uses **MediaPipe Hands** for real-time hand tracking and **OpenCV** for image processing and drawing operations.

## Features

- Real-time hand tracking using a webcam.
- Index finger-based virtual drawing.
- Persistent drawing canvas.
- Gesture-based drawing control.
- Fist gesture-based eraser.
- Real-time visual feedback.

## Technologies Used

- Python
- OpenCV
- MediaPipe
- NumPy

## Hand Gesture Controls

| Hand Gesture | Action |
|---|---|
| Index finger raised | Draw |
| Index and middle fingers raised | Stop drawing |
| Closed fist | Erase |

## Project Structure

```text
AirWrite/
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd AirWrite
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

Windows Git Bash:

```bash
source .venv/Scripts/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
python main.py
```

## How It Works

1. The webcam captures real-time video using OpenCV.
2. MediaPipe Hands detects 21 hand landmarks.
3. The index fingertip coordinates are extracted.
4. Normalized landmark coordinates are converted into pixel coordinates.
5. OpenCV draws continuous lines between consecutive fingertip positions.
6. Hand gestures determine whether the application should draw, stop drawing, or erase.

## Future
