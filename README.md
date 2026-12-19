# Reddit Sentiment Analyzer

A Streamlit app that fetches posts from any subreddit via the Reddit API and runs dual sentiment analysis (TextBlob + VADER) to surface mood patterns across a community.

## What It Does

1. Fetches the latest posts from a chosen subreddit using PRAW
2. Runs TextBlob and VADER sentiment scoring on each post title
3. Classifies each post as Positive, Negative, or Neutral
4. Displays an interactive pie chart and bar chart of sentiment distribution
5. Exports the full scored dataset as a CSV

## Tech Stack

- **PRAW** — Reddit API wrapper for post retrieval
- **TextBlob + VADER** — dual sentiment scoring (rule-based NLP)
- **Streamlit** — web app framework
- **Pandas** — data processing
- **Plotly** — interactive charts

## Setup

Requires Python 3.10 or newer.

```bash
git clone https://github.com/Vignesh-Hariharan/Real-Time-Sentiment-Analysis.git
cd Real-Time-Sentiment-Analysis

python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in your Reddit API credentials:

```bash
cp .env.example .env
```

```
REDDIT_CLIENT_ID=your_client_id
REDDIT_SECRET=your_client_secret
REDDIT_USER_AGENT=your_app_name/1.0
```

Get credentials at [reddit.com/prefs/apps](https://www.reddit.com/prefs/apps) → create app → script type.

## Run

```bash
streamlit run app.py
```

## Project Structure

```
Real-Time-Sentiment-Analysis/
├── app.py                 # Streamlit UI and main entry point
├── reddit_api.py          # PRAW wrapper for post retrieval
├── sentiment_analysis.py  # TextBlob + VADER scoring
├── data_processing.py     # DataFrame building and classification
├── requirements.txt
└── .env.example
```

## Limitations

- Fetches posts on-demand (not a live stream) — real-time streaming is a planned enhancement
- TextBlob and VADER are rule-based; accuracy on informal Reddit language is limited
- No comment-level analysis (title only)

## Future

- Subreddit trend tracking over time
- Comment-level sentiment
- Advanced NLP models for better accuracy on informal text
