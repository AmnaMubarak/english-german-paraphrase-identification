# English–German Paraphrase Identification

This repository contains the experiment notebook, dependencies, and results for paraphrase identification on PAWS-X in English and German.

## What the project does

Given two sentences, the system predicts whether they are paraphrases.

We compare:

1. **TF-IDF + Logistic Regression** — classical baseline
2. **Multilingual BERT** (`bert-base-multilingual-cased`) — pretrained multilingual model

Dataset: [PAWS-X](https://huggingface.co/datasets/google-research-datasets/paws-x)\
Paper: Yang et al., 2019, [PAWS-X](https://aclanthology.org/D19-1382/)

## Repository contents

```
notebooks/PAWSX_English_German_Paraphrase.ipynb   full experiment code
requirements.txt                                  dependencies
results/                                          metrics, tables, and figures
README.md                                         this walkthrough
```

The notebook is self-contained. It downloads the dataset and runs every experiment.

## Dependencies

Python 3.10 or later is recommended. A GPU is strongly recommended for BERT training.

```bash
pip install -r requirements.txt
```

Main packages:

* `datasets` — download PAWS-X
* `pandas`, `numpy`, `scipy` — data handling
* `scikit-learn` — TF-IDF and Logistic Regression
* `torch`, `transformers` — multilingual BERT
* `matplotlib`, `seaborn` — figures

The reported results were produced on Google Colab with a Tesla T4 GPU.

## How to run

### Google Colab (recommended)

1. Open `notebooks/PAWSX_English_German_Paraphrase.ipynb` in Colab.
2. Set `Runtime → Change runtime type → T4 GPU`.
3. Run all cells.

### Local Jupyter

```bash
pip install -r requirements.txt
jupyter notebook notebooks/PAWSX_English_German_Paraphrase.ipynb
```

## Code walkthrough

The notebook is organised in this order.

### 1. Install packages and check the GPU

Installs `transformers`, `datasets`, `accelerate`, and `sentencepiece`, then checks whether CUDA is available.

### 2. Imports and helper functions

Loads the libraries and defines:

* text normalisation and tokenisation
* accuracy, precision, recall, F1, and confusion-matrix calculation
* saving of metrics and predictions

### 3. Load PAWS-X

Downloads English and German PAWS-X from Hugging Face.

| Language | Train | Validation | Test |
|---|---|---|---|
| English | 49,401 | 2,000 | 2,000 |
| German | 49,129 | 2,000 | 2,000 |

Empty German training pairs are dropped. Validation and test sets are human-translated.

### 4. Baseline: TF-IDF + Logistic Regression

Each sentence pair is converted into TF-IDF features:

* absolute difference of the two sentence vectors
* shared unigrams and bigrams
* cosine similarity
* Jaccard word overlap
* length difference

Logistic Regression is trained on the training set. The best `C` value is chosen on the validation set. The selected model is then evaluated on the test set.

### 5. Multilingual BERT

`bert-base-multilingual-cased` is fine-tuned as a sentence-pair classifier:

* input format: `[CLS] sentence 1 [SEP] sentence 2 [SEP]`
* 3 epochs, batch size 32, learning rate 3e-5, max length 128
* one model trained on English, one model trained on German
* each model is tested on its own language and, zero-shot, on the other language

### 6. Results, charts, and error analysis

The notebook prints the metric table and draws:

* in-language comparison of the methods
* accuracy versus word overlap
* confusion matrices

It also lists test pairs that one method gets right and the other gets wrong.

### 7. Example pair

Shows one test pair, its gold label, and its word overlap.

### 8. Download results

Saves the outputs and, in Colab, downloads `results.zip`.

## Results

| Method | Train | Test | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| TF-IDF + LogReg | en | en | 0.7300 | 0.7041 | 0.6979 | 0.7010 |
| mBERT | en | en | 0.9390 | 0.9153 | 0.9537 | 0.9341 |
| TF-IDF + LogReg | de | de | 0.6610 | 0.6603 | 0.4994 | 0.5687 |
| mBERT | de | de | 0.8720 | 0.8304 | 0.8972 | 0.8625 |
| mBERT | en | de | 0.8615 | 0.8140 | 0.8950 | 0.8526 |
| mBERT | de | en | 0.9260 | 0.8861 | 0.9603 | 0.9217 |

mBERT is stronger than TF-IDF in both languages. German is harder than English. The English-trained BERT model also transfers to German without retraining.

Figures are in `results/figures/`.

## Reference

Yang, Y., Zhang, Y., Tar, C., and Baldridge, J. (2019). PAWS-X: A Cross-lingual Adversarial Dataset for Paraphrase Identification. *EMNLP-IJCNLP 2019*.
