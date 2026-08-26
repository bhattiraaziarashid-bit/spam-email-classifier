# Spam Email Classifier

A machine learning project that classifies text messages as either **Spam** or **Ham (legitimate message)**.

## Project Overview

This project uses Natural Language Processing (NLP) to analyze message text and predict whether a message is spam or a legitimate message.

The project includes:

- Text preprocessing and feature extraction
- TF-IDF vectorization
- Machine learning model training
- Model evaluation
- Confusion matrix visualization
- Testing on new messages
- Saving and loading the trained model and TF-IDF vectorizer

## Model Performance

The model achieved the following results:

| Metric | Score |
|---|---:|
| Accuracy | 0.9507 |
| Precision | 1.0000 |
| Recall | 0.6309 |
| F1-Score | 0.7737 |

## Confusion Matrix

The confusion matrix shows the following results:

- True Ham: 966
- Ham classified as Spam: 0
- Spam classified as Ham: 55
- True Spam: 94

## Example Predictions

### Spam

**Message:**
> Congratulations! You have won a free prize. Click now!

**Prediction:** Spam

### Ham

**Message:**
> Hey, are you coming to class tomorrow?

**Prediction:** Ham

### Another Spam Example

**Message:**
> Congratulations! You won a free iPhone. Claim now!

**Prediction:** Spam

### Another Ham Example

**Message:**
> Give me notes

**Prediction:** Ham

## Technologies Used

- Python
- Scikit-learn
- TF-IDF
- Machine Learning
- Natural Language Processing
- Matplotlib
- Joblib
- Jupyter Notebook / Google Colab

## Saved Files

The trained model and TF-IDF vectorizer are saved using Joblib:

- `spam_classifier_model.pkl`
- `tfidf_vectorizer.pkl`

## How to Use

Run the notebook and enter a message when prompted:

```text
Enter a message:
