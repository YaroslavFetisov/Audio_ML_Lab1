# 🎧 Audio Machine Learning & Speech Processing Labs

> **Course:** Audio Machine Learning & Speech Recognition  
> **Institution:** National University of Kyiv-Mohyla Academy (NaUKMA)

This repository contains a collection of practical laboratories focusing on modern audio machine learning, self-supervised speech representations, phoneme recognition, and audio signal processing.

---

## 📂 Course Modules

### 🔹 Lab 1: Phoneme Recognition & Self-Supervised Speech Models
* **Focus:** Comparative analysis of self-supervised speech representation models (**HuBERT** and **wav2vec 2.0**) for fine-grained phoneme recognition.
* **Key Tasks:**
  * Feature extraction from raw audio waveforms.
  * Fine-tuning pre-trained acoustic models on speech datasets.
  * Evaluation of CTC (Connectionist Temporal Classification) and frame-level phoneme accuracy.

### 🔹 Lab 3: Speech Dataset Processing & Audio Feature Extraction
* **Focus:** Audio signal processing, spectrogram generation, MFCC feature extraction, and audio classification pipelines.
* **Dataset:** Toronto speech dataset analysis.

### 🔹 Lab 4: Audio Classification & End-to-End Pipelines
* **Focus:** End-to-end neural audio classifiers and acoustic feature modeling.

---

## 🛠️ Tech Stack & Dependencies

* **Language:** Python 3.10+
* **Deep Learning:** PyTorch, Torchaudio, HuggingFace `transformers`, `datasets`
* **Audio Processing:** Librosa, SciPy, SoundFile
* **Visualization:** Matplotlib, Seaborn

> [!NOTE]  
> Heavy pre-trained model weights (`.pth`) and large raw `.wav` datasets are excluded via `.gitignore` to maintain repository performance.
