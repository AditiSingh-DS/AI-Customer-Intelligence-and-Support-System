# AI-Powered Customer Intelligence & Support System Using Generative AI

## Project Overview

An end-to-end AI-powered customer intelligence and support system that integrates Machine Learning, Natural Language Processing (NLP), Generative AI and Retrieval-Augmented Generation (RAG) to analyze customer feedback and generate personalized, policy-grounded customer support responses.

## Business Objectives

- Understand customer sentiment.
- Identify major customer complaints.
- Extract actionable insights from customer reviews.
- Retrieve relevant company policies using semantic search.
- Generate personalized customer support drafts.
- Reduce manual customer feedback analysis.

## Dataset

- Dataset: Amazon Fine Food Reviews
- Total Records: 568,454
- Source: [Kaggle Dataset](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews)

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Natural Language Processing
- TF-IDF Vectorization
- Logistic Regression
- Google Gemini API
- Sentence Transformers
- FAISS
- Retrieval-Augmented Generation (RAG)
- Google Colab

## Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis
4. Feature Engineering
5. NLP Text Preprocessing
6. Sentiment Classification
7. Complaint Classification
8. Generative AI Response Generation
9. RAG Knowledge Base Development
10. Semantic Policy Retrieval
11. End-to-End System Integration
12. System Evaluation

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| Majority Class Baseline | 77.95% |
| Logistic Regression Accuracy | 82.49% |
| Macro F1-Score | 0.6795 |
| Accuracy Improvement | 4.54 percentage points |

## Key Features

- Multiclass sentiment classification (Positive, Neutral and Negative).
- Rule-based multi-label complaint classification.
- Automated customer support draft generation using Gemini.
- Semantic policy retrieval using Sentence Transformers and FAISS.
- Policy-grounded response generation using RAG.
- Comparison of Generative AI responses with and without RAG.
- Integrated customer intelligence and support pipeline.

## System Architecture

Customer Review
↓
Text Preprocessing
↓
Sentiment Prediction
↓
Complaint Classification
↓
Semantic Policy Retrieval (FAISS)
↓
Retrieved Policy Context + Gemini LLM
↓
Personalized Customer Support Draft

## Complaint Categories

- Product Quality
- Taste and Flavor
- Packaging Issues
- Pricing Issues
- Delivery Issues
- Health and Safety
- Other

## Key Findings

- Logistic Regression outperformed the majority-class baseline.
- Positive sentiment achieved the strongest classification performance.
- Neutral sentiment remains challenging to classify.
- Rule-based complaint classification provides interpretability but has limited keyword coverage.
- RAG provides more specific and policy-grounded customer support responses.

## How to Run

1. Download the dataset from Kaggle.
2. Open the project notebook in Google Colab.
3. Install the required Python libraries.
4. Configure the dataset path.
5. Add your Gemini API key to Colab Secrets as GEMINI_API_KEY.
6. Execute the notebook cells sequentially.

## Project Limitations

- Sentiment labels are derived from customer ratings.
- Keyword-based classification may miss implicit complaints.
- The company policy knowledge base is simulated.
- Semantic retrieval may miss relevant policies.
- AI-generated responses require human verification.
- The system is a notebook-based prototype.

## Future Scope

- Supervised complaint classification.
- Expanded company policy knowledge base.
- Improved semantic retrieval.
- Large-scale system evaluation.
- Interactive application deployment.

## Author

**Aditi Singh**

M.Sc. Mathematics | University of Delhi

Executive PG Certification in Data Science & Artificial Intelligence | IIT Roorkee
