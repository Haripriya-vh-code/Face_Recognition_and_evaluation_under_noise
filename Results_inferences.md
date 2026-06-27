# Results

## Experimental Setup

The LBPH (Local Binary Pattern Histogram) face recognition model was trained and evaluated on the **AT&T (ORL) Face Dataset** using a **70:30 train-test split**.

After evaluating the model on clean images, the same trained model was tested on images degraded with different types of noise and blur to measure its robustness under adverse imaging conditions.

---

# Performance on Clean Images

| Metric | Value |
|---------|------:|
| Accuracy | **98.33%** |
| Precision | **0.9875** |
| Recall | **0.9833** |
| F1-Score | **0.9829** |
| Average Confidence | **69.91** |

### Observation

The LBPH model achieved excellent recognition performance on clean facial images, correctly identifying **98.33%** of the test samples. This demonstrates that LBPH is highly effective when image quality is preserved.

---

# Performance Under Image Degradations

| Test Condition | Accuracy | Precision | Recall | F1-Score |
|---------------|---------:|----------:|--------:|---------:|
| Clean Images | **98.33%** | **0.9875** | **0.9833** | **0.9829** |
| Gaussian Noise | 72.50% | 0.6979 | 0.7250 | 0.6789 |
| Salt & Pepper Noise | **90.83%** | **0.9317** | **0.9083** | **0.8968** |
| Gaussian Blur | 69.17% | 0.7524 | 0.6917 | 0.6802 |
| Motion Blur | 75.00% | 0.8571 | 0.7500 | 0.7540 |

---

# Comparative Analysis

| Image Condition | Model Performance |
|-----------------|------------------|
| Clean Images | Excellent recognition accuracy with minimal classification errors. |
| Gaussian Noise | Significant reduction in recognition performance due to random pixel intensity variations affecting local texture patterns. |
| Salt & Pepper Noise | Best robustness among all degradation types, indicating LBPH can tolerate isolated corrupted pixels effectively. |
| Gaussian Blur | Lowest recognition accuracy because smoothing removes fine facial texture features used by LBPH. |
| Motion Blur | Moderate degradation caused by directional loss of facial details, reducing discriminative texture information. |

---

# Key Findings

- The LBPH recognizer achieved **98.33% accuracy** on the original AT&T Face Dataset.
- **Salt & Pepper Noise** resulted in the highest robustness, with the model still achieving **90.83% accuracy**.
- **Gaussian Blur** produced the greatest degradation in recognition performance, reducing accuracy to **69.17%**.
- **Motion Blur** had a moderate impact, yielding **75.00% accuracy**.
- **Gaussian Noise** also significantly affected performance, reducing accuracy to **72.50%**.
- The experiments demonstrate that **texture-based face recognition methods are highly sensitive to image smoothing and random intensity variations**, while remaining relatively robust to sparse impulse noise.

---

# Conclusion

This experimental study demonstrates that the LBPH algorithm provides excellent recognition performance under controlled conditions but experiences varying levels of degradation when image quality deteriorates.

Among the evaluated conditions:

- **Best Performance:** Clean Images (**98.33%**)
- **Most Robust Noise Type:** Salt & Pepper Noise (**90.83%**)
- **Most Challenging Condition:** Gaussian Blur (**69.17%**)

These results highlight both the strengths and limitations of traditional feature-based face recognition methods and provide a useful benchmark for comparison with future deep learning-based face recognition systems.