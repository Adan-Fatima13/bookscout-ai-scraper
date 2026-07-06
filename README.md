# 📚 BookScout – Book Scraping & AI-Powered Dashboard

## 📖 Project Overview

BookScout is a data analysis and visualization project that combines **web scraping**, **AI-powered data enrichment**, and an **interactive Streamlit dashboard**.

The project scrapes book information from the **Books to Scrape** website, enriches each book with AI-generated insights using **Google Gemini**, stores the processed data in a CSV file, and presents it through an interactive dashboard built with **Streamlit**.

The dashboard allows users to search, filter, analyze, and download book data in an intuitive interface.

---
## Interface Snapshots:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/296b6b08-14ec-405b-8e6f-e450e623ae44" />
<img width="1920" height="2050" alt="Screenshot 2026-07-06 205925" src="https://github.com/user-attachments/assets/747209e3-5bc5-49a3-b04b-70fe44f05bc6" />


---
## 🚀 Features

### 📥 Web Scraping
- Scraped all books from the Books to Scrape website.
- Extracted:
  - Book Title
  - Price
  - Rating
  - Availability
  - Product Description
  - Product Page Link

---

### 🤖 AI Data Enrichment (Google Gemini)

Each book description was sent to the Gemini API to generate:

- AI Summary
- Genre
- Target Reader
- Reading Difficulty
  - Beginner
  - Intermediate
  - Advanced

The enriched data was then merged with the scraped dataset and stored in:

```
books_with_ai.csv
```

---

### 📊 Interactive Streamlit Dashboard

The dashboard includes:

#### 🔍 Smart Search
- Search by title
- Search by description
- Search by genre
- Partial keyword matching
- Fuzzy matching (typo tolerant)
- Relevance-based ranking

#### 🎛 Filters
- Genre
- Rating Range
- Price Range
- Sorting by:
  - Relevance
  - Highest Rating
  - Lowest Price
  - Highest Price

#### 📈 Analytics
- Ratings Distribution
- Genre Distribution
- Reader Difficulty Distribution
- Average Price by Genre

#### 📚 Book Explorer
Each book card displays:

- Title
- Price
- Rating
- Genre
- Difficulty
- Target Reader
- AI Summary
- Full Description
- Product Page Link

#### 📋 Data Table
- View complete dataset
- Download filtered results as CSV
- Download displayed table

---

# 🛠 Tech Stack

- Python
- BeautifulSoup
- Requests
- Pandas
- Google Gemini API
- Streamlit
- Plotly

# 🤖 AI Enrichment Process

Instead of sending every book individually to Gemini, books were processed in **batches**.

Each batch generated:

- Summary
- Genre
- Target Reader
- Difficulty

The AI output was validated using a predefined JSON schema to ensure structured and consistent responses.

---

# 💡 Challenges Faced

## 1. Google Gemini API Quota Limits

The biggest challenge was the **free-tier request quota** of the Gemini API.

Since hundreds of books needed AI enrichment, sending one request per book quickly exhausted the daily request limit.

### Solution

- Processed books in batches instead of individual requests.
- Increased batch size to reduce the total number of API calls.
- Added delays between requests to reduce the chance of temporary failures.
- Implemented automatic retry logic for transient errors.
- Detected daily quota exhaustion and stopped execution gracefully instead of crashing.

---

## 2. Resume After Interruption

If the script stopped because of:

- API quota limits
- Internet issues
- Runtime interruption

reprocessing all books would waste time and API requests.

### Solution

Implemented a **progress-saving mechanism**.

After each successful batch:

- Progress is saved in:

```
books_progress.csv
```

When the script is run again, it automatically resumes from the last processed book instead of starting from the beginning.

---

## 3. JSON Formatting Issues

Occasionally, AI responses could be inconsistent or malformed.

### Solution

Used Gemini's **JSON response schema** to enforce structured output, ensuring every response contained:

- Summary
- Genre
- Target Reader
- Difficulty

This minimized parsing errors and improved data consistency.

---

## 4. Handling Temporary API Errors

Occasional temporary errors (such as server-side issues) interrupted requests.

### Solution

Implemented automatic retry logic with configurable wait times before retrying failed requests.

---

## 5. Improving User Search Experience

A simple exact-match search was not sufficient.

### Solution

Implemented:

- Partial keyword matching
- Fuzzy matching using `difflib`
- Relevance scoring
- Ranked search results

This allows users to find books even when queries contain spelling mistakes or incomplete titles.

---

# 📈 Future Improvements

- User authentication
- Book recommendation system
- Advanced filtering options
- Personalized reading recommendations
- Deployment on Streamlit Community Cloud
- Integration with a database instead of CSV storage
- AI-powered semantic search using embeddings

---

# 📷 Dashboard Features

- Interactive metrics
- Search & Discover tab
- Analytics dashboard
- Downloadable datasets
- Responsive Streamlit interface

---

# 📄 Dataset Fields

The final dataset contains:

- Title
- Price
- Rating
- Availability
- Description
- Product Link
- AI Summary
- Genre
- Target Reader
- Difficulty

---

# 👨‍💻 Author

**Adan Fatima**

Computer Science Student

---
