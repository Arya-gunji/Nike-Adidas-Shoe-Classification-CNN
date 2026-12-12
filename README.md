# Nike vs Adidas Shoe Classification Using CNN

A binary image-classification project built with Python and TensorFlow/Keras.

## Dataset layout (Google Colab)

Upload/extract your dataset into:

```text
/content/
├── training/
│   ├── NIKE_1.png
│   ├── ADIDAS_1.png
│   └── ...
└── testing/
    ├── NIKE_51.png
    ├── ADIDAS_51.png
    └── ...
```

Expected dataset size:
- Training: 100 images (50 Nike + 50 Adidas)
- Testing: 50 images (25 Nike + 25 Adidas)

The notebook detects labels from filename prefixes. Filenames must begin with `NIKE` or `ADIDAS`.

## Run in Google Colab

1. Open `Nike_vs_Adidas_CNN_Project.ipynb` in Google Colab.
2. Upload your `training` and `testing` folders into `/content/` (or extract a ZIP there).
3. Confirm `TRAIN_DIR` and `TEST_DIR` in Section 2.
4. Run all cells from top to bottom.
5. Record the actual test accuracy and classification report produced by your run.

## Technologies
- Python
- TensorFlow / Keras
- CNN
- NumPy
- Matplotlib and Seaborn
- scikit-learn
- Pillow

## Notes
The dataset is small. Accuracy may vary and the model may overfit. Use more varied images and avoid duplicate images across training and testing for a more meaningful evaluation.
