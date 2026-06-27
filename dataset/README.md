# Dataset

## Overview

This project uses the **AT&T (ORL) Face Dataset**, one of the most widely used benchmark datasets for face recognition research. The dataset was created by the AT&T Laboratories Cambridge (formerly ORL) to evaluate and compare face recognition algorithms under controlled conditions.

The dataset contains grayscale facial images of multiple individuals with slight variations in expression, facial details, and lighting, making it suitable for testing classical face recognition techniques such as LBPH.

---

## Dataset Information

| Attribute | Value |
|-----------|-------|
| Dataset Name | AT&T (ORL) Face Dataset |
| Total Subjects | 40 |
| Images per Subject | 10 |
| Total Images | 400 |
| Image Resolution | 92 × 112 pixels |
| Image Format | `.pgm` |
| Color Space | Grayscale |
| Total Classes | 40 |

---

## Dataset Structure

Each subject has a separate folder containing **10 facial images**.

```
archive (7)/
│
├── s1/
│   ├── 1.pgm
│   ├── 2.pgm
│   ├── ...
│   └── 10.pgm
│
├── s2/
│   ├── 1.pgm
│   ├── ...
│
...
│
└── s40/
    ├── 1.pgm
    ├── ...
    └── 10.pgm
```

---

## Image Characteristics

The dataset includes natural variations in:

- Facial expressions (smiling, neutral, eyes open/closed)
- Lighting conditions
- Minor pose variations
- Facial details (with or without glasses)

All images are captured against a dark, homogeneous background with the face occupying a large portion of the image.

---

## Data Preprocessing

The following preprocessing steps were applied:

1. Loaded all grayscale `.pgm` images.
2. Resized each image to **92 × 112 pixels**.
3. Assigned a unique label to each subject.
4. Converted images into NumPy arrays.
5. Split the dataset into **70% training** and **30% testing** using stratified sampling.

---

## Dataset Statistics

| Description | Count |
|-------------|------:|
| Total Images | 400 |
| Training Images | 280 |
| Testing Images | 120 |
| Subjects | 40 |
| Images per Subject | 10 |

---

## Why This Dataset?

The AT&T Face Dataset is particularly suitable for:

- Face recognition research
- Benchmarking classical machine learning algorithms
- Evaluating feature extraction techniques
- Image robustness analysis under noisy conditions
- Educational and academic projects

Its balanced class distribution and standardized image acquisition make it an excellent benchmark for evaluating recognition algorithms.

---

## Limitations

Although widely used in research, the dataset has several limitations:

- Small dataset size (400 images)
- Limited demographic diversity
- Controlled indoor environment
- Minimal background variation
- Does not represent real-world unconstrained face recognition scenarios

These limitations make it ideal for benchmarking classical methods but less suitable for training modern deep learning models.

---

## Citation

AT&T Laboratories Cambridge.

**The Database of Faces (formerly ORL Face Database).**

Available for research and educational purposes.

---

## Dataset Source

The dataset is publicly available from the AT&T Database of Faces and is intended for non-commercial research and educational use.

This project uses the dataset solely for academic experimentation and evaluation of face recognition algorithms.