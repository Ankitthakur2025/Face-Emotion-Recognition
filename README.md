# Face Emotion Recognition

A Python computer vision project that classifies detected faces into seven facial-expression categories. It uses MobileNetV2 with TensorFlow/Keras for classification and an OpenCV Haar cascade for face detection. The webcam preview overlays the predicted expression on the video.

## Quick start

1. Open [Face Emotion Recognition.ipynb](Face%20Emotion%20Recognition.ipynb) in Jupyter from this repository’s root folder.
2. In a Python environment with Jupyter, TensorFlow, OpenCV, NumPy, and Matplotlib, run the inference cells near the end of the notebook. They load the included `Final_model_95p07.h5` model and open the default webcam.
3. Run it on a machine with camera access and a desktop display. If you retrain the model, first replace the notebook’s machine-specific dataset paths with the local `train/` and `test/` directories.

## What the demo shows

Webcam frame → face detection → crop and resize → seven-class prediction → label overlay.

The labels describe visible expressions, not a person’s feelings, intent, or mental state. Lighting, camera position, and training data can affect results.
