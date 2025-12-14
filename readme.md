# SMS Spam Classification with Machine Learning
In this project I used XGBoosting ML Algorithm to classify SMS spam dataset which in the repository.

## Preprocessing
During the preprocessing stage, unnecessary columns were removed. Non-alphanumeric characters were removed from the ["Text"] column. Then, the words were lemmatized. Finally, the ["Label"] column was label encoded to enable the use of the xgbosting algorithm.

## Feature Extraction
The Bag of Words algorithm was used for feature extraction. All sentences were vectorized.

## Training
The data was split, with 80% for training and 20% for test. Then, training was performed using the XGBoost algorithm.

## Evaluation 
![alt text](confisuon_matrix.png)
![alt text](classification_report.png)