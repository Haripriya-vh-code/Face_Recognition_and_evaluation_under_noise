# Robust Face Recognition under Adverse Imaging Conditions using LBPH

## Overview

This project implements a **Local Binary Pattern Histogram (LBPH)** based face recognition system using the **AT&T (ORL) Face Dataset**. The primary objective is to evaluate the robustness of the LBPH algorithm under various real-world image degradations, including Gaussian noise, Salt & Pepper noise, Gaussian blur, and Motion blur.

The model is first trained and evaluated on clean face images and is then tested on noisy and blurred versions of the same test images to analyze its performance under adverse imaging conditions.

---

## Dataset

**Dataset:** AT&T (ORL) Face Dataset

### Dataset Statistics

| Attribute | Value |
|-----------|-------|
| Total Subjects | 40 |
| Images per Subject | 10 |
| Total Images | 400 |
| Image Size | 92 × 112 pixels |
| Image Type | Grayscale (.pgm) |

The dataset contains variations in facial expressions, lighting conditions, and facial details while maintaining a controlled background.

---

## Project Workflow

1. Load and preprocess the AT&T face dataset.
2. Split the dataset into training (70%) and testing (30%) sets.
3. Train an LBPH face recognizer.
4. Evaluate the model on clean test images.
5. Generate different image degradations:
   - Gaussian Noise
   - Salt & Pepper Noise
   - Gaussian Blur
   - Motion Blur
6. Test the trained model on each degraded dataset.
7. Compare performance using multiple evaluation metrics.

---

## Technologies Used

- Python
- OpenCV
- NumPy
- Scikit-learn
- Matplotlib
- Joblib

---

## Model Performance

### Clean Dataset

| Metric | Score |
|---------|-------|
| Accuracy | **98.33%** |
| Precision | **0.9875** |
| Recall | **0.9833** |
| F1-Score | **0.9829** |

---

## Robustness Evaluation

| Test Condition | Accuracy | Precision | Recall | F1-Score |
|---------------|---------:|----------:|--------:|---------:|
| Clean Images | **98.33%** | 0.9875 | 0.9833 | 0.9829 |
| Gaussian Noise | 72.50% | 0.6979 | 0.7250 | 0.6789 |
| Salt & Pepper Noise | 90.83% | 0.9317 | 0.9083 | 0.8968 |
| Gaussian Blur | 69.17% | 0.7524 | 0.6917 | 0.6802 |
| Motion Blur | 75.00% | 0.8571 | 0.7500 | 0.7540 |

---

## Conclusion

- Developed an LBPH-based face recognition system achieving **98.33% accuracy** on the AT&T Face Dataset.
- Evaluated model robustness under multiple image degradation techniques including Gaussian Noise, Salt & Pepper Noise, Gaussian Blur, and Motion Blur.
- Experimental results demonstrate that while LBPH performs exceptionally well under controlled conditions, its performance decreases considerably when facial texture information is degraded, highlighting the limitations of traditional feature-based face recognition methods in unconstrained environments.

---

## Future Work

Possible extensions of this project include:

- Training on larger and more diverse face datasets.
- Comparing LBPH with deep learning-based models such as FaceNet, ArcFace, or VGGFace.
- Incorporating image enhancement or denoising techniques before recognition.
- Developing a real-time attendance system using webcam-based face recognition.

---

## Author

**Haripriya VH**

## Copyright

© 2026 Haripriya VH. All Rights Reserved.

This repository is intended for academic, educational, and research purposes only.

The implementation and source code are the intellectual property of the author. Unauthorized copying, redistribution, or commercial use of this work without prior permission is prohibited.

**Dataset Notice:** This project uses the AT&T (ORL) Face Dataset for research and educational purposes. Rights to the dataset belong to its respective owners and are not claimed by the author.