# AirCalc – Write in Air, Solve in Seconds

AirCalc is a gesture-controlled, touchless mathematical expression solver that allows users to write digits and operators in the air using a webcam. The system uses Computer Vision and Machine Learning to detect hand gestures, recognize air-written symbols, and compute results in real-time.

## 🚀 Features

* **Touchless Interaction**: No physical contact required; uses a standard webcam.
* **Real-time Gesture Recognition**: Uses an ensemble model to classify hand states (Idle, Write, Equals, Clear) with \approx99\% accuracy.
* **Air-Writing Recognition**: A custom Convolutional Neural Network (CNN) recognizes air-written digits (0-9) and operators (+, -, x, /, ^, √, !).
* **Noise Tolerance**: Robust preprocessing ensures high accuracy even in dynamic environments.

## 📊 Performance

The project utilizes multiple machine learning architectures to ensure precision:

* **Gesture Ensemble Accuracy**: \approx99.00\%.
* **Symbol CNN Accuracy**: \approx95.9\%.
* **Model Accuracies (Noisy Data)**:
* SVM: 99.55%
* LogReg: 99.00%
* Random Forest: 98.37%



## 🛠️ Project Structure

```text
mlproject/
├── data/               # CSV landmarks and image datasets for symbols
├── models/             # Trained models (Gesture Model, CNN, Label Encoders)
└── notebooks/          # Main project code and training scripts

```

## ⚙️ How it Works

1. **Gesture Classification**: Input from 21 MediaPipe landmarks is converted into 42 numerical features to detect the user's intent (e.g., "Write" vs "Idle").
2. **Symbol Recognition**: As the user writes in the air, the path is captured and processed into 28\times28 grayscale images.
3. **Calculation**: The recognized symbols are parsed into a mathematical expression and solved instantly.

## 👥 Authors

* **Gurjot Kaur** (102317269)
* **Ramandeep Kaur** (102317222)

---

*Developed as a project to demonstrate the successful integration of computer vision and machine learning for intuitive human-computer interaction.*