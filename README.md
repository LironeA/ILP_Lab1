# IMDb Sentiment Analysis

Тема проєкту: бінарна класифікація тональності IMDb-відгуків на фільми.

## Датасет

Використовується файл `data/IMDB Dataset.csv` з двома стовпцями:

- `review` - текст відгуку;
- `sentiment` - мітка класу `positive` або `negative`.

## Встановлення залежностей

```bash
pip install -r requirements.txt
```

## Запуск ноутбука

```bash
jupyter notebook imdb_sentiment_analysis.ipynb
```

Після відкриття ноутбука потрібно виконати клітинки зверху вниз.

## Реалізовані моделі

- Naive Bayes з TF-IDF
- Logistic Regression з TF-IDF
- Linear Support Vector Machine з TF-IDF
- Decision Tree з TF-IDF
- Long Short-Term Memory
- Bidirectional Long Short-Term Memory
- fastText

Усі моделі оцінюються за Accuracy, Precision, Recall, F1-score і часом навчання.
