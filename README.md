# SMS Spam Classifier

A logistic regression-based spam classifier for SMS messages.

## Overview

This project implements a simple spam detection model using:
- Python
- scikit-learn (LogisticRegression, TfidfVectorizer)
- SMS spam dataset

The model classifies messages as:
- **0 = ham** (non-spam)
- **1 = spam**

## Model Performance

| Metric       | Class 0 (Ham) | Class 1 (Spam) |
|--------------|---------------|----------------|
| Precision    | 0.97          | 1.00           |
| Recall       | 1.00          | 0.77           |
| F1-score     | 0.98          | 0.87           |
| Support      | 966           | 149            |

- **Overall accuracy**: 0.970
- **Confusion matrix**:
[[966 0]
[ 34 115]]


## Interpretation

- Excellent at detecting ham messages (perfect recall for ham).
- Very careful about not misclassifying ham as spam.
- Misses some spam messages: about 23% of spam is classified as ham.

## How to Use

1. Install dependencies:
```bash
pip install pandas scikit-learn seaborn matplotlib
```

2. Run the notebook:
```bash
jupyter notebook sms_spam_classifier.ipynb
```

3. Test your own messages by modifying the `test_messages` list in the notebook.

## Limitations

- The model sometimes misclassifies spam that looks like normal messages.
- Example:
  - "Free entry in a weekly competition to win tickets" → ham (incorrect)

## Next Steps

- Improve text preprocessing (URLs, numbers, capitalization).
- Use more advanced models or pre-trained embeddings.
- Add more diverse spam examples to the training data.

## Project Structure

- `sms_spam_classifier.ipynb` – main notebook
- `README.md` – this file

## License

This project is for educational purposes.
