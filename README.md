# Language Identification using Character N-Grams

## Overview

This project implements a lightweight language identification system using character-level bigrams. The model is designed to classify text into one of three languages:

- English
- Spanish
- French

The implementation is fully data-driven and does not rely on any pre-trained models or external language detection libraries.

---

## Methodology

This project follows a character-level n-gram approach based on Cavnar and Trenkle (1994).

The pipeline consists of the following steps:

### 1. Text Preprocessing

- Convert text to lowercase
- Remove punctuation and non-alphabetic characters
- Normalize spacing

### 2. Feature Extraction

- Generate character bigrams using boundary-aware tokenization

Example:

# Language Identification using Character N-Grams

## Overview

This project implements a lightweight language identification system using character-level bigrams. The model is designed to classify text into one of three languages:

- English
- Spanish
- French

The implementation is fully data-driven and does not rely on any pre-trained models or external language detection libraries.

---

## Methodology

This project follows a character-level n-gram approach based on Cavnar and Trenkle (1994).

The pipeline consists of the following steps:

### 1. Text Preprocessing

- Convert text to lowercase
- Remove punctuation and non-alphabetic characters
- Normalize spacing

### 2. Feature Extraction

- Generate character bigrams using boundary-aware tokenization

Example:
`text → ["_t", "te", "ex", "xt", "t_"]`

### 3. Profile Construction

- Extract bigram frequencies for each language
- Build language-specific profiles from training text

### 4. Scoring and Classification

- Convert input text into bigrams
- Compare against each language profile
- Count matching bigrams to compute scores
- Predict the language with the highest score

### 5. Confidence Estimation

Confidence is calculated as:

`confidence = winning_score / total_score`

---

## Example

**Input:**
`The patient is recovering well and the treatment is effective.`

**Output:**

`Language: English
Confidence: 0.82`

---

## Data Disclaimer

The sample texts used for testing were synthetically generated to represent typical patterns of English, Spanish, and French. These examples are used solely for demonstration and evaluation purposes.

---

## Reference

Cavnar, W.B. and Trenkle, J.M. (1994). _N-Gram-Based Text Categorization_.  
Available at: https://www.researchgate.net/publication/2375544_N-Gram-Based_Text_Categorization

---

## Notes

- Implemented using standard Python only
- No external language detection libraries used
- Designed for clarity, interpretability, and educational purposes

---

## Author

Kazi Alif Haider

---

## Summary

A simple and interpretable language identification system using character bigram statistics.
