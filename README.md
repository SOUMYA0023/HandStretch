# 🐍 HandStretch — Stretch Visuals with Your Palms 🖐️

👋 **Welcome to HandStretch!** This is a small demo that controls a stylized canvas using hand gestures from your webcam. Move your palms apart to stretch the colored panels, pinch to compress, or open your hand to highlight the UI.

🔧 **Built with:**
- 📸 OpenCV
- ✋ MediaPipe Hands
- 🖼️ PyQt5

---

## 🚀 Quick Start

### 📋 Requirements

- 🐍 Python 3.8+
- 📷 A webcam

### 💻 Install (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### ▶️ Run the demo

```powershell
python main.py
```

---

## 🎯 What it does

- 👁️ **Top panel**: Live webcam with gesture overlays
- 🎨 **Bottom panel**: Stacked colored panels that animate based on gestures

### 🖐️ Gesture mapping

- ✊ **Pinch** — Thumb + index finger close: Compresses the panels
- 🖐️ **Open** — Most fingers extended: Neutral/highlight state
- 🤏 **Stretch** (TwoHand Distance) — Palms apart: Stretches the panels (the main interaction)

---

## 🆕 New Features

### ⏱️ Interaction Timer
- Tracks how long you've been using the application
- Displays elapsed time in seconds

### 📜 Gesture History
- Shows the last 10 detected gestures with timestamps
- Helps you understand your interaction patterns

### 📸 Screenshot Button
- Capture and save your favorite gesture moments
- Easy one-click screenshot functionality

---

## 📁 Files

- `main.py` — PyQt5 GUI and application entry
- `gestures.py` — MediaPipe wrapper and gesture helpers
- `ui_styles.py` — Color constants and layout sizes
- `requirements.txt` — Pip packages to install

---

## 🤝 Code of Conduct

This project follows a simple, friendly code of conduct: be respectful, be constructive.

If you need to report an issue or conduct concern, open a GitHub issue and tag @tubakhxn.

---

## 🤝 Contributing & Credit

If you want to contribute, fork the repo and open a pull request. For small changes (typos, readme tweaks) a direct PR is fine.

---

## 📄 License

MIT License

Copyright (c) 2025 Soumya Suman Kar

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.