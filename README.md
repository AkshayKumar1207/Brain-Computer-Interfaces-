Mind-Driven Interaction System (EEG + Camera Control)

A Hybrid Brain–Computer Interface for Real-Time Hands-Free Control

⭐ Overview

The Mind-Driven Interaction System is a hybrid BCI (Brain–Computer Interface) project that combines:

EEG-based mental command detection,

Camera-based cursor control, and

Blink / jaw-clench–based click actions

to create a fully contactless human–computer interaction system.

Built using Python, OpenCV, Scikit-Learn, and a DIY EEG headset, this system enables users to:

Control a cursor with head movements

Click using eye blinks

Trigger game actions with mental focus or jaw clench

Perform real-time hybrid EEG + Camera fusion control

🧠 Features
✔ EEG Mental Command Detection

Collects EEG signals (ESP32-based headset)

Trains ML models (SVM, ANN, RF, LR, KNN)

Predicts: focus, relax, jaw-clench, etc.

Real-time classification using model.pkl + scaler.pkl

✔ Camera-Based Cursor Control

Facial landmark detection

Head pose estimation → Cursor movement

Eye blink detection → Click action

Works fully hands-free

✔ Hybrid Control System

Combines EEG + Camera inputs

Multi-threaded system for real-time performance

Outputs mouse and keyboard events (PyAutoGUI)

📁 Project Structure
BCI-MAIN/
│
├── signal/
│   ├── signal.ino              # EEG firmware (ESP32/Arduino)
│   ├── collect.py              # EEG data collection script
│   ├── eye_control.py          # Camera-based cursor control
│   ├── hybrid_control.py       # EEG + Camera fusion controller
│   ├── jaw_clench.py           # EMG/Jaw-clench detection
│   ├── prediction.py           # Real-time EEG prediction
│   ├── Prediction.ipynb        # Model training notebook
│   ├── model.pkl               # Trained ML model
│   ├── scaler.pkl              # Feature scaler
│   ├── sample.csv              # Collected EEG dataset
│   ├── signal.csv              # Collected EEG dataset
│   └── requirements.txt        # Python dependencies

🏗️ System Architecture
EEG Headset → Arduino ESP32 → signal.ino
                                   ↓
                          collect.py → CSV Data
                                   ↓
       ML Training (Prediction.ipynb) → model.pkl + scaler.pkl
                                   ↓
                         prediction.py → EEG Commands
                                   ↓
Camera Input → eye_control.py → Cursor + Blink Click
                                   ↓
Hybrid Control → hybrid_control.py → Final Actions

🚀 How to Run the Project
1️⃣ Install Dependencies
pip install -r requirements.txt

2️⃣ Upload Firmware to ESP32

Open signal.ino in Arduino IDE → flash to device.

3️⃣ Collect EEG Data (Optional for training)
python collect.py

4️⃣ Run Camera Control
python eye_control.py

5️⃣ Run EEG-Only Prediction
python prediction.py

6️⃣ Run Hybrid System (EEG + Camera)
python hybrid_control.py

🔍 Technologies Used
Component	Technology
BCI Hardware	DIY EEG, ESP32
Machine Learning	scikit-learn, NumPy, SciPy
Camera Tracking	OpenCV, MediaPipe
UI Control	PyAutoGUI
Programming	Python
Architecture	Multi-threading, Queues
📈 Results

EEG classification accuracy: ~85%

Camera tracking latency: <10 ms

Reliable blink-based clicking

Smooth hybrid interaction for games & accessibility

