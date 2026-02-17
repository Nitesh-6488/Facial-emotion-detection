
```markdown
# 🎭 Real-Time Facial Expression Detection

A lightweight Python application that uses computer vision and deep learning to detect human faces and predict emotions in real-time via webcam.

## 🚀 Features

* **Real-time Analysis:** Detects 7 dominant emotions (Happy, Sad, Angry, Neutral, Surprise, Fear, Disgust).
* **Live Visualization:** Draws bounding boxes and labels directly on the video feed.
* **Robust Error Handling:** Includes custom fixes for Windows terminal encoding (Unicode/Emoji errors).
* **Multi-Face Support:** Capable of analyzing multiple faces in a single frame.

## 🛠️ Prerequisites

Ensure you have **Python 3.10+** installed. You will need the following dependencies:

* **OpenCV:** For video capture and image processing.
* **DeepFace:** For the pre-trained emotion recognition models.
* **TF-Keras:** Required for compatibility with newer TensorFlow versions.

## 📦 Installation

1.  **Clone or Download** this repository.
2.  **Install the required libraries** using pip:

```bash
pip install deepface opencv-python tf-keras

```

> **Note:** If you run into issues with TensorFlow, `tf-keras` is strictly required for this script to run on modern Python environments.

## 🚦 Usage

1. Connect your webcam.
2. Run the main script:

3. **First Run Note:** The script will automatically download the pre-trained weights (`facial_expression_model_weights.h5`) to your home directory. This may take a few minutes.
4. **To Exit:**
* Press **'q'** on your keyboard.
* **OR** click the 'X' button on the window.



## 🔧 Troubleshooting Common Errors

### 1. `UnicodeEncodeError: 'charmap' codec can't encode...`

**Cause:** Windows terminals often struggle to print the emojis (🔗, 💥) used by DeepFace's progress bar.
**Fix:** This script includes a built-in fix at the top of the file:

```python
import sys, io
sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')

```

### 2. `ModuleNotFoundError: No module named 'tf_keras'`

**Cause:** Newer versions of TensorFlow (2.16+) have separated Keras.
**Fix:** Run `pip install tf-keras`.

### 3. Laggy/Slow Video Feed

**Cause:** The default detection model (RetinaFace) is very accurate but computationally heavy.
**Fix:** Edit `main.py` to use the faster OpenCV backend:

```python
results = DeepFace.analyze(..., detector_backend='opencv')

```

## 📂 Project Structure

```text
├── main.py              # The primary script
├── README.md            # This documentation
└── .deepface/           # (Auto-generated) Stores model weights

```

## 📜 License

This project is open-source and available for personal and educational use.

```

***
