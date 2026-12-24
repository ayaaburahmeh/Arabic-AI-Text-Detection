
# Arabic AI Text Detection

A machine learning project for classifying Arabic text
as human-written or AI-generated.

## Methodology

- Arabic text cleaning and preprocessing.
- Text representation using BoW, TF-IDF, and AraVec.
- Training and comparison of five machine learning models.
- Hyperparameter tuning using GridSearchCV
  with 5-fold cross-validation.

## Results

| Model | Accuracy |
|---|---:|
| SVM + TF-IDF | 83.23% |
| Random Forest + TF-IDF | 81.99% |

## Technologies

Python, Pandas, NumPy, NLTK, Scikit-learn, Gensim.

## Limitations

The notebook requires the original dataset and
pre-trained AraVec embeddings to reproduce the results.
Local file paths may need to be updated.
