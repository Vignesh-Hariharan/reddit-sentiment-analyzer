# Reddit Sentiment Analyzer

Started in October 2024 to explore Reddit API ingestion and rule-based NLP in Streamlit; dependencies are kept current.

A Streamlit app that fetches recent posts from any subreddit on demand and scores each title with VADER and TextBlob.

## What It Does

1. Fetches the latest posts from a chosen subreddit using PRAW
2. Runs TextBlob and VADER sentiment scoring on each post title
3. Labels each post Positive, Negative, or Neutral from the VADER score, and reports how often TextBlob agrees
4. Displays an interactive pie chart and bar chart of sentiment distribution
5. Exports the full scored dataset as a CSV

## Tech Stack

- **PRAW** — Reddit API wrapper for post retrieval
- **TextBlob + VADER** — dual sentiment scoring (rule-based NLP)
- **Streamlit** — web app framework
- **Pandas** — data processing
- **Plotly** — interactive charts

## Setup

Requires Python 3.11 or newer.

```bash
git clone https://github.com/Vignesh-Hariharan/reddit-sentiment-analyzer.git
cd reddit-sentiment-analyzer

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
reddit-sentiment-analyzer/
├── app.py                 # Streamlit UI and main entry point
├── reddit_api.py          # PRAW wrapper for post retrieval
├── sentiment_analysis.py  # TextBlob + VADER scoring
├── data_processing.py     # DataFrame building and classification
├── requirements.txt
└── .env.example
```

## Limitations

- Fetches posts on demand; it does not stream
- TextBlob and VADER are rule-based; accuracy on informal Reddit language is limited
- No comment-level analysis (title only)

## Future

- Subreddit trend tracking over time
- Comment-level sentiment
- Advanced NLP models for better accuracy on informal text

## Data and license

Posts are fetched on demand with your own Reddit API credentials and are subject to
[Reddit's Data API Terms](https://www.redditinc.com/policies/data-api-terms). None are stored
in this repository. This project is not affiliated with Reddit.

Code is MIT (see [LICENSE](LICENSE)).
