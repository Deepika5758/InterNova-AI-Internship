# Iris Flower Classification Using Machine Learning

## 1. Problem Statement

The aim of this project is to develop a machine learning system that identifies the species of an Iris flower using its physical measurements. The system classifies flowers into Setosa, Versicolor, or Virginica. This project demonstrates how machine learning can help automate classification tasks.

## 2. Dataset Description

The Iris dataset was obtained from the Scikit-learn library. It contains 150 flower samples and four input features: sepal length, sepal width, petal length, and petal width. The target column represents the flower species. The dataset was explored and checked for missing values and duplicate records before model training.

## 3. Models Used

Two classification algorithms were implemented:

- **Logistic Regression:** Predicts the flower species using the relationship between the input features and class probabilities.
- **Decision Tree Classifier:** Uses decision rules based on flower measurements to classify each sample.

The dataset was divided into training and testing sets using an 80:20 split. Feature scaling was applied to the data used by Logistic Regression.

## 4. Results and Evaluation

Both models were trained and tested using the same data split. Their performance was evaluated using accuracy, precision, recall, and confusion matrices.

| Model | Accuracy |
|---|---:|
| Logistic Regression | 93.33% |
| Decision Tree Classifier | 93.33% |

Both models achieved an accuracy of 93.33% on the test dataset.

## 5. Best Model

Neither model was selected as the single best model because both achieved equal accuracy. Both performed equally well according to this evaluation.

## 6. Limitations

The dataset is relatively small and contains only three flower species. Performance may vary when the models are tested on new or different flower samples. Equal accuracy does not necessarily mean that both models make the same predictions.

## 7. Future Improvements

The project can be improved by testing more classification algorithms, using larger datasets, performing hyperparameter tuning, and developing a simple user interface for flower predictions.

## Conclusion

This project demonstrates the complete machine learning workflow, from dataset preparation to model evaluation. It provided practical experience in training, comparing, and evaluating classification algorithms.