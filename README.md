# Amazon Reviews Text Processing Pipeline

## Overview
This project implements a text processing pipeline for analyzing real-world user-generated text data, specifically Amazon product reviews. It demonstrates data collection via web scraping, text preprocessing, and feature extraction techniques including One-Hot Encoding, Bag of Words (BoW), and TF-IDF (Term Frequency-Inverse Document Frequency). The pipeline prepares textual data for machine learning models, with a focus on sentiment analysis applications.

## Features
- **Data Collection**: Automated scraping of Amazon product reviews using Selenium and BeautifulSoup
- **Text Preprocessing**: Lowercasing, tokenization, punctuation removal, stopword filtering, and lemmatization
- **Feature Extraction**: Implementation of One-Hot Encoding, Bag of Words, and TF-IDF vectorization
- **Analysis**: Exploratory data analysis and visualization of text features
- **Modular Code**: Separate scripts for scraping and analysis

## Dataset
- Source: Amazon product reviews (minimum 100 reviews collected)
- Format: CSV with columns including `review_text`
- Files: `amazon_reviews_v2.csv` (raw data), `preprocessed_reviews.csv` (cleaned data)

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Hmnt-dhngra/Processing_amazon_reviews.git
   cd amazon-reviews-text-processing
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

   Or using uv (if available):
   ```bash
   uv pip install -r requirements.txt
   ```

## Usage
1. **Data Collection**:
   Run the scraper to collect reviews:
   ```bash
   python amazon_scraper_run_v2.py
   ```
   This will generate `amazon_reviews_v2.csv`.

2. **Analysis and Processing**:
   Open and run the Jupyter notebook:
   ```bash
   jupyter notebook amazon_reviews_encoding&sentiment_analysis.ipynb
   ```
   The notebook includes:
   - Data loading and exploration
   - Text preprocessing steps
   - Implementation of encoding techniques
   - Visualization of results

3. **Main Script**:
   For a quick run, execute:
   ```bash
   python main.py
   ```

## Dependencies
- beautifulsoup4: HTML parsing
- selenium: Web scraping automation
- webdriver-manager: Browser driver management
- nltk: Natural language processing
- scikit-learn: Machine learning and text vectorization
- numpy: Numerical computations
- pandas: Data manipulation
- ipykernel: Jupyter notebook support

## Results and Findings
- Successfully collected and preprocessed Amazon review data
- Implemented and compared different text encoding methods
- Generated feature matrices for ML model input
- Visualized word frequencies and TF-IDF scores
- Demonstrated text preprocessing impact on feature quality

## Project Structure
```
├── amazon_reviews_encoding&sentiment_analysis.ipynb  # Main analysis notebook
├── amazon_scraper_run_v2.py                         # Web scraping script
├── main.py                                          # Entry point script
├── amazon_reviews_v2.csv                            # Raw scraped data
├── preprocessed_reviews.csv                         # Processed data
├── requirements.txt                                 # Python dependencies
├── pyproject.toml                                   # Project configuration
├── .gitignore                                       # Git ignore rules
└── README.md                                        # This file
```


## Acknowledgments
- Built as part of a Full stack AI course assignment
- Utilizes open-source libraries for web scraping and NLP