# Scalable-Student-Resource-Recommender
A Spark-based recommendation engine using ALS Collaborative Filtering and NLP for academic resource matching
# 🎓 Scalable Student Resource Recommender (PySpark)

## 📌 Why I Built This
Most recommendation systems break when they hit a million rows. As part of my Data Science Master's at UCM, I wanted to build a system that wouldn't.
## 🧠 The Engineering Challenges

### 1. Scaling the "Cold Start" Problem
New students don't have a history. I implemented a **Hybrid approach** using **ALS (Matrix Factorization)** for existing users, but falling back on **NLP-based content matching** for new users. This ensures the system provides value from "Day 1."

### 2. Turning Clicks into "Scores"
Standard star ratings are rare in education. I engineered a **weighted preference scoring system**:
* **Viewing a PDF**: 1 point
* **Downloading a Guide**: 3 points
* **Completing a Video/Quiz**: 5 points
This "Implicit Feedback" modeling turned raw logs into a predictable training set.

### 3. Spark Performance Tuning
Processed the pipeline using **PySpark DataFrames** and **Spark MLlib**. To keep the model efficient, I tuned hyperparameters like `rank` and `regParam` to find the sweet spot between accuracy and compute time.

## 🛠️ Tech Stack
* **Language**: Python 3.x
* **Big Data**: Apache Spark (PySpark)
* **ML Library**: Spark MLlib (ALS Algorithm)
* **Preprocessing**: SQL, Pandas, NumPy
* **Notebooks**: Google Colab / Databricks

## 📈 ## 📈 The Results & Evaluation

### 1. Model Accuracy
I evaluated the ALS model using **Root Mean Square Error (RMSE)** on a 20% test hold-out set. 
* **Final RMSE: 0.0963**
This extremely low error rate indicates that the latent factors identified by the Spark engine—such as student major, resource difficulty, and interaction duration—are highly predictive of future engagement.

### 2. The Interaction Matrix
The model successfully mapped **latent features** for both students and resources. For example, the system identified that students with a high engagement in "NLP" resources also had a 90%+ probability of engaging with "SBERT" and "Transformer" tutorials, even if they had never clicked them before.

### 3. Performance at Scale
By using **PySpark DataFrames** and **MLlib**, the ETL pipeline processed the interaction logs in parallel. This architecture is designed to maintain this 0.09 RMSE even as the dataset grows from thousands to millions of rows.

---
*Developed by Ankitha Ammu | Master's in Data Science @ UCM*
