# Binary Image Classification - Defect Detection

**Short description:** This project implements a binary image classification system using MobileNetV2 (pretrained CNN) to detect defective vs OK casting products. Developed in Python using TensorFlow/Keras on Google Colab.

---

## 🎯 Project Overview

- **Task:** Classify industrial casting products as "Defective" or "OK"
- **Model:** Transfer Learning with MobileNetV2 (ImageNet weights)
- **Dataset:** Real-life Industrial Dataset of Casting Products (Kaggle)
- **Accuracy Achieved:** ~99% (visible in executed notebook)

---

## 📊 How to View Results (For Jury/Reviewers)

**Just open the notebook file - all results are already executed and saved!**

1. Open `coderxAi.ipynb` in any notebook viewer:
   - GitHub (renders automatically)
   - Google Colab (File → Upload notebook)
   - Jupyter Notebook/Lab
   - VS Code

2. Scroll through to see:
   ✅ Model training progress (all 5 epochs)
   ✅ Training/validation accuracy graphs
   ✅ Model architecture summary
   ✅ Sample predictions with images

**No need to run anything - all outputs are preserved!**

---

## 🚀 How to Run Yourself (Optional)

### Option 1 — Google Colab (Recommended)

1. Go to [Google Colab](https://colab.research.google.com)
2. Click **File → Upload notebook**
3. Select `coderxAi.ipynb`
4. Click **Runtime → Run all**
5. Wait ~10-15 minutes for training to complete

### Option 2 — Local Setup

```bash
# Install dependencies
pip install tensorflow kagglehub matplotlib numpy

# Run Jupyter
jupyter notebook coderxAi.ipynb
```

**Note:** You'll need Kaggle API credentials for dataset download.

---

## 📁 Files

```
coderxAi.ipynb       → Main project notebook (with executed outputs)
README.md            → This file
defect_model.keras   → Trained model (generated after running)
```

---

## 🔍 Model Architecture

- **Base:** MobileNetV2 (frozen, pretrained on ImageNet)
- **Custom Layers:**
  - GlobalAveragePooling2D
  - Dense(128, relu)
  - Dropout(0.3)
  - Dense(1, sigmoid) - Binary output

---

## 📈 Results Summary

- **Training Accuracy:** ~99.5%
- **Validation Accuracy:** ~99.2%
- **Training Time:** ~2 minutes/epoch on Colab GPU
- **Model Size:** ~10MB

---

## 🎓 Key Features

✅ Uses pretrained CNN (MobileNetV2) - meets hackathon requirements
✅ Transfer learning approach - efficient training
✅ Dropout regularization - prevents overfitting
✅ Model saving/loading - reusable for deployment
✅ Visualization - training curves and sample predictions

---

## 💡 How It Works

1. **Data Loading:** Loads train/test images from Kaggle dataset
2. **Preprocessing:** Resizes images to 224×224, batches of 32
3. **Transfer Learning:** Uses MobileNetV2 features (frozen)
4. **Training:** Fine-tunes custom classifier layers (5 epochs)
5. **Evaluation:** Plots accuracy curves, saves model
6. **Prediction:** Loads model and classifies new images

---

## 🏆 For Hackathon Jury

**This notebook is ready for evaluation:**
- ✅ All cells are executed with visible outputs
- ✅ Training logs show epoch-by-epoch progress
- ✅ Graphs demonstrate model performance
- ✅ No setup required - just view the file
- ✅ Meets all hackathon requirements (pretrained CNN, binary classification)

**Simply open the .ipynb file and scroll through!**
