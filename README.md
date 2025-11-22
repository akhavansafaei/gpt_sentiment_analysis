# GPT Sentiment Analysis

A sentiment analysis project using GPT (Generative Pre-trained Transformer) models for text classification. This project implements and compares OpenAI GPT and GPT-2 models on sentiment analysis tasks, with and without text preprocessing.

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Models](#models)
- [Datasets](#datasets)
- [Preprocessing](#preprocessing)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Failed Models](#failed-models)
- [Requirements](#requirements)
- [Documentation](#documentation)

## 🎯 Overview

This project explores the effectiveness of GPT-based models for sentiment analysis tasks. It implements:

- **OpenAI GPT** and **GPT-2** models fine-tuned for sentiment classification
- Comparison of model performance with and without preprocessing
- Multiple benchmark datasets evaluation
- Comprehensive text preprocessing pipeline
- Performance metrics and visualizations

## 📁 Project Structure

```
gpt_sentiment_analysis/
├── Preprocessed_openai_gpt_classifier_IMDB.ipynb  # Main notebook (preprocessed)
├── codes/
│   ├── sentiment_analysis_gpt.ipynb               # Initial GPT-2 experiments
│   ├── Preparing_datasets.ipynb                   # Dataset preparation
│   ├── Preprocessing.ipynb                        # Preprocessing functions
│   ├── Preprocessed_openai_gpt.ipynb             # OpenAI GPT (preprocessed)
│   ├── Preprocessed_gpt2.ipynb                   # GPT-2 (preprocessed)
│   ├── openai_gpt_classifier_IMDB.ipynb          # OpenAI GPT (raw data)
│   ├── openai_gpt2_classifier_IMDB.ipynb         # GPT-2 (raw data)
│   ├── failed models/                             # Models with hardware constraints
│   │   ├── GPTBigCode_classifier_IMDB(1).ipynb
│   │   ├── gpt_nano_classifier_IMDB(1).ipynb
│   │   └── gpt_neox_classifier_IMDB.ipynb
│   └── readme.txt                                 # Persian documentation
├── report.pdf                                     # Project report
├── report.docx                                    # Project report (Word)
├── *.png                                          # Result visualizations (1-8)
└── New Microsoft Excel Worksheet.xlsx             # Results spreadsheet
```

## 🤖 Models

### Successfully Implemented

1. **OpenAI GPT (GPT-1)**
   - Pre-trained GPT model fine-tuned for sentiment classification
   - Implemented with and without preprocessing
   - Used with IMDB and other benchmark datasets

2. **GPT-2**
   - Larger GPT-2 model fine-tuned for binary sentiment classification
   - Tested on CPU first, then optimized for GPU
   - Comparison with preprocessed and raw data

### Model Configurations

- **Sequence Classification**: Binary classification (positive/negative sentiment)
- **Tokenization**: GPT/GPT-2 specific tokenizers from HuggingFace Transformers
- **Training**: Fine-tuned on sentiment datasets using custom training loops

## 📊 Datasets

### Primary Dataset
- **IMDB Movie Reviews**: Large movie review dataset for binary sentiment classification
  - Loaded via TensorFlow Datasets (tfds)
  - 25,000 training reviews
  - 25,000 test reviews

### Additional Datasets (mentioned in code)
- **Yelp Reviews**: Customer reviews dataset
- **SST-2** (Stanford Sentiment Treebank): Possibly used for benchmarking

All datasets are preprocessed and stored in Google Drive for faster access in subsequent runs.

## 🔧 Preprocessing

The preprocessing pipeline includes:

### Text Cleaning Steps

1. **Punctuation Removal**
   ```python
   def remove_punctuation(text):
       punctuation_free = "".join([i for i in text if i not in string.punctuation])
       return punctuation_free
   ```

2. **Lowercase Conversion**
   - All text converted to lowercase for consistency

3. **Stopword Removal**
   - English stopwords removed using NLTK
   - Preserves meaningful words for sentiment analysis

4. **Stemming** (Porter Stemmer)
   - Reduces words to their root form
   - Example: "running" → "run", "punctuation" → "punctuat"

5. **Lemmatization** (WordNet Lemmatizer)
   - Reduces words to their dictionary form
   - More linguistically accurate than stemming
   - Example: "running" → "run", "punctuation" → "punctuation"

### Preprocessing Function

```python
def preprocess_column(df, column_name):
    # Complete preprocessing pipeline
    # Returns DataFrame with 'clean_', 'stemmed_', and 'lemmatized_' columns
```

## 🚀 Installation

### Prerequisites

- Python 3.7+
- CUDA-compatible GPU (recommended)
- Google Colab account (for cloud execution)

### Required Libraries

```bash
pip install transformers[torch]
pip install tensorflow-datasets
pip install pandas numpy
pip install nltk
pip install scikit-learn
pip install matplotlib seaborn
```

### NLTK Data

```python
import nltk
nltk.download('stopwords')
nltk.download('wordnet')
```

## 💻 Usage

### 1. Dataset Preparation

```python
# Run Preparing_datasets.ipynb to:
# - Load benchmark datasets
# - Reduce dataset size if needed
# - Save to Google Drive
```

### 2. Preprocessing (Optional)

```python
# Run Preprocessing.ipynb or use the preprocessing function:
from preprocessing import preprocess_column

df = preprocess_column(data, 'text')
# Creates: clean_text, stemmed_text, lemmatized_text columns
```

### 3. Model Training

#### Option A: With Preprocessing
```python
# Run Preprocessed_openai_gpt.ipynb or Preprocessed_gpt2.ipynb
# Uses lemmatized/stemmed text
```

#### Option B: Without Preprocessing
```python
# Run openai_gpt_classifier_IMDB.ipynb or openai_gpt2_classifier_IMDB.ipynb
# Uses raw text data
```

### 4. Evaluation

Models are evaluated using:
- **Accuracy Score**
- **Precision Score**
- **F1 Score**
- **ROC-AUC Score**
- **Confusion Matrix**
- **ROC Curve**

```python
from sklearn.metrics import accuracy_score, precision_score, f1_score, roc_auc_score, confusion_matrix

# Evaluation code included in notebooks
```

## 📈 Results

Results are visualized in:
- PNG images (1.png through 8.png): Confusion matrices, ROC curves, training curves
- Excel spreadsheet: Comparative metrics
- PDF/DOCX reports: Comprehensive analysis and findings

Performance metrics compare:
- GPT vs GPT-2
- Preprocessed vs Raw data
- Different preprocessing techniques (stemming vs lemmatization)

## ❌ Failed Models

The following models could not be implemented due to hardware constraints in Google Colab:

1. **GPT Nano**: Insufficient RAM
2. **GPT NeoX**: Insufficient GPU memory
3. **GPT BigCode**: Hardware limitations

These are preserved in `codes/failed models/` for reference.

## 📋 Requirements

### Hardware
- **Minimum**: 12GB RAM, 4GB GPU
- **Recommended**: 16GB+ RAM, 12GB+ GPU
- **Cloud**: Google Colab Pro recommended for larger models

### Software
- Python 3.7+
- PyTorch 1.9+
- Transformers 4.0+
- TensorFlow 2.x (for datasets)
- NLTK 3.6+
- scikit-learn 0.24+
- pandas, numpy, matplotlib, seaborn

## 📚 Documentation

Additional documentation available in:
- `codes/readme.txt`: Persian language documentation with detailed file descriptions
- `report.pdf`: Comprehensive project report
- `report.docx`: Editable project report
- `توضیح کد.docx`: Persian code documentation
- `بدون کد.docx`: Persian documentation without code

## 🔬 Methodology

1. **Initial Exploration**: Test GPT-2 on CPU with IMDB dataset
2. **Dataset Preparation**: Reduce and prepare datasets, save to Google Drive
3. **Preprocessing Development**: Create and test preprocessing pipeline
4. **Model Implementation**:
   - Implement OpenAI GPT and GPT-2
   - Test with and without preprocessing
5. **Optimization**: Move from CPU to GPU training
6. **Evaluation**: Comprehensive metrics and visualization
7. **Comparison**: Analyze performance differences

## 🎓 Academic Context

This project appears to be academic research comparing:
- Traditional preprocessing techniques with transformer models
- Different GPT architectures for sentiment analysis
- Computational efficiency vs model performance

## 🙏 Acknowledgments

- HuggingFace Transformers library
- TensorFlow Datasets
- NLTK (Natural Language Toolkit)
- Google Colab for compute resources

## 📝 Notes

- Models are fine-tuned, not trained from scratch
- Preprocessing may not always improve transformer model performance
- GPU acceleration significantly reduces training time
- Some larger models require hardware beyond typical Colab limits

---

**Project Status**: Completed ✅
**Last Updated**: 2024
**Environment**: Google Colab / Jupyter Notebook
