# Customer-Feedback-Analysis

Analyze customer reviews from TripAdvisor to identify and rank the most critical issues faced by a company. This project leverages aspect-based sentiment and emotion analysis, dependency parsing, and severity scoring to help businesses focus on the most impactful customer feedback.

## Features

- **Automated Review Collection:** Scrapes customer reviews from TripAdvisor for a specified domain (e.g., airlines).
- **Aspect-Based Sentiment & Emotion Analysis:** Classifies reviews into categories and analyzes sentiment/emotion using IBM Natural Language Understanding.
- **Critical Issue Identification:** Filters out non-granular reviews and ranks issues based on severity and impact.
- **Customizable Domains:** Supports analysis for different domains (e.g., airlines, hotels) and can use existing datasets.

## How It Works

1. **Data Collection:** Reviews are scraped from TripAdvisor or loaded from a local dataset (e.g., `airlines.csv`).
2. **Categorization:** Reviews are classified into relevant categories (buckets).
3. **Sentiment & Emotion Analysis:** Aspect-based analysis is performed to detect negative sentiment and emotions.
4. **Filtering:** Non-granular (vague) reviews are removed using dependency parsing.
5. **Severity Scoring:** Issues are ranked based on a calculated severity score.
6. **Results:** The top-ranked, most critical issues are displayed for management action.

## Getting Started

### Prerequisites

- Python 3.x
- IBM Natural Language Understanding API Key (register at [IBM Cloud](https://cloud.ibm.com/) and create a Natural Language Understanding resource)
- [Chromedriver](https://chromedriver.chromium.org/downloads) (for web scraping)

### Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/yourusername/Customer-Feedback-Analysis.git
    cd Customer-Feedback-Analysis
    ```

2. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

3. Download Chromedriver and update the path in `web_scraping.py`.

4. Enter your IBM NLU API key in `review_categorizer.py`.

### Usage

To analyze reviews for a specific domain and URL:
```bash
python main.py --domain airlines --url https://www.tripadvisor.in/Airline_Review-d8729004-Reviews-Air-India --airline "Air India"
