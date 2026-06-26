# Real Estate Web Scrapers

Make.com automations that scrape real-time listings from real estate websites and organise them into a detailed Google Sheet — no more copying and pasting listings one by one.

## The Problem

Manually entering property listings into a spreadsheet is tedious and slow. Whether you're searching for a property, qualifying sales leads, or doing market analysis, the first step is always the same: get the data out of the website and into something usable.

## What It Does

- Scrapes property listings from real estate websites in real time
- Uses regex to extract key details (bedrooms, bathrooms, price, location)
- Outputs everything into a clean, structured Google Sheet
- Triggered manually with any new search URL

## How It Works

```
Paste a search link → Trigger scenario
        ↓
HTTP requests scrape the listings page
        ↓
Regex extracts key property details
        ↓
All listings land in a Google Sheet
```

## Use Cases

- **Property search** — quickly compare listings without tab-hopping
- **Market analysis** — pull bulk data for pricing trends or area comparisons
- **Sales leads** — identify qualifying properties or contacts at scale

## Setup

1. Import the Make.com blueprint into your workspace
2. Connect your Google Sheets account
3. Add any required API keys
4. Paste a search URL into the trigger module and run

## Built With

- **Make.com** — automation and HTTP requests
- **Regex** — pattern matching for data extraction
- **Google Sheets** — structured output

## About

Built solo as a practical tool for pulling real estate data without writing code from scratch. One of several scraping automations in my toolkit.

---
