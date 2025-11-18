
````markdown
# Eye Mouse Control  
Control your computer mouse using only your eye movements and blinks.

## Table of Contents  
- [Overview](#overview)  
- [Features](#features)  
- [Technologies](#technologies)  
- [Getting Started](#getting-started)  
  - [Prerequisites](#prerequisites)  
  - [Installation](#installation)  
  - [Usage](#usage)  
- [How it Works](#how-it-works)  
- [Project Structure](#project-structure)  
- [Limitations & Known Issues](#limitations-and-known-issues)  
- [Future Improvements](#future-improvements)  
- [License](#license)  

## Overview  
This project allows you to **control your mouse cursor** and perform mouse clicks using **only your eye movements and blinks**, using a webcam. It’s designed for hands-free interaction, accessibility use-cases, and experiments in human–computer interaction.

## Features  
- Real-time eye tracking (via webcam)  
- Cursor movement based on gaze direction  
- Blink detection to simulate mouse clicks (e.g., left-click, right-click)  
- Lightweight and simple setup  
- Cross-platform friendly (with standard Python tools)  

## Technologies  
- Python  
- OpenCV (for video capture and image processing)  
- Facial/eye landmark detection (e.g., via MediaPipe, dlib, etc.)  
- PyAutoGUI (or similar) for sending mouse commands  
- Any additional libraries noted in `requirements.txt`

## Getting Started  

### Prerequisites  
- A webcam connected to your system  
- Python 3.x installed  
- The libraries listed in `requirements.txt` installed  

### Installation  
```bash  
git clone https://github.com/Nehaaa1402/Eye_Mouse_Control.git  
cd Eye_Mouse_Control  
pip install -r requirements.txt  
````

### Usage

1. Launch your system in a well-lit area so your face and eyes are clearly visible to the webcam.
2. Run the main script:

   ```bash
   python eye.py  
   ```

   (Or whatever the primary file is in your repo.)
3. Use your eyes to move the cursor:

   * Look left/right/up/down → cursor moves accordingly
   * Blink or perform a defined gesture → triggers a mouse click
4. Press `q` (or the designated key) to quit the application.

## How it Works

1. The webcam captures a live video feed of your face.
2. The code detects your facial landmarks (especially eye region) and tracks key parameters (like eye centre, eyelid distance).
3. Based on gaze direction and/or eye region movement, the script translates these into cursor movements.
4. Blink detection or specific eye gestures are mapped to mouse click events.
5. Mouse commands are sent to the operating system via a library such as PyAutoGUI.

## Project Structure

```
Eye_Mouse_Control/
│
├── eye.py                # Main script for eye-based mouse control  
├── requirements.txt      # Python dependencies  
├── README.md             # This file  
└── …                     # (Other modules or support files)
```

## Limitations & Known Issues

* Accuracy depends heavily on lighting, webcam quality, and background.
* Gaze tracking may be less precise without calibration.
* Unintended blinks or head movements might trigger false clicks.
* Some OS or window focus issues might interfere with mouse control.
* Does not yet support multi-monitor setups (unless configured).

## Future Improvements

* Add calibration step to improve accuracy for each user.
* Support configurable gestures beyond blinks (e.g., wink, eyebrow raise).
* Integrate machine-learning models for better gaze estimation.
* Add a GUI for settings (sensitivity, click type, disable/enable zones).
* Extend support for right-click, double-click, drag operations.
* Improve cross-platform robustness (macOS, Linux, Windows).

