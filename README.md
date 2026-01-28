Hybrid ML–CNN Framework for Automated Skin Lesion Classification

📌 Project Overview

  This project presents a hybrid Machine Learning–Convolutional Neural Network (ML–CNN) framework for automated skin lesion classification using dermoscopic images from the ISIC 2024 Skin Lesion Classification Challenge dataset. The approach combines deep visual feature extraction with traditional machine learning classifiers to improve diagnostic performance.

🎯 Objective

  To compare the effectiveness of:
  Traditional ML models using metadata
  Standalone CNN-based image classification
  Hybrid models combining CNN-extracted features with ML classifiers
  and identify the most accurate and reliable approach for skin cancer detection.

🧠 Methodology
  Used a pre-trained ResNet-50 model for deep feature extraction from dermoscopic images
  Extracted 2048-dimensional feature vectors from the CNN
  Trained multiple ML classifiers (SVM, Random Forest, KNN, Logistic Regression, Naive Bayes) on these features
  Applied data augmentation, normalization, and class imbalance handling
  Evaluated models using clinically relevant metrics

🗂 Dataset
  ISIC 2024 Skin Lesion Classification Challenge Dataset
  Dermoscopic images labeled as benign or malignant
  Includes associated lesion metadata
  Dataset imbalance handled using a 2.5:1 class balancing strategy

🧪 Models Implemented
  Traditional ML: Decision Tree, Random Forest, SVM, KNN, Logistic Regression, Naive Bayes
  
  Deep Learning: CNN using ResNet-50 (transfer learning)
  
  Hybrid Models: CNN feature extractor + ML classifiers

📊 Evaluation Metrics

Accuracy

Precision

Recall

F1-Score

AUC (ROC Curve)

Confusion Matrix

Special emphasis was placed on reducing false negatives, given the medical context.

🚀 Results

  Traditional ML models achieved ~76% accuracy
  
  Standalone CNN achieved ~82% accuracy
  
  Hybrid ML–CNN models achieved up to ~95% accuracy and 0.95 AUC, outperforming other approaches

🛠 Tech Stack

Python

PyTorch

Scikit-learn

Albumentations

NumPy, Pandas, Matplotlib

📈 Key Takeaways

Hybrid models significantly outperform standalone ML and CNN approaches

CNN-extracted features enhance the performance of classical ML models

Combining deep learning with simpler classifiers improves both accuracy and interpretability

🔮 Future Work

Incorporate more malignant samples to improve generalization

Integrate metadata with CNN features for enhanced performance

Apply explainable AI (XAI) techniques for clinical interpretability
