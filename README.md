# Word2Vec News Similarity

Semantic similarity analysis of business news headlines
using pre-trained Google Word2Vec embeddings.

## Overview

- Amazon news dataset: 8,369 articles
- 7,174 distinct non-empty titles
- 300-dimensional word embeddings
- Cosine similarity ranking
- Top 10 and top 50 most similar headlines
- Automated result validation

## Technologies

Python, Gensim, NumPy, Jupyter Notebook and uv.

## Reproduction

Use Python 3.13 and uv:

    uv venv --python 3.13
    uv pip install -r requirements.txt

Place the following files in the project directory:

- GoogleNews-vectors-negative300.bin.gz
- webzio_amazon.json

The model and dataset are not distributed with this repository.

Launch Jupyter:

    uv run --no-project python -m notebook

Open the notebook and execute all cells.

## Academic Context

Introduction to AI coursework.
Master in Financial Technology, IE University, 2026.

## Data and Model Sources

Google News Word2Vec pre-trained model:
https://drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM/edit?resourcekey=0-wjGZdNAUop6WykTtMip30g

Original Word2Vec project:
https://code.google.com/archive/p/word2vec/

News dataset provider:
https://webz.io/

The Amazon dataset was provided by IE University
for educational purposes and is not redistributed
through this repository.
