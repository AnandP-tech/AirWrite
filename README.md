AirWrite – Virtual Handwriting System

AirWrite is a computer vision-based virtual drawing application that allows users to draw and erase on a digital canvas using hand gestures in front of a webcam.

The project uses MediaPipe Hands for real-time hand tracking and OpenCV for image processing and drawing operations.

Features

Real-time hand tracking using a webcam.

Index finger-based virtual drawing.

Persistent drawing canvas.

Gesture-based drawing control.

Fist gesture-based eraser.

Real-time visual feedback.

Technologies Used

Python

OpenCV

MediaPipe

NumPy

Hand Gesture Controls

Hand Gesture

Action

Index finger raised

Draw

Index and middle fingers raised

Stop drawing

Closed fist

Erase

Project Structure

AirWrite/
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore

Installation and Setup

1. Clone the repository

git clone YOUR_REPOSITORY_URL

2. Navigate to the project folder

cd AirWrite

3. Create a virtual environment

python -m venv .venv

4. Activate the virtual environment

Windows Git Bash:

source .venv/Scripts/activate

5. Install dependencies

pip install -r requirements.txt

6. Run the application

python main.py

How It Works

The webcam captures real-time video using OpenCV.

MediaPipe Hands detects 21 hand landmarks.

The index fingertip coordinates are extracted.

Normalized landmark coordinates are converted into pixel coordinates.

OpenCV draws continuous lines between consecutive fingertip positions.

Hand gestures determine whether the application should draw, stop drawing, or erase.

Future Improvements

Multiple drawing colours.

Adjustable pen and eraser thickness.

Clear canvas functionality.

Improved gesture recognition.

On-screen gesture instructions.

Author

Anand

Developed as a hands-on Computer Vision project to explore real-time hand tracking and gesture-based interaction.
