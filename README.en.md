
<div align="center">

# 🧠 Turkish Nested Chunking with CRFs

🌐 **Documentation:** [English](README.md) | [Türkçe](README.tr.md)

### Natural Language Processing · Sequence Labeling · Model Evaluation

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-0B4F82?style=flat-square)
![CRF](https://img.shields.io/badge/Conditional_Random_Fields-087E8B?style=flat-square)
![Status](https://img.shields.io/badge/Status-Educational_Project-2563EB?style=flat-square)

**A sequence-labeling project exploring Turkish phrase boundaries and nested grammatical structures using Conditional Random Fields.**

</div>

---

## 🔍 Project Overview

This project applies Conditional Random Fields (CRFs) to identify phrase and clause structures in Turkish sentences.

It trains three separate models to predict:

- **CHUNK-OUTER:** Noun, verb, and adverbial phrases
- **CHUNK-INNER:** Nested relative-clause structures
- **CLAUSE:** Relative and complement clauses

The project includes data preprocessing, feature extraction, model training, evaluation, and prediction on user-provided Turkish sentences.

## 🛠️ Technologies

- Python
- sklearn-crfsuite
- Scikit-learn
- Pandas and NumPy
- Matplotlib and Seaborn
- Joblib

## 📊 Dataset

The dataset contains **400 template-generated Turkish sentences**, organized in CoNLL format.

| Dataset | Sentences |
|---|---:|
| Training | 320 |
| Testing | 80 |
| Total | 400 |

Each token is annotated using five columns:

`ID FORM CHUNK-OUTER CHUNK-INNER CLAUSE`

## ⚙️ Methodology

**1. Feature Extraction**

Token-level features are extracted and converted into representations suitable for CRF sequence labeling.

**2. Model Training**

Three CRF models are trained independently for outer chunks, inner chunks, and clause boundaries.

The models use L-BFGS optimization with L1/L2 regularization.

**3. Evaluation**

Performance is evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

## 📈 Results

The recorded evaluation results on the template-generated test set are:

| Model | Token Accuracy |
|---|---:|
| Outer Chunking | 99.82% |
| Inner Chunking | 100.00% |
| Clause Tagging | 100.00% |

The test set contains 80 sentences and 543 tokens.

### Confusion Matrices

![Model Evaluation](outputs/all_confusion_matrices.png)

[View the detailed evaluation report](outputs/evaluation_report.md)

## ⚠️ Limitations

The dataset was generated using predefined sentence templates.

Although the models achieved high accuracy on this test set, these results do not establish equivalent performance on naturally written Turkish.

Testing on independent, naturally occurring text would be necessary to assess real-world generalization.

This limitation illustrates an important machine learning challenge: strong evaluation scores do not always imply reliable performance beyond the original data distribution.

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/Rima2002/NLP_chunking.git
cd NLP_chunking
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Train the three models:

```bash
python src/train.py
```

Evaluate the trained models:

```bash
python src/evaluate.py
```

Run predictions on a Turkish sentence:

```bash
python src/predict.py
```

Evaluation reports and visualization files are saved in the `outputs/` directory.

## 📁 Project Structure

```text
NLP_chunking/
├── data/
│   ├── train.conll
│   └── test.conll
├── src/
│   ├── data_loader.py
│   ├── features.py
│   ├── train.py
│   ├── evaluate.py
│   └── predict.py
├── scripts/
│   └── generate_dataset.py
├── outputs/
├── requirements.txt
└── README.md
```

## 🔭 Future Improvements

- Evaluate on an independent Turkish corpus
- Test generalization to unseen sentence structures
- Compare CRF models with alternative sequence-labeling methods
- Analyze model errors across different grammatical structures

---

<div align="center">

**Developed by Rima Farah Eleuch**

Computer Engineering · Bursa Technical University

[GitHub Profile](https://github.com/Rima2002)

</div>
