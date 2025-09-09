# Social Media Communication & Engagement Analysis

Analyze brand communication on **X (Twitter)** using sentiment analysis, paralinguistic features, and regression modeling.

## Vision & Purpose
In the digital age, brands interact with millions of users on platforms like **X (Twitter)**.  
But what **makes a tweet engaging**? Is it the **tone**, the **emotions**, the **paralinguistic cues** (like emojis & ALL CAPS), or the **brand itself**?  

This project aims to **decode brand communication strategies** using **Natural Language Processing (NLP)** and **statistical modeling** to:  
- Understand how **language style** and **emotions** influence audience engagement.  
- Compare engagement across **different brands** to identify best practices.  
- Provide **data-driven insights** for marketers to optimize content strategies.  

The final goal: **turn raw social media data into actionable recommendations** for improving digital communication strategies.

## Objectives
- Sentiment analysis (polarity & subjectivity)
- Paralinguistic cues: emojis, ALL CAPS, punctuation
- Topic classification: informational vs emotional
- Regression for engagement metrics (likes, retweets)

## Data
- 599 tweets from Amazon, UPS, PayPal, Walmart, Dell, Zoom  
- Metrics: likes, retweets, replies, quotes  

## Tools
- Python: TextBlob, Statsmodels, Pandas, Matplotlib

## Results (Highlights)
- **Subjectivity** ↑ → more likes  
- **Polarity** ↑ → fewer likes/retweets  
- **ALL CAPS** ↑ → more engagement  
- **PayPal & Amazon** → highest engagement  

## Structure
```
notebooks/   # CMA2.ipynb analysis notebook
reports/     # Regression summaries
```

## Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/CMA2.ipynb
```
