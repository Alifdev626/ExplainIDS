# ExplainIDS

**A Fuzzy Kohonen-Hopfield Framework for Explainable Network Intrusion Detection**

ExplainIDS is a hybrid neural network system that detects malicious network traffic — including previously unseen (zero-day) attacks — while explaining *why* each decision was made. Built as a research project for CSE 414 (Neural Networks), it combines classical unsupervised neural architectures with fuzzy logic and associative memory to produce interpretable, human-readable intrusion alerts.

## 🎯 Overview

Most intrusion detection systems act as black boxes: they flag traffic as malicious without explaining why, and they struggle to recognize attacks they weren't explicitly trained on. ExplainIDS addresses both problems by combining four components into a single pipeline:

1. **Kohonen Self-Organizing Map (SOM)** — learns clusters of normal vs. anomalous traffic patterns in an unsupervised manner
2. **Fuzzy Logic Layer** — converts hard classifications into confidence scores (e.g. "82% likely malicious") instead of binary yes/no decisions
3. **Hopfield Associative Memory** — recalls similarity to known attack patterns even from partial or noisy input, enabling partial detection of zero-day attacks
4. **Explainability Layer** — generates human-readable justifications for each flagged connection (e.g. "flagged due to abnormal packet size and rare destination port")

## ✨ Key Features

- 🔍 Unsupervised anomaly detection — no need for fully labeled attack data
- 📊 Confidence-based scoring via fuzzy membership functions
- 🧠 Associative memory recall for detecting novel/unseen attack patterns
- 💬 Built-in explainability — every alert comes with a reason
- 📈 Benchmarked against standard baselines (K-Means, standalone SOM)

## 🗂️ Dataset

- [NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html)
- [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) *(optional, for cross-dataset evaluation)*

## 🛠️ Tech Stack

- **Language:** Python
- **Environment:** Google Colab
- **Libraries:** NumPy, Pandas, MiniSom, scikit-fuzzy, Matplotlib, Seaborn, scikit-learn

## 📁 Project Structure

```
ExplainIDS/
├── data/                  # Dataset files and preprocessing scripts
├── notebooks/             # Colab/Jupyter notebooks for each pipeline stage
├── src/
│   ├── som.py             # Kohonen SOM implementation
│   ├── fuzzy_layer.py     # Fuzzy confidence scoring
│   ├── hopfield.py        # Hopfield associative memory module
│   └── explainability.py  # Rule-based explanation generator
├── results/               # Evaluation metrics, plots, confusion matrices
└── README.md
```

## 📊 Evaluation Metrics

- Accuracy, Precision, Recall, F1-score
- False Positive Rate
- Zero-day / unseen attack detection rate
- Ablation study across each pipeline component

## 📖 Background

This project is developed as part of the CSE 414 (Neural Networks) course at R. P. Shaha University, applying core syllabus concepts — Kohonen networks, Hebbian learning, Hopfield associative memory, and fuzzy machine intelligence — to a real-world network security problem.

## 📄 Status

🚧 Work in progress — research project under active development.

## 📜 License

MIT License *(update as appropriate)*
