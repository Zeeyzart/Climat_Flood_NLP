# Climat_Flood_NLP
NLP analysis of flood impact related literature

# Climate Impact NLP Project
This project explores the use of natural language processing (NLP) and machine learning techniques to identify and classify flood-related information from climate literature.

# Introduction
Climate impact information are often embedded in unstructured text such as scientific articles and reports. Extracting this information systematically is important to understanding the impacts of climate extremes such as floods. This project demonstrates a prototype workflow for analysing such textual data.

# Methodology
The workflow includes:
Text preprocessing and feature extraction using TF-IDF vectorization
Supervised classification using Logistic Regression
Train-test split for model validation
Performance evaluation using accuracy, classification report, and confusion matrix

# Tools and Libraries
Python
Pandas, NumPy
Scikit-learn
Matplotlib, Seaborn

# Results
The model achieved an accuracy of approximately 0.66 on the test dataset, given the small dataset size of 29 samples.
The model was able to identify flood-related statements, although some misclassification occurred. This is evient in the confusion matrix.

# Limitations
Small dataset size
Limited class diversity
Basic model (Logistic Regression)

# Future Work
I will increase dataset with more climate-related texts
Plann to apply more advanced NLP models like transformer-based models using Hugging Face library

# Author
Azeezat Taiwo
