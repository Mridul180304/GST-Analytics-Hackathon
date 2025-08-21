# GST Analytics Hackathon
This project was developed as part of a **GST Analytics Hackathon**, focusing on data preprocessing, feature engineering, and predictive modeling to solve a classification problem. The goal was to build an effective machine learning model to predict a target variable based on the provided dataset.

## 📖 Table of Contents
- [Project Overview](#-project-overview)
- [Data Analysis & Cleaning](#-data-analysis--cleaning)
  - [Training Data](#training-data)
  - [Testing Data](#testing-data)
- [Feature Engineering & Selection](#-feature-engineering--selection)
- [Model Building & Performance](#-model-building--performance)
- [Results & Conclusion](#-results--conclusion)
- [Contact](#-contact)
- [License](#-license)

***

## 🚀 Project Overview
The project involved a series of steps to prepare and model a dataset for a classification task. The primary challenges included handling missing values, transforming skewed data, and selecting the most relevant features to build a robust **Random Forest Classifier**.

***

## 🧹 Data Analysis & Cleaning
The first step was to load and analyze the provided training and testing datasets. A significant portion of this phase involved identifying and handling missing values and outliers in the data.

### Training Data
- **Missing Values**: Missing values were handled using a combination of **forward fill (`ffill`)**, **mean**, and **median imputation**, depending on the specific characteristics of each column.
- **Data Transformation**: The `PowerTransformer` with the **Yeo-Johnson method** was applied to several columns to reduce skewness and normalize the distributions.
- **Outlier Removal**: Outliers were identified and removed using the **Interquartile Range (IQR)** method for columns where it was necessary to ensure a cleaner dataset.

### Testing Data
- A similar data cleaning process was applied to the testing dataset to ensure consistency with the training data. Missing values were imputed and data transformations were applied using the same techniques.

***

## 📊 Feature Engineering & Selection
After cleaning the data, feature engineering and selection were performed to improve the model's performance.

- **Data Merging**: The feature and target datasets were merged for both training and testing sets.
- **Identifier Removal**: The `ID` column was dropped as it's a unique identifier with no predictive power.
- **Target Distribution**: A count plot was created to visualize the distribution of the target variable, revealing the class balance.
- **Feature Selection**: **Mutual Information Gain** was used to identify the most important features. Based on the scores, several columns with low scores were dropped from both the training and testing sets to reduce noise and computational overhead.

***

## 🧠 Model Building & Performance
A **Random Forest Classifier** was chosen for the modeling task due to its effectiveness in handling complex classification problems and its ability to manage high-dimensional data.

- **Model Training**: The model was initialized with specific hyperparameters (`n_estimators=300`, `max_depth=10`, `min_samples_split=4`) and trained on the preprocessed training data.
- **Predictions**: Predictions were made on both the training and testing sets to evaluate the model's performance.
- **Performance Metrics**: The model was evaluated using several key metrics:
    - **Training and Test Accuracy**: The model achieved a **training accuracy** of **0.99** and a **test accuracy** of **0.95**.
    - **Mean Squared Error**: The Mean Squared Error (MSE) was calculated as **0.051**.
    - **Classification Report**: A detailed report providing precision, recall, and f1-score for each class.
    - **Confusion Matrix**: A visual representation of the model's predictions, showing the number of correct and incorrect classifications.
    <img width="533" height="455" alt="image" src="https://github.com/user-attachments/assets/180a3652-99fb-4e30-95f9-f0e680c43dc0" />

    - **AUC-ROC Curve**: The AUC-ROC curve was plotted to assess the model's ability to distinguish between classes. The **Area Under the Curve (AUC)** score was **0.96**, indicating excellent performance.
    <img width="613" height="470" alt="image" src="https://github.com/user-attachments/assets/5304dc63-cc37-483d-9319-e9c58145e5c9" />


***

## ✅ Results & Conclusion
The results demonstrate that the preprocessing and modeling strategy was highly effective. The Random Forest Classifier performed exceptionally well on the test data, as evidenced by the high accuracy and a robust AUC-ROC score of **0.96**. This indicates that the model is well-suited for the classification task and can be used for future predictions with a high degree of confidence.

***


## 📄 License

This project is licensed under the MIT License.

---

## 📧 Contact

For any inquiries or further information, please feel free to connect with me:

- **Name**: [Mridul Krishan Chawla]
- **Email**: mridulchawla20@gmail.com
- **GitHub**: https://github.com/Mridul180304
