# Competitive Intelligence Tool

A multi-step LLM pipeline that generates structured competitive intel reports from any company's website.

Built as a learning exercise from the [LLM Engineering](https://www.udemy.com/course/llm-engineering-master-ai-and-large-language-models/) course (Week 1, Day 5 pattern).

## What it does

```
Company URL → Scrape → LLM picks relevant links → Scrape those → LLM synthesizes intel report
```

1. Scrapes a competitor's landing page and discovers all links
2. Uses GPT to select the most relevant links (about, products, pricing, careers, blog)
3. Fetches content from each relevant page
4. Synthesizes everything into a structured report with 7 sections
5. Streams the report in the notebook and saves it as a `.md` file

## Report Sections

- Company Overview
- Products & Features
- Pricing
- Target Customers / Market
- Careers & Culture
- Recent News / Blog Highlights
- Strengths & Weaknesses (SWOT-style)

## Setup

1. Clone this repo
2. Create a `.env` file:
   ```
   OPENAI_API_KEY=sk-proj-your-key-here
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open `competitive_intel.ipynb` in Jupyter or VS Code and run all cells

## Usage

Change the competitor name and URL in the last code cell:

```python
COMPETITOR_NAME = "Coursera"
COMPETITOR_URL = "https://www.coursera.org"

report = generate_intel_report(COMPETITOR_NAME, COMPETITOR_URL)
```

Reports are saved to `intel_reports/` as timestamped markdown files.

## Tech Stack

- Python, OpenAI API (gpt-4.1-mini)
- BeautifulSoup for web scraping
- Structured JSON output for link selection
- Streaming for real-time report display
