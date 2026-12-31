| Method | Train | Test | Setting | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|---|---|
| majority\_class | en | en | in-language | 0.5465 | 0.0000 | 0.0000 | 0.0000 |
| tfidf\_logreg | en | en | in-language | 0.7300 | 0.7041 | 0.6979 | 0.7010 |
| mbert | en | en | in-language | 0.9390 | 0.9153 | 0.9537 | 0.9341 |
| majority\_class | de | de | in-language | 0.5525 | 0.0000 | 0.0000 | 0.0000 |
| tfidf\_logreg | de | de | in-language | 0.6610 | 0.6603 | 0.4994 | 0.5687 |
| mbert | de | de | in-language | 0.8720 | 0.8304 | 0.8972 | 0.8625 |
| mbert | en | de | cross-lingual (zero-shot) | 0.8615 | 0.8140 | 0.8950 | 0.8526 |
| mbert | de | en | cross-lingual (zero-shot) | 0.9260 | 0.8861 | 0.9603 | 0.9217 |
