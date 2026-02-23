# Mental Health Business Knowledge Tracker

A personal knowledge base for tracking the mental health business landscape — companies, news, market trends, and key people.

## Files

| File | What it tracks |
|------|---------------|
| `companies.csv` | Companies & startups (category, business model, funding, stage) |
| `news.csv` | News articles (title, source, category, key takeaways) |
| `trends.csv` | Market trends & data points (market size, regulation, tech shifts) |
| `people.csv` | Key people (founders, investors, executives, researchers) |

## Workflow

1. Paste an article (text or URL) into a Claude Code chat
2. Claude extracts structured data and appends rows to the relevant CSV(s)
3. One article may populate multiple trackers (e.g., a funding article adds to news + companies + people)

## CSV conventions

- Dates use `YYYY-MM-DD` format
- `date_added` is when the entry was added to the tracker
- Fields containing commas are wrapped in double quotes
- `key_takeaways` is a brief summary, not the full article
