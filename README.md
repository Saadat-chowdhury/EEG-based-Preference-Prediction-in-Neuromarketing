# EEG-based Preference Prediction in Neuromarketing

---

## 📌 Project Overview

This project focuses on **EEG-based consumer preference prediction** in the field of **neuromarketing**. Traditional marketing tools such as surveys and focus groups often suffer from social desirability bias, limiting their ability to capture genuine consumer reactions. Neuromarketing addresses this limitation by analyzing spontaneous brain responses using non-invasive techniques such as Electroencephalography (EEG).

In this study, we design and evaluate an **effective EEG preprocessing and machine learning pipeline** to improve preference prediction accuracy. Multiple preprocessing strategies, feature extraction methods, and classifiers are compared to determine the most reliable approach.

---

## 🧠 Key Contributions

* Designed a **robust EEG preprocessing pipeline** using EEGLAB (MATLAB)
* Compared **Band Pass Filtering (BPF)** and **Discrete Wavelet Transform (DWT)** based segmentation
* Extracted **statistical, spectral, entropy, and neuromarketing-specific features**
* Evaluated multiple machine learning models for preference prediction
* Achieved **97.1% accuracy** using Ensemble Learning with DWT-based features

---

## 📊 Dataset Description

### Participants

* **Total Subjects:** 12 (ages 19–25)
* All participants provided informed consent
* No neurological disorders, vision problems, or substance addiction

### EEG Acquisition

* **Headset:** Emotiv Epoc Flex
* **Channels:** 32 (16 selected for analysis)
* **Sampling Rate:** 128 Hz
* **Transmission:** Bluetooth

### Selected EEG Channels

`Cz, Fz, Fp1, F7, F3, C3, P3, O1, Pz, Oz, O2, P4, C4, F4, F8, Fp2`

### Experimental Setup

* Stimuli: Product images (Smartphones or Laptops)
* Subjects divided into two groups based on product interest
* **Sessions:** 2 per subject
* **Total Raw Datasets:** 24

---

## ⚙️ EEG Preprocessing Pipeline

Implemented in **MATLAB using EEGLAB**:

1. **FIR Band Pass Filter:** 0.5–45 Hz
2. **CleanLine Filtering:** 50 Hz power-line noise removal
3. **Common Average Re-referencing**
4. **Bad Channel Detection & Interpolation**
5. **Artifact Subspace Reconstruction (ASR)** or manual rejection
6. **Independent Component Analysis (ICA)**

   * Removal of eye (EOG) and muscle (EMG) artifacts
7. **Final Channel Interpolation & Export**

✔ Care was taken to ensure optimal noise reduction while preserving neural information.

---

## 🧩 Feature Extraction

### Segmentation

* Epoch length: **4 seconds**
* Overlap: **10%**

### Frequency Bands

* Theta: 4–8 Hz
* Alpha: 8–13 Hz
* Beta: 13–30 Hz
* Gamma: >30 Hz

### Extracted Features (14 Total)

**Statistical & Entropy Features (F1–F11):**

* Mean, Standard Deviation, Variance
* Skewness, Kurtosis
* Hjorth Parameters (Activity, Mobility, Complexity)
* Spectral Entropy, Sample Entropy, Differential Entropy

**Spectral Feature (F12):**

* Band Power (Welch’s PSD)

**Neuromarketing Indices:**

* Approach–Withdrawal (AW) Index (F13)
* Valence Index (F14)

✔ Feature scaling and mean normalization applied

---

## 🤖 Machine Learning Models

Binary classification:

* Label **1** → Preferred product
* Label **0** → Non-preferred product

### Models Used

* Decision Tree (DT)
* k-Nearest Neighbors (kNN)
* Support Vector Machine (SVM)
* Neural Network (NN)
* Ensemble Learning (EL – Subspace kNN / Bagged Trees)

### Data Split

* Training: 80%
* Testing: 20%

---

## 📈 Performance Summary

### Best Results

* **Method:** DWT-based segmentation + Ensemble Learning
* **Test Accuracy:** **97.1%**
* **Recall:** 100%
* **F1 Score:** 97.4%

### Comparative Accuracy

| Model             | BPF Accuracy | DWT Accuracy |
| ----------------- | ------------ | ------------ |
| Ensemble Learning | 91.4%        | **97.1%**    |
| kNN               | 88.6%        | 94.3%        |
| Neural Network    | 82.9%        | 91.4%        |
| SVM               | 88.6%        | 91.4%        |

DWT outperformed BPF due to its ability to preserve signal characteristics across both time and frequency domains while reducing noise.

---

## 🧪 Results & Discussion

* Ensemble Learning with DWT achieved the highest accuracy and AUC
* ROC curves showed strong separation with curves near the top-left corner
* DWT improved robustness by decomposing EEG signals into multiple resolution levels
* Enhanced feature reliability led to superior classification performance

---

## ✅ Conclusion

This study demonstrates that **DWT-based EEG segmentation combined with Ensemble Learning** provides superior performance for neuromarketing preference prediction. Using a well-designed preprocessing pipeline and rich feature set, we achieved a maximum accuracy of **97.1%**.

📌 **Recommendation:** Future EEG-based neuromarketing studies should prioritize **DWT segmentation** for improved predictive accuracy.


