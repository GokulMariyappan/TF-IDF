# TF-IDF and Cosine Similarity for Information Retrieval

## Overview

This project demonstrates the implementation of Term Frequency–Inverse Document Frequency (TF-IDF) and cosine similarity for information retrieval tasks. It includes both a conceptual implementation from scratch and a practical implementation using the scikit-learn library.

The goal is to understand how documents can be represented as vectors and how similarity between a query and documents can be computed to rank relevance.

---

## Motivation

Traditional information retrieval systems relied on exact keyword matching, which lacked the ability to rank documents based on relevance. This led to inefficient retrieval, especially in large corpora.

TF-IDF was introduced as a statistical method to evaluate the importance of a word in a document relative to a collection. Combined with cosine similarity, it enabled ranking of documents based on how closely they match a query.

---

## Concepts

### Term Frequency (TF)

Measures how frequently a term appears in a document.

TF(t, d) = (Number of times term t appears in document d) / (Total number of terms in document d)

---

### Inverse Document Frequency (IDF)

Measures how important a term is across the corpus.

IDF(t) = log(N / df(t))

Where:

* N = total number of documents
* df(t) = number of documents containing term t

---

### TF-IDF

TF-IDF is the product of TF and IDF. It assigns higher weight to terms that are frequent in a document but rare across the corpus.

---

### Cosine Similarity

Cosine similarity measures the similarity between two vectors based on the angle between them.

cos(θ) = (A · B) / (||A|| × ||B||)

This ensures that similarity is based on direction rather than magnitude, making it suitable for text comparison.

---

## Implementation

### 1. Using scikit-learn

This approach uses optimized implementations for real-world usage.

Features:

* Automatic tokenization
* Efficient sparse matrix representation
* Built-in cosine similarity computation

---

### 2. From Scratch Implementation

This implementation provides a deeper understanding of:

* Tokenization
* Vocabulary construction
* TF computation
* IDF computation
* Vector formation
* Cosine similarity calculation

---

## Use Cases

* Search engines for ranking documents based on query relevance
* Document similarity and clustering
* Plagiarism detection systems
* Resume and job description matching
* Content-based recommendation systems
* Feature extraction in natural language processing pipelines

---

## Limitations

### Lack of Semantic Understanding

TF-IDF treats words independently and does not capture meaning. Synonyms such as "car" and "automobile" are considered different.

---

### Bag-of-Words Assumption

Word order is ignored, which can lead to loss of contextual meaning.

---

### High Dimensionality

The vector space can become very large and sparse, especially with large vocabularies.

---

### No Context Awareness

The same word has the same representation regardless of context.

---

## Modern Improvements

To address the limitations of TF-IDF, modern systems use advanced techniques:

### Word Embeddings

Models like Word2Vec and GloVe capture semantic relationships between words.

---

### Contextual Models

Transformer-based models such as BERT generate context-aware representations of text.

---

### Dense Retrieval

Instead of sparse vectors, dense embeddings are used for similarity search in vector databases.

---

### Hybrid Retrieval Systems

Modern search systems combine TF-IDF with semantic embeddings to achieve both precision and contextual relevance.

---

## Conclusion

TF-IDF and cosine similarity form the foundation of classical information retrieval systems. While they have limitations, they remain important due to their simplicity, interpretability, and efficiency. Understanding these concepts is essential before moving to more advanced retrieval techniques.

---

## Requirements

* Python 3.x
* scikit-learn

Install dependencies:

```bash
pip install scikit-learn
```

---

## How to Run

1. Add your documents and query in the script
2. Run the Python file
3. View similarity scores for each document

---

## Future Work

* Implement BM25 ranking
* Compare TF-IDF with embedding-based retrieval
* Build a semantic search engine using transformer models
* Integrate with a vector database for scalable retrieval
