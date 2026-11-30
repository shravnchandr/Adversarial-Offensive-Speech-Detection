# Adversarial Offensive Speech Detection

How robust are offensive-language classifiers when people disguise what they write? This project
(2021) trains four kinds of model on tweets from **OLID**, the Offensive Language Identification
Dataset (OffensEval 2019). It tests them on the original tweets and on deliberately altered
versions, and checks whether training on altered text makes the models harder to fool.

OLID labels each tweet at three levels:

| Subtask | Question |
|---|---|
| **A** | Is the tweet offensive? |
| **B** | If so, is it targeted at someone? |
| **C** | If targeted, is the target an individual, a group or something else? |

## The adversarial changes

To imitate how people dodge filters, the altered ("adversarial") tweets combine these changes. The
HMTL notebooks also try the WordNet and character-deletion changes on their own.

- every other word replaced with a WordNet synonym;
- random characters deleted from the other words;
- emojis converted to their meaning in words;
- non-alphabetic characters and stopwords removed, and everything lowercased.

## Models

| Model | Library | Notes |
|---|---|---|
| LSTM | Keras | trained from scratch |
| LSTM + GloVe | Keras | 840B-token, 300-dimension GloVe embeddings |
| BERT | Keras / PyTorch | `bert-base-uncased`, fine-tuned |
| HMTL | PyTorch | hierarchical multi-task learning: one shared model with a head per subtask, so A, B and C learn from each other |

## Results

Validation accuracy (%) on **subtask A** for each train → test combination. The full table,
including losses and subtasks B and C, is in `Adversarial Updates/Adversarial Update.pdf`.

| Train → Test | LSTM | GloVe | BERT | HMTL |
|---|---:|---:|---:|---:|
| Original → Original | 73.30 | 76.32 | 78.59 | 78.59 |
| Original → Adversarial | 70.07 | 74.03 | 74.47 | 74.90 |
| Adversarial → Adversarial | 71.30 | 73.67 | 75.92 | 75.34 |
| Adversarial → Original | 74.47 | 76.21 | **79.23** | 77.15 |

What the table shows:

- **Disguised text fools every model.** Trained on original tweets, all four lose 2–4 points on
  the altered ones. BERT also overfits badly in that setting: 99% training accuracy against
  74% on validation.
- **Training on altered text helps.** It recovers part of that loss on altered tweets (BERT
  74.5 → 75.9) and doesn't hurt accuracy on the original tweets. BERT trained this way scores
  the best result of all on them (79.2).
- **BERT and HMTL lead throughout.** HMTL's shared multi-task model matches BERT on the
  original data.

## Repository

```
data/                 # train.csv (31,776 tweets) and test.csv (7,944), each with OLID labels for subtasks A, B and C
Adversarial Updates/  # adversarial training notebooks and the results table (PDF)
BERT/                 # BERT fine-tuning across all three subtasks
HMTL/                 # hierarchical multi-task models, with the WordNet and character-deletion variants
Multitask Models/     # earlier LSTM multi-task experiments (shared and soft parameter sharing)
```

**Stack:** PyTorch · Keras/TensorFlow · Hugging Face Transformers (BERT) · GloVe · NLTK WordNet

OLID: Zampieri et al., *Predicting the Type and Target of Offensive Posts in Social Media* (NAACL 2019).

---

Part of my [portfolio](https://shravnchandr.github.io/) · Shravan Chandra, Machine Learning Engineer
