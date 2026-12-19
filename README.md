# Face Emotion Recognition

**A Python webcam demo that detects faces and labels one of seven visible expressions.**

[Open notebook](Face%20Emotion%20Recognition.ipynb) · [How it works](#how-it-works) · [Run the demo](#run-the-demo)

![Concept illustration of facial expression classification, not a screenshot of this system](https://raw.githubusercontent.com/Ankitthakur2025/ankit-thakur-portfolio.dev/main/assets/images/projects/face.png)

*Project cover illustration. The scores and landmark overlay are illustrative, not output from this model.*

## How it works

```mermaid
flowchart LR
    A["Webcam frame"] --> B["OpenCV face detection"] --> C["Crop and resize"] --> D["MobileNetV2 classifier"] --> E["Expression label on frame"]
```

1. **Detect:** OpenCV’s Haar cascade finds faces in the webcam frame.
2. **Classify:** The notebook crops and resizes each detected face, then passes it to the TensorFlow model.
3. **Display:** The webcam preview shows the highest-scoring expression label on the video.

## Run the demo

1. Install Jupyter, TensorFlow, OpenCV, NumPy, and Matplotlib in a Python environment.
2. Open [Face Emotion Recognition.ipynb](Face%20Emotion%20Recognition.ipynb) from the repository root.
3. Run the inference cells near the end. They load `Final_model_95p07.h5` and open the default webcam. A camera and local desktop display are needed.
4. To retrain, point the notebook’s dataset paths at the local `train/` and `test/` directories.

The model labels visible expressions, not a person’s feelings or mental state. Lighting and camera angle can change the output.
