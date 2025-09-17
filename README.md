## **SPAM Filter**

A simple ML project that classifies SMS messages as **spam** or **ham** (not spam).  
This project demonstrates text preprocessing, feature extraction using **TF-IDF**, and classification with **Naive Bayes**.

# Features
- Load and preprocess SMS Spam Collection dataset  
- Convert text into numerical features using **TF-IDF**  
- Train a **Naive Bayes Classifier** for spam detection  
- Evaluate performance with accuracy, precision, recall, and F1-score  
- Test the model on custom input messages 

# Tech Stack
- **Python 3.x**  
- **Pandas** → data handling  
- **scikit-learn** → TF-IDF vectorization, model training & evaluation  
- **Naive Bayes** → text classification algorithm  

# How It Works
1. **Dataset** → Uses the [SMS Spam Collection dataset](https://archive.ics.uci.edu/dataset/228/sms+spam+collection).  
   - Each line contains a label (`spam` or `ham`) and the message text.  

2. **Preprocessing**  
   - Reads dataset from a tab-separated file  
   - Splits into training and test sets (80/20)

3. **Feature Extraction**  
   - Applies **TF-IDF Vectorization** to convert text into numerical vectors  

4. **Model Training**  
   - Trains a **Multinomial Naive Bayes** classifier  

5. **Evaluation**  
   - Prints **accuracy** and classification metrics  
   - Predicts labels for new messages  
