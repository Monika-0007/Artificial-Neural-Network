# 🧠 ANN for Classification

📌 OVERVIEW

A simple Artificial Neural Network (ANN) built with Keras to predict customer churn. Includes preprocessing, model training, and evaluation.

⚙️ STEPS
1. Data preprocessing (normalize + split)
2. ANN model (2 hidden layers, ReLU + Sigmoid)
3. Training (Adam, Binary Crossentropy, 100 epochs)
4. Evaluation (confusion matrix, accuracy, classification report)

📊 RESULTS
* Accuracy: 83.5%
* Confusion Matrix shows class imbalance → predicts mostly class 0

🚀 NEXT STEPS FOR IMPROVEMENT
* To improve model performance on minority class (class 1):
* Use SMOTE (Synthetic Minority Oversampling Technique)
* Apply class weights in model training
