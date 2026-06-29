# 📚 BookScout - Web Scraping + AI Enrichment Project

BookScout is a beginner-friendly Python project that demonstrates the complete workflow of web scraping, data cleaning, data storage, and AI-powered data enrichment. The project collects book information from the practice website **Books To Scrape**, processes the data, saves it into a CSV file, and optionally generates AI insights for each book.

This project was developed to practice Python web scraping, data processing, error handling, and API integration skills.

---

## 🚀 Features

- Scrapes book information from the Books To Scrape website
- Extracts:
  - Book title
  - Price
  - Availability status
  - Rating
  - Product page URL
  - Category (optional)
  - Book description (optional)
- Cleans and formats scraped data
- Saves data into CSV format
- Implements basic error handling
- Uses AI to generate additional insights:
  - One-line summary
  - Likely genre
  - Target reader
  - Difficulty level

---

## 🛠 Technologies Used

- Python 3
- Requests
- BeautifulSoup4
- Pandas
- OpenAI API (optional)
- CSV

---

## 📁 Project Structure

```text
bookscout-ai-scraper/
│
├── scraper.py
├── ai_enrichment.py
├── utils.py
├── requirements.txt
├── books.csv
├── sample_output.csv
├── README.md
├── screenshots/
│   ├── terminal_output.png
│   └── csv_output.png
└── LICENSE
```

---

## 📊 Data Collected

The scraper extracts the following information:

| Field | Description |
|-------|-------------|
| Title | Name of the book |
| Price | Price of the book |
| Availability | Stock availability |
| Rating | Book rating converted into numeric form |
| Product Link | URL to the product page |
| Category | Book category (optional) |
| Description | Book description (optional) |

---

## 🤖 AI Enrichment Features

After scraping the data, AI can be used to generate additional information for each book, including:

- Short summary
- Suggested genre
- Recommended reader type
- Difficulty level:
  - Beginner
  - Intermediate
  - Advanced

### Example

| Title | AI Summary | Target Reader | Difficulty |
|-------|------------|--------------|------------|
| A Light in the Attic | Humorous poetry collection for young readers | Poetry lovers | Beginner |

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/bookscout-ai-scraper.git
```

Navigate to the project folder:

```bash
cd bookscout-ai-scraper
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Run the scraper:

```bash
python scraper.py
```

Run AI enrichment:

```bash
python ai_enrichment.py
```

---

## 📈 Project Workflow

### Step 1: Inspect Website Structure

- Analyze the HTML structure of the website.
- Identify elements containing book data.

### Step 2: Scrape Data

- Extract book information from the website.
- Start with a single page and expand gradually.

### Step 3: Clean Data

- Remove extra spaces.
- Standardize prices.
- Convert ratings into numeric values.

### Step 4: Save Data

- Export cleaned data to CSV format.

### Step 5: Generate AI Insights

- Use AI to enrich the scraped data with summaries and recommendations.

---

## 🛡 Error Handling

The project includes basic error handling to:

- Handle missing fields
- Prevent crashes during scraping
- Skip invalid records
- Provide default values when necessary

---

## 📷 Screenshots

The repository includes screenshots demonstrating:

- Successful scraper execution
- Generated CSV output
- AI-enriched results

---

## 📄 Sample Output

The repository contains a sample CSV file with at least 20 scraped books and AI-generated insights.

Example columns:

```text
title
price
availability
rating
product_link
category
description
ai_summary
target_reader
difficulty
```

---

## 💡 Challenges Faced

During this project, the following challenges were encountered:

- Understanding website HTML structure
- Extracting nested data elements
- Cleaning inconsistent data
- Handling missing values
- Integrating AI-generated insights
- Organizing project files properly

---

## 📚 What I Learned

This project helped me gain practical experience with:

- Web scraping using BeautifulSoup
- HTTP requests using Requests
- HTML inspection and parsing
- Data cleaning techniques
- CSV file handling
- Error handling
- API integration
- AI-powered data enrichment
- Project organization and documentation

---

## 🔮 Future Improvements

Potential improvements include:

- Scraping all pages of the website
- Adding SQLite database support
- Building a Streamlit dashboard
- Adding progress logging
- Implementing command-line arguments
- Supporting export to JSON format

---

## ⚠️ Disclaimer

This project uses the educational practice website:

https://books.toscrape.com/

The project is intended for learning purposes only and follows responsible web scraping practices.

---

