# 👟 Nike vs Adidas Shoe Classification Using CNN

A Deep Learning project that uses a **Convolutional Neural Network (CNN)** to classify shoe images into two categories: **Nike and Adidas**.

The model is developed using Python, TensorFlow, and Keras, with image preprocessing and binary image classification.

## 🎯 Project Objective

The main objective is to build a CNN model that identifies whether a given shoe image belongs to Nike or Adidas.

## 📂 Project Structure

```text
Nike-Adidas-Shoe-Classification-CNN/
│
├── Nike_vs_Adidas_CNN_Project.ipynb
├── README.md
├── requirements.txt
│
├── training/
│   ├── NIKE_1.png
│   ├── ADIDAS_1.png
│   └── ...
│
├── testing/
│   ├── NIKE_51.png
│   ├── ADIDAS_51.png
│   └── ...
│
└── results/
    ├── model_training.png
    ├── training_graphs.png
    ├── accuracy_graph.png
    ├── loss_graph.png
    ├── confusion_matrix.png
    ├── nike_prediction.png
    ├── adidas_prediction.png
    └── model_training.txt
```

## 📊 Dataset Details

| Dataset | Images |
|---|---:|
| Training | 100 |
| Nike Training | 50 |
| Adidas Training | 50 |
| Validation | 20 |
| Testing | 40 |
| Nike Testing | 20 |
| Adidas Testing | 20 |
| **Total Unique Images** | **140** |

**Note:** Validation images are selected from the training dataset. Image labels are identified using filename prefixes: `NIKE` and `ADIDAS`.

## ⚙️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow (PIL)
- Google Colab

## 🧠 CNN Model Architecture

The CNN model consists of:

1. Conv2D (32 filters) – Extracts image features.
2. MaxPooling2D – Reduces feature map dimensions.
3. Conv2D (64 filters) – Learns additional image features.
4. MaxPooling2D – Reduces spatial dimensions.
5. Conv2D (128 filters) – Extracts deeper features.
6. MaxPooling2D – Reduces feature map size.
7. Flatten – Converts feature maps into a vector.
8. Dense (128 neurons, ReLU) – Learns image patterns.
9. Dropout (40%) – Helps reduce overfitting.
10. Dense (1 neuron, Sigmoid) – Predicts Nike or Adidas.

## 🔄 Project Workflow

1. Collect Nike and Adidas shoe images.
2. Resize images to 128 × 128 pixels.
3. Process images in RGB format.
4. Extract labels from image filenames.
5. Split the training dataset into training and validation sets.
6. Build the CNN model using TensorFlow and Keras.
7. Train the model for up to 25 epochs.
8. Evaluate the model using testing images.
9. Predict the category of new shoe images.

## 📸 Project Results

### 1. Model Training
![Model Training](results/model_training.png)

### 2. Training Graphs
![Training Graphs](results/training_graphs.png)

### 3. Accuracy Graph
![Accuracy Graph](results/accuracy_graph.png)

### 4. Loss Graph
![Loss Graph](results/loss_graph.png)

### 5. Confusion Matrix
![Confusion Matrix](results/confusion_matrix.png)

### 6. Nike Prediction
![Nike Prediction](results/nike_prediction.png)

### 7. Adidas Prediction
![Adidas Prediction](results/adidas_prediction.png)

### 8. Model Training Summary

```text
Model: "sequential_1"

Layer (type)                    Output Shape           Param #
----------------------------------------------------------------
data_augmentation (Sequential)  (None, 128, 128, 3)    0
conv2d_3 (Conv2D)               (None, 128, 128, 32)   896
max_pooling2d_3 (MaxPooling2D)  (None, 64, 64, 32)     0
conv2d_4 (Conv2D)               (None, 64, 64, 64)     18,496
max_pooling2d_4 (MaxPooling2D)  (None, 32, 32, 64)     0
conv2d_5 (Conv2D)               (None, 32, 32, 128)    73,856
max_pooling2d_5 (MaxPooling2D)  (None, 16, 16, 128)    0
flatten_1 (Flatten)             (None, 32768)          0
dense_2 (Dense)                 (None, 128)            4,194,432
dropout_1 (Dropout)             (None, 128)            0
dense_3 (Dense)                 (None, 1)              129

Total params: 12,863,429 (49.07 MB)
Trainable params: 4,287,809 (16.36 MB)
Non-trainable params: 0 (0.00 B)
Optimizer params: 8,575,620 (32.71 MB)
```

## 📈 Model Evaluation

The model was evaluated using 40 testing images.

| Metric | Result |
|---|---:|
| Test Accuracy | **80%** |
| Test Loss | **0.4687** |
| Best Validation Accuracy | **95%** |
| Training Epochs | 25 |

### Classification Report

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Adidas | 0.77 | 0.85 | 0.81 |
| Nike | 0.83 | 0.75 | 0.79 |
| **Overall Accuracy** | | | **0.80** |

The model was also evaluated using a confusion matrix.

## ▶️ Run in Google Colab

1. Open `Nike_vs_Adidas_CNN_Project.ipynb` in Google Colab.
2. Upload the training and testing datasets.
3. Verify the dataset directory paths.
4. Install the required dependencies.
5. Run all notebook cells.
6. Check the training graphs, test accuracy, classification report, and image predictions.

## 🎓 Learning Outcomes

- Understanding CNN architecture.
- Image preprocessing and classification.
- Deep Learning model development.
- Model training and evaluation.
- Working with TensorFlow and Keras.
- Evaluating classification performance using precision, recall, and F1-score.

## 👨‍💻 Author

**Arya Gunji**

GitHub: [Arya-gunji](https://github.com/Arya-gunji)

LinkedIn: [Arya Gunji](https://linkedin.com/in/arya-gunji)

---

⭐ If you find this project interesting, feel free to explore the repository!
