# ML

This repository contains a collection of Jupyter notebooks for learning and experimenting with basic machine learning models, including K-Nearest Neighbors (KNN), linear regression, and more. The exercises and examples are designed for educational purposes and cover both theoretical and practical aspects of machine learning.
## Contents

### 1. **Basic_ML_models_KNN.ipynb**
- **Models**: K-Nearest Neighbors (KNN) Classifier
- **Techniques**:
  - Data preprocessing and normalization
  - Training and testing a KNN model
  - Evaluating model performance using accuracy
  - Visualizing decision boundaries and predictions

---

### 2. **Basic_ML_models_KNN_exercices.ipynb**
- **Models**: K-Nearest Neighbors (KNN)
- **Techniques**:
  - Hands-on exercises for implementing KNN
  - Hyperparameter tuning (e.g., selecting the optimal value of `k`)
  - Confusion matrix analysis
  - Calculating accuracy scores and interpreting results

---

### 3. **ML1.ipynb**
- **Models**: Linear Regression, Logistic Regression
- **Techniques**:
  - Data exploration and visualization
  - Feature selection and engineering
  - Model fitting and prediction
  - Evaluation metrics (e.g., Mean Squared Error for regression, accuracy for classification)

---

### 4. **ML2.ipynb**
- **Models**: Linear Regression with Regularization (Lasso and Ridge)
- **Techniques**:
  - Understanding L1 (Lasso) and L2 (Ridge) regularization
  - Cross-validation for hyperparameter tuning
  - Implementations using TensorFlow and scikit-learn
  - Comparing regularized models to standard linear regression

---

### 5. **ML3.ipynb**
- **Models**: Decision Trees, Random Forests
- **Techniques**:
  - Training and testing decision tree and random forest models
  - Feature importance analysis
  - Overfitting and underfitting analysis
  - Hyperparameter tuning for tree-based models

---

### 6. **ML4.ipynb**
- **Models**: Support Vector Machines (SVM), Naive Bayes
- **Techniques**:
  - Kernel trick for non-linear classification
  - Comparing SVM with different kernels (linear, polynomial, RBF)
  - Implementing Naive Bayes for text classification
  - Evaluating models using precision, recall, and F1-score

---

### 7. **ML5.ipynb**
- **Models**:
  - Recurrent Neural Networks (RNNs) with LSTM (Long Short-Term Memory)
  - Transformer-based models for sequence generation
- **Techniques**:
  - **Text Preprocessing**:
    - Character-level and word-level text processing
    - Vocabulary creation and mapping (character-to-index and index-to-character)
  - **LSTM Implementation**:
    - Building an LSTM-based text generation model using TensorFlow
    - Training the model on the Shakespeare dataset
    - Generating text using softmax temperature control
    - Sampling strategies for text generation (e.g., stochastic sampling)
  - **Transformer Implementation**:
    - Building a Transformer decoder for sequence generation
    - Positional embeddings for sequence data
    - Multi-head attention and dense projection layers
    - Training the Transformer model on a custom dataset
    - Generating text with stochastic sampling and temperature control
  - **Advanced Techniques**:
    - Using callbacks for dynamic text generation during training
    - Reweighting distributions for controlled randomness in predictions
