## Zomato Restaurant Clustering & Sentiment Analysis

This project applies **Unsupervised Learning** and **Sentiment Analysis** on Zomato restaurant data to extract insights on dining patterns and customer opinions.  

###  Dataset
- **Zomato Restaurant Data** – Information on restaurants, cuisines, cost per person, and location.  
- **User Reviews Data** – Ratings and textual reviews shared by customers.  

---

###  Project Workflow

1. **Clustering Restaurants**
   - Preprocessed data and applied **Dimensionality Reduction (PCA)**.  
   - Implemented clustering algorithms:  
     - K-Means  
     - Agglomerative Hierarchical Clustering  
     - DBSCAN  
   - Found **6 optimal clusters**.  
   - Evaluated models using **Silhouette Score** (K-Means and Hierarchical performed best).  

2. **Sentiment Analysis of Reviews**
   - Preprocessed text using NLP: punctuation removal, stopword removal, lemmatization, emoji handling, lowercase conversion, and tokenization (**TF-IDF**).  
   - Trained multiple models:  
     - Logistic Regression (Best performance – highest AUC-ROC)  
     - Decision Tree  
     - Random Forest  
     - XGBoost  
     - KNN  
   - Performed hyperparameter tuning; **Logistic Regression** chosen as final model.  

---

###  Key Insights
- Restaurants can be grouped into **6 distinct clusters** based on attributes.  
- **Logistic Regression** outperforms other models for sentiment classification.  
- Framework can help food delivery apps recommend restaurants and understand customer sentiment effectively.  

---
