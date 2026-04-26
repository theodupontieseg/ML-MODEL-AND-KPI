# Emotion Classification using Machine Learning and LLMs

## Project Description

This project evaluates multiple machine learning models for emotion classification using a human annotated dataset. The objective is to compare traditional machine learning models, transformer-based models, and zero-shot large language models.

---

## Dataset

The dataset used is the **TweetEval Emotion Dataset**.

Source:  
https://huggingface.co/datasets/cardiffnlp/tweet_eval

The dataset contains tweets annotated by humans with four emotion labels:

- anger
- joy
- optimism
- sadness

Due to computational limitations, a subset of the dataset was used.

---

## Models Implemented

Three supervised models were trained:

- Support Vector Machine (SVM)
- Logistic Regression
- DistilBERT

Two zero-shot LLM models were also evaluated:

- BART Large MNLI
- DeBERTa Zero-shot

---

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Cohen Kappa (agreement with human annotations)

---

## Results

| Model | Accuracy | Precision | Recall | F1 Score | Cohen Kappa |
|------|------|------|------|------|------|
| SVM | 0.638 | 0.633 | 0.638 | 0.628 | 0.472 |
| Logistic Regression | 0.609 | 0.656 | 0.609 | 0.573 | 0.406 |
| DistilBERT | 0.790 | 0.793 | 0.790 | 0.791 | 0.702 |
| Zero-shot BART-MNLI | 0.770 | 0.795 | 0.770 | 0.775 | 0.669 |
| Zero-shot DeBERTa | 0.790 | 0.798 | 0.790 | 0.788 | 0.693 |

DistilBERT achieved the best performance among the trained models.  
Zero-shot models also performed competitively despite not being trained on the dataset.

---

## Project Structure

ML_MODEL_AND_KPI  
│  
├── ML_MODEL_AND_KPI.ipynb  
└── README.md  

---

## How to Run

Open the notebook:

ML_MODEL_AND_KPI.ipynb

Run the cells sequentially to reproduce the experiments.

---

## Conclusion

The results show that transformer-based models outperform classical machine learning models for emotion classification tasks.

DistilBERT achieved the best performance due to its ability to capture contextual semantic information. Zero-shot models provide a strong alternative without requiring training.

