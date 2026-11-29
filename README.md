# NLP-Project

# SMS Spam Detection

An NLP course project that compares traditional and pretrained NLP methods for SMS spam classification, focusing on legitimate messages containing spam-associated words.

## Methods
- **Traditional:** TF-IDF + Logistic Regression.
- **Pretrained:** all-mpnet-base-v2 + Logistic Regression.

## Dataset
UCI SMS Spam Collection — 5,157 messages after preprocessing.

## Results

| Metric | Traditional | Pretrained |
|---|---:|---:|
| Accuracy | 98.19% | 99.10% |
| Macro F1 | 95.64% | 97.87% |
| Challenge FPR | 2.90% | 0.00% |

## How to Run
Open the notebook in Google Colab, provide the dataset, and run all cells. Use the **Try it** section to classify new messages.

## Team Members
- Zahra Hayyan
- Alzahraa Alabbad
- Raseel Aljabr

**Imam Abdulrahman Bin Faisal University**  
Natural Language Processing | 7FA1 | Group 8 | 2026–2027
