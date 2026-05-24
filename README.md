What is this project about?
The project is dedicated to solving the problem of multi-class classification—one of the fundamental challenges in machine learning. 
The goal was not simply to build a single, good model, but to compare fundamentally different classification approaches, understand their strengths and weaknesses, and learn how to accurately evaluate the quality of models.

Data
The Dry Bean Dataset from the UCI Machine Learning Repository was used for this study. The dataset was created at Selcuk University (Turkey) in 2020. Researchers photographed beans against a white background and automatically extracted numerical characteristics for each bean using computer vision.
The dataset contains 13,611 samples of seven Turkish bean varieties (Dermason, Sira, Seker, Horoz, Cali, Barbunya, and Bombay), each described by 16 numerical features—shape and size characteristics: area, perimeter, compactness, roundness, eccentricity, and others. 
The dataset contains no missing values ​​and is one of the purest in its class, making it ideal for educational purposes.

What was done
Data Analysis and Preparation
Before training the models, an exploratory data analysis was performed. Duplicates were identified and removed. Class distribution visualizations, a feature correlation matrix, and boxplots for outlier analysis were constructed. The dataset was found to have a moderate class imbalance (a 6.8x ratio between the largest and smallest classes), high correlations between several features (Area, Perimeter, ConvexArea), and outliers that are natural biological variation and should not be removed.
For data preparation, feature scaling was applied using StandardScaler (fitting only on the training set to avoid data leakage), and stratified splitting into training and test sets was performed while maintaining class proportions. Training nine models
The following classification methods were implemented and trained in this work:

One Rule — a proprietary implementation of a simple algorithm based on one feature and one threshold
Logistic Regression — a linear model with L2 regularization
K-Nearest Neighbors — with optimal k-value selection through cross-validation using the elbow method
Naive Bayesian Classifier — a probabilistic model
Decision Tree — with depth constraints to combat overfitting
Gradient Boosting — an ensemble of trees with sequential error correction
Support Vector Machine (SVM) — with an RBF kernel
Multilayer Perceptron (MLP) — a neural network with two hidden layers (100, 50)
Ensemble of models — three approaches: Voting, Stacking, and AdaBoost.

Model Evaluation
Each model was evaluated using a unified system of metrics: Accuracy, Precision, Recall, F1-score (weighted), and cross-validation on training data (StratifiedKFold, 5 folds). The weighted F1-score was chosen as the primary comparison metric as it provides the most accurate assessment in the presence of class imbalance.
Feature Importance Analysis
A feature importance analysis was performed using Gradient Boosting. It was found that bean shape is more important than size: the features Compactness, ShapeFactor1, and ShapeFactor3 were the most informative, while Extent and AspectRatio contributed the least.

Results
The MLP neural network demonstrated the best result with an F1-score of 0.923, slightly outperforming Stacking (0.921) and SVM (0.921). Most models clustered in the 0.917–0.923 range.
