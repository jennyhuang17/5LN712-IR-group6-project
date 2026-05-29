# Code repo for Group 6, Information Retrieval

This repository reflects each group member's contribution on code development for the project. It contains all retrieval system implementations and evaluation code for the comparative study of three retrieval paradigms on the IBM watsonx technical documentation dataset:

- **BM25** — sparse keyword-based baseline
- **Dense retrieval** — using MiniLM and MPNet bi-encoder models
- **Hybrid retrieval (RRF)** — combining BM25 and dense rankings via Reciprocal Rank Fusion

Evaluation metrics include Recall@k and nDCG@k. A stratified analysis by query type is also included.

## Repository structure

| File | Description |
|------|-------------|
| `IR-data.ipynb` | Data preprocessing |
| `stratified.ipynb` | Stratified analysis by query type |
| `baseline_a.ipynb` | BM25 model and evaluation |
| `baseline_b.ipynb` | Dense retrieval models (MiniLM, MPNet) and evaluation |
| `hybrid.ipynb` | Hybrid RRF models and evaluation |

## Team contributions

| Member | Contribution |
|--------|-------------|
| Jie | Data preprocessing (`IR-data.ipynb`), stratified analysis (`stratified.ipynb`) |
| Yingjie | BM25 model and evaluation (`baseline_a.ipynb`) |
| Diana | Dense retrieval models and evaluation (`baseline_b.ipynb`) |
| Yu Chien | Hybrid RRF models and evaluation (`hybrid.ipynb`) |