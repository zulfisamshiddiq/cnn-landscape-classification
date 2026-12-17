# Proyek Klasifikasi Gambar - Intel Image Classification

- Link [dataset](https://drive.google.com/drive/folders/1qsmPAvIBAlohfoBZknrFq9MIAfkDEdtr?usp=sharing)
- Link [dataset_split](https://drive.google.com/drive/folders/1X3nkOcMndRTwi4exr0Hqe0QtijGrz3Lt?usp=sharing)

## Struktur Final

```text
.
├── .gitignore
├── README.md
├── Template_Submission_Akhir.ipynb
├── confusion_matrix.png
├── requirements.txt
├── dataset/
│   ├── buildings/
│   ├── forest/
│   ├── glacier/
│   ├── mountain/
│   ├── sea/
│   └── street/
├── dataset_split/
│   ├── test/
│   ├── train/
│   └── val/
├── saved_model/
│   ├── model_best_cnn_scratch.keras
│   └── saved_model_final/
│       ├── assets/
│       ├── fingerprint.pb
│       ├── saved_model.pb
│       └── variables/
│           ├── variables.data-00000-of-00001
│           └── variables.index
├── tfjs_model/
│   ├── group1-shard1of1.bin
│   └── model.json
├── tflite/
│   ├── label.txt
│   └── model.tflite
└── training_plot.png
```

## Deskripsi Proyek

Proyek ini membangun model Convolutional Neural Network (CNN) dari nol
untuk mengklasifikasikan gambar pemandangan alam dan perkotaan ke dalam
6 kategori: buildings, forest, glacier, mountain, sea, dan street.

## Dataset

- **Sumber**: Intel Image Classification (Kaggle)
- **Total gambar**: 17.034 gambar
- **Jumlah kelas**: 6 (buildings, forest, glacier, mountain, sea, street)
- **Resolusi**: Tidak seragam (beragam ukuran per kelas)
- **Split**: 70% train (11.920) | 15% validasi (2.556) | 15% test (2.558)

## Arsitektur Model

Model Sequential CNN dengan arsitektur:

- Conv2D (32 filter) + MaxPooling2D
- Conv2D (64 filter) + MaxPooling2D
- Conv2D (128 filter) + MaxPooling2D
- Conv2D (256 filter) + MaxPooling2D
- GlobalAveragePooling2D
- Dropout (0.5) + Dense (256) + Dropout (0.3)
- Dense (6, softmax)

## Hasil Evaluasi

| Metrik         | Nilai  |
| -------------- | ------ |
| Train Accuracy | 87.48% |
| Val Accuracy   | 88.20% |
| Test Accuracy  | 86.59% |
| Test Loss      | 0.3617 |

### Per-Kelas (Test Set)

| Kelas     | Precision | Recall | F1-Score |
| --------- | --------- | ------ | -------- |
| buildings | 0.95      | 0.77   | 0.85     |
| forest    | 0.99      | 0.96   | 0.98     |
| glacier   | 0.79      | 0.87   | 0.83     |
| mountain  | 0.88      | 0.79   | 0.83     |
| sea       | 0.89      | 0.88   | 0.89     |
| street    | 0.79      | 0.97   | 0.87     |

## Catatan Training

Training dilakukan dalam 3 sesi terpisah (total 60 epoch) karena
keterbatasan runtime Google Colab. History plot hanya menampilkan
epoch 41-60 (sesi terakhir) karena history object sesi sebelumnya
tidak di-persist ke disk. Checkpoint model terbaik tersimpan dari
epoch 59 (val_accuracy=0.8820) via ModelCheckpoint.

## Format Model

- saved_model/saved_model_final/ - TensorFlow SavedModel
- tflite/model.tflite - TensorFlow Lite
- tflite/label.txt - Label kelas
- tfjs_model/ - TensorFlow.js (model.json + weights)

## Struktur Direktori

submission
tfjs_model/
group1-shard1of1.bin
model.json
tflite/
model.tflite
label.txt
saved_model/
saved_model_final/
saved_model.pb
variables/
notebook.ipynb
README.md
requirements.txt

## Requirements

Lihat requirements.txt untuk daftar library yang digunakan.
