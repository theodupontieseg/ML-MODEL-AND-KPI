# Emotion Classification using Machine Learning and LLMs

## Project Description

This project focuses on training and evaluating multiple Machine Learning models for text classification using a human annotated dataset. The objective is to compare traditional ML models, transformer-based models, and zero-shot Large Language Models.

The models are evaluated using standard classification metrics and agreement metrics with human annotations.



## Dataset

The dataset used in this project is:

**TweetEval Emotion Dataset**

Source:
https://huggingface.co/datasets/cardiffnlp/tweet_eval

The dataset contains tweets annotated by humans with the following emotion labels:

- anger
- joy
- optimism
- sadness

Due to computational limitations, a subset of the dataset was used.



## Models Implemented

Three machine learning models were trained:

1. Support Vector Machine (SVM)
2. Logistic Regression
3. DistilBERT (Transformer-based model)

Additionally, two zero-shot LLM models were evaluated:

- facebook/bart-large-mnli
- deberta-v3-base-zeroshot



## Evaluation Metrics

The following metrics were used to evaluate model performance:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Cohen’s Kappa (agreement with human annotations)



## Results

Example comparison:

| Model | Accuracy | F1 Score | Cohen Kappa |
|------|------|------|------|
| SVM | | | |
| Logistic Regression | | | |
| DistilBERT | | | |
| Zero-shot BART | | | |
| Zero-shot DeBERTa | | | |

DistilBERT achieved the best performance among the trained models, while zero-shot models provided competitive results without training.



## Project Structure
ML-Emotion-Classification
│
├── notebook.ipynb
├── models/
├── results/
├── presentation.pptx
├── requirements.txt
└── README.md



## Conclusion

This project demonstrates the comparison between classical machine learning models, transformer-based models, and zero-shot LLMs for emotion classification.

Transformer models generally outperform classical models due to their ability to capture contextual information.
