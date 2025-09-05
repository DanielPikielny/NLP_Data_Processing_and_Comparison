# NLP_Data_Processing_and_Comparison
This repository contains a Jupyter notebook that demonstrates fundamental concepts in Natural Language Processing (NLP) by performing data analysis, text preprocessing, and a comparison of two popular NLP libraries: NLTK and SpaCy.
The notebook uses the SMS Spam Collection Dataset from Kaggle and also includes a web scraping component to analyze text from a Wikipedia page.

How to Run the Notebook

This notebook was developed in Google Colab, and the kagglehub library is used to download the dataset.

Prerequisites

    Google Colab environment.

    An active internet connection to download the dataset and web content.

Dependencies

The following Python libraries are required to run the notebook:

    pandas and numpy: For data manipulation and numerical operations.

    nltk: The Natural Language Toolkit for NLP tasks.

    spacy: Another popular library for advanced NLP.

    requests and BeautifulSoup: For web scraping.

    kagglehub: To download the dataset.

The notebook handles the installation and downloading of necessary packages and resources, such as NLTK corpora and SpaCy models.

Execution

    Open the NLP_ex2.ipynb file in Google Colab.

    Run the cells sequentially.

    The notebook will automatically download the dataset, perform the data processing and analysis, and then scrape and analyze text from a Wikipedia page.

    The final cells will output a statistical comparison of the processed data versions (tokenized, lemmatized, and stemmed) from both NLTK and SpaCy.

Code Overview

The notebook is divided into several logical sections:

    Data Download & Loading: The code downloads the SMS Spam Collection Dataset from Kaggle Hub and loads it into a pandas DataFrame.

    Initial Data Analysis: It calculates and prints basic statistics about the dataset, such as the total number of messages, the count of spam messages, and the average number of words per message.

    NLTK & SpaCy Processing: It demonstrates how to perform tokenization, lemmatization, and stemming using both NLTK and SpaCy.

    Comparative Analysis: The notebook applies all these processing steps to the full dataset and presents a statistical comparison of the different versions, highlighting the impact of each processing method on word frequency and vocabulary size.

    Web Scraping: The final section of the notebook shows how to scrape a Wikipedia page and applies the same NLTK and SpaCy processing pipelines to the extracted text.
