# 🃏 Magic: The Gathering - Mana Color Classification

This project presents an automated system for classifying **Magic: The Gathering** cards based on their **mana color**, using techniques from **Computer Vision** and **Deep Learning**.

---

## 📌 Overview

The objective is to identify the dominant mana color of a card from an image by combining:

* Image preprocessing
* Region of Interest (ROI) extraction
* Color-based segmentation in HSV space
* Convolutional Neural Networks (CNN)

The model focuses on the **top region of the card**, where the mana color information is most prominent.

---

## 🧠 Methodology

The pipeline is divided into three main steps:

### 1. Image Acquisition

* Images collected from a public dataset (Scryfall API)
* 3000 images total (600 per class)
* Classes:

  * White
  * Blue
  * Black
  * Red
  * Green

### 2. Image Processing

* ROI extraction (top ~20% of the image)
* Conversion from RGB to HSV
* Color thresholding using `cv2.inRange`
* Morphological operations:

  * Opening (noise removal)
  * Closing (gap filling)

### 3. Classification (CNN)

* 4 convolutional blocks:

  * Conv2D + BatchNorm + MaxPooling + Dropout
* Dense layers:

  * Fully connected layer (512 neurons)
  * Output layer with Softmax (5 classes)

---

## 📊 Results

The model achieved:

* **Accuracy:** 97.11%
* Strong performance across most classes
* Minor confusion between visually similar colors (e.g., blue and green)

---

## 📁 Project Structure

```
project/
│
├── dataset/
├── dataset_segmented/
├── notebooks/
│   ├── magic-pdi.ipynb
│   ├── processo.ipynb
│   └── cl_segmentado.ipynb
```

---

## 🚀 How to Run

1. Open the notebooks in **Google Colab**
2. Mount your Google Drive:

   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
3. Run:

   * `cl_segmentado.ipynb` (main notebook)

> ⚠️ The dataset is not included in this repository.

---

## 🛠️ Technologies Used

* Python
* OpenCV
* NumPy
* Matplotlib
* TensorFlow / Keras
* Scikit-learn

---

## 📌 Notes

* The dataset and preprocessing steps were prepared beforehand.
* Some notebooks are optional and intended for reproduction purposes only.

---

## 👩‍💻 Authors

* Eduardo Mozart Passos e Silva
* Heloísa de Almeida Pereira
* Wanessa Helena Rodrigues Oliveira

---

## 📎 Academic Context

This project was developed for the **Digital Image Processing** course at IFMG - Campus Bambuí.

---

## ⭐ Future Improvements

* Multi-color card classification
* Larger dataset
* Advanced architectures (e.g., ResNet, EfficientNet)

---
