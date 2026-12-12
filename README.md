# 👟 Nike vs Adidas Shoe Classification Using CNN

A Deep Learning project that uses a Convolutional Neural Network (CNN) to classify shoe images into two categories: **Nike and Adidas**.

The model is developed using Python, TensorFlow, and Keras, with image preprocessing and binary image classification.

## 🎯 Project Objective

The main objective is to build a CNN model that can identify whether a given shoe image belongs to Nike or Adidas.

## 📂 Project Structure

```text
Nike-Adidas-Shoe-Classification-CNN/
│
├── Nike_vs_Adidas_CNN_Project.ipynb
├── README.md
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
    ├── accuracy_graph.png
    ├── loss_graph.png
    ├── nike_prediction.png
    └── adidas_prediction.png
```

## 📊 Dataset Details

| Dataset | Images |
|---|---:|
| Training | 100 |
| Nike Training | 50 |
| Adidas Training | 50 |
| Testing | 50 |
| Nike Testing | 25 |
| Adidas Testing | 25 |
| **Total** | **150** |

**Note:** Image labels are identified using filename prefixes: `NIKE` and `ADIDAS`.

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

1. Conv2D – Feature extraction
2. MaxPooling2D – Reduces feature map dimensions
3. Flatten – Converts feature maps into a vector
4. Dense – Learns image patterns
5. Dropout – Helps reduce overfitting
6. Softmax – Predicts Nike or Adidas

## 🔄 Project Workflow

1. Collect Nike and Adidas shoe images.
2. Preprocess images by resizing to 120 × 120 and converting to grayscale.
3. Extract labels from image filenames.
4. Build the CNN model using TensorFlow and Keras.
5. Train the model for 10 epochs.
6. Evaluate the model using testing images.
7. Predict the category of new shoe images.

## 📸 Project Results

### 1. Model Training
![Model Training](results/model_training.png)

### 2. Accuracy Graph
![Accuracy Graph](results/accuracy_graph.png)

### 3. Loss Graph
![Loss Graph](results/loss_graph.png)

### 4. Nike Prediction
![Nike Prediction](results/nike_prediction.png)

### 5. Adidas Prediction
![Adidas Prediction](results/adidas_prediction.png)

*Add your actual Google Colab screenshots to the results folder using the filenames above. These images are placeholders until you upload them.*

## ▶️ Run in Google Colab

1. Open `Nike_vs_Adidas_CNN_Project.ipynb` in Google Colab.
2. Upload or extract the training and testing datasets into `/content/`.
3. Verify `TRAIN_DIR` and `TEST_DIR` paths.
4. Run all notebook cells.
5. Check the model predictions, accuracy, and classification report.

## 📈 Model Evaluation

The model is evaluated using test images and classification metrics such as:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

*Actual evaluation results should be added after running the notebook.*

## 🎓 Learning Outcomes

- Understanding CNN architecture.
- Image preprocessing and classification.
- Deep Learning model development.
- Model training and evaluation.
- Practical experience with TensorFlow and Keras.

## 👨‍💻 Author

**Arya Gunji**

GitHub: [Arya-gunji](https://github.com/Arya-gunji)

LinkedIn: [Arya Gunji](https://linkedin.com/in/arya-gunji)

---

⭐ If you find this project interesting, feel free to explore the repository!
