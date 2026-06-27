
# Text Cleaner and Basic Tokenizer

A beginner-friendly Natural Language Processing (NLP) project that implements a complete text preprocessing pipeline from scratch using Python, Regular Expressions, and NLTK.

This project demonstrates the fundamental preprocessing steps required before applying Machine Learning or Deep Learning models to textual data.

---

## Features

- Convert text to lowercase
- Remove URLs
- Remove numbers
- Remove punctuation
- Remove extra whitespace
- Tokenize text into words
- Remove English stopwords
- Modular preprocessing pipeline

---

## Technologies Used

- Python
- NLTK
- Regular Expressions (`re`)
- Jupyter Notebook

---

## Project Structure

```
Text-Cleaner-and-Basic-Tokenizer/
│
├── tokenizer.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Text Preprocessing Pipeline

```
Raw Text
    ↓
Lowercase
    ↓
Remove URLs
    ↓
Remove Numbers
    ↓
Remove Punctuation
    ↓
Remove Extra Spaces
    ↓
Tokenization
    ↓
Remove Stopwords
    ↓
Clean Tokens
```

---

## Example

### Input

```text
I LOVE Python!!! Visit https://python.org. I have 2 books.
```

### Output

```python
['love', 'python', 'visit', 'books']
```

---

## How to Run

### Clone the repository

```bash
git clone https://github.com/Shaila-Yasin/Basic_tokenizer.git
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `tokenizer.ipynb` and run all cells.

---

## Learning Outcomes

Through this project, I learned:

- Text preprocessing fundamentals
- Tokenization
- Regular Expressions for text cleaning
- Stopword removal using NLTK
- Building modular preprocessing functions
- Creating an NLP preprocessing pipeline

---

## Future Improvements

- Lemmatization
- Stemming
- Email removal
- Emoji removal
- HTML tag removal
- Hashtag and mention handling
- Support for multiple languages

---

## Author

**Shaila Yasin**

## GitHub

https://github.com/Shaila-Yasin

This project was created as part of my journey toward becoming an AI Engineer by learning Natural Language Processing fundamentals.
````
