# Image Classification using Animals-10 Dataset

## Project Overview
Proyek ini membangun model klasifikasi gambar hewan menggunakan pendekatan Convolutional Neural Network dan transfer learning. Model utama menggunakan EfficientNetB0 untuk mencapai akurasi tinggi pada dataset real-world dengan variasi resolusi, pencahayaan, dan pose.

---

## Author
Nama: Surya Hanjaya
Email: surya.23007@mhs.unesa.ac.id
ID Dicoding: surya_hanjaya

---

## Dataset
Dataset: Animals-10 Enhanced
Sumber: Kaggle

- Total 50.000 gambar
- 10 kelas
- Digunakan 6 kelas untuk efisiensi

---

## Model
- EfficientNetB0 (transfer learning)
- Fine-tuning

---

## Training
- Batch size: 32
- Optimizer: Adam
- Callback: EarlyStopping, ReduceLROnPlateau, ModelCheckpoint

---

## Output
- SavedModel
- TFLite
- TensorFlow.js

---

## Structure
submission/
├── tfjs_model
├── tflite
├── saved_model
├── notebook.ipynb
├── README.md
└── requirements.txt

---
