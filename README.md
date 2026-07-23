# Amazon Reviews Sentiment Analysis using Word2Vec and LSTM

## Overview

This project focuses on binary sentiment classification of Amazon mobile phone reviews using Natural Language Processing (NLP) techniques and Deep Learning.

The goal of this project is to classify customer reviews into positive and negative sentiment based on their textual content.

The project explores the use of pre-trained word embeddings combined with a Long Short-Term Memory (LSTM) neural network for sentiment analysis.

---

## Dataset

The dataset used in this project is the **Amazon Unlocked Mobile Reviews Dataset** from Kaggle.

The dataset contains approximately 400,000 reviews of unlocked mobile phones sold on Amazon.com.

### Features

- Product Title
- Brand
- Price
- Rating
- Review Text
- Number of helpful votes

### Sentiment Classification

The original ratings range from 1 to 5.

For binary sentiment classification:

- Positive sentiment: Rating > 3
- Negative sentiment: Rating < 3
- Neutral reviews (Rating = 3) were removed

This transformation simplifies the problem into a binary classification task.

---

## Methodology

The project follows an end-to-end NLP pipeline:

1. Data loading and preparation
2. Text tokenization and sequence padding
3. Train-test split
4. Loading pre-trained Google News Word2Vec embeddings
5. Creation of the embedding matrix
6. Development of an LSTM-based sentiment classification model
7. Model training and monitoring of training/validation accuracy
8. Model evaluation using accuracy, precision, recall and F1-score
9. Sentiment prediction on new reviews

---

## Word Embeddings

Pre-trained **Google News Word2Vec embeddings** were used.

Each word is represented as a 300-dimensional vector that captures semantic relationships between words.

An embedding matrix was created by mapping each word in the dataset vocabulary to its corresponding Word2Vec vector.

---

## Model Architecture

The sentiment classification model consists of:

a)Input Text

b)Embedding Layer
(Pre-trained Word2Vec embeddings)

c)LSTM Layer
(128 units)

d)Dense Layer
(64 neurons, ReLU activation)

e)Output Layer
(1 neuron, Sigmoid activation)

f)Positive / Negative Sentiment


---

## Model Training

The model was trained while monitoring:

- Training accuracy
- Validation accuracy
- Training loss
- Validation loss

The accuracy curves showed a rapid improvement during the first epochs, followed by stabilization as the model approached its optimal performance.

The small difference between training and validation performance indicated good generalization without significant overfitting.

---

## Evaluation Metrics

Due to class imbalance in the dataset, accuracy alone was not considered a sufficient evaluation metric.

Additional evaluation metrics were calculated, with **F1-score** being considered the main performance indicator.

### Test Results

| Metric | Score |
|---|---:|
| Test Loss | 0.0931 |
| Accuracy | 0.9705 |
| Precision | 0.9817 |
| Recall | 0.9787 |
| F1 Score | 0.9802 |

---

## Training Performance

![Training and Validation Accuracy](Images/Accuracy Progression During Training and Validation.png)

---

## Technologies Used

- Python
- NumPy
- Pandas
- TensorFlow / Keras
- Gensim
    - Word2Vec
    - KeyedVectors
- Natural Language Processing (NLP)
- Deep Learning
    - Long Short-Term Memory Networks (LSTM)



