# # 🚀 GenAI Onboarding Automation System

## 📌 Overview

This project demonstrates a **GenAI-powered onboarding automation system** designed to assist in onboarding new business clients into a digital platform (e.g., Zap).

The system automatically:

* Extracts data from a business website (multi-page)
* Cleans and processes unstructured content
* Uses AI to generate structured business insights
* Produces ready-to-use onboarding outputs:

  * 🧾 Customer Card (CRM-ready)
  * 📞 Personalized Call Script

---

## 🎯 Motivation

In real-world onboarding processes, gathering and structuring business information is time-consuming and manual.

This system leverages **Generative AI (LLMs)** to:

* Reduce onboarding time
* Improve data quality
* Assist sales and customer success teams

---

## 🧠 System Architecture

```
Input (URL from .env / file)
        ↓
Multi-page Web Scraping (up to 5 pages)
        ↓
Text Cleaning & Normalization
        ↓
AI Processing (LLM - Gemini)
        ↓
Structured Data (JSON)
        ↓
Generated Outputs:
   - Customer Card
   - Call Script
```

---

## ⚙️ Features

### 🔹 1. Flexible Input Sources

* Environment variables (`.env`)
* External file (`urls.txt`)

### 🔹 2. Multi-Page Scraping

* Extracts internal links
* Selects up to 5 relevant pages
* Aggregates content into a single dataset

### 🔹 3. Text Processing

* Removes scripts, styles, and noise
* Normalizes whitespace
* Prepares text for LLM input

### 🔹 4. AI-Based Extraction

Extracts structured business data:

* Business name
* Contact details
* Services & products
* Unique selling points

### 🔹 5. Automated Output Generation

* CRM-ready **Customer Card**
* Personalized **Onboarding Call Script**

---

## 🛠️ Technologies Used

* **Python**
* **Jupyter Notebook**
* `requests` – HTTP requests
* `BeautifulSoup` – HTML parsing
* `re` – text normalization
* `python-dotenv` – environment management
* **Google Gemini API** – LLM processing

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd <repo-name>
```

### 2. Install dependencies

```bash
pip install requests beautifulsoup4 python-dotenv google-generativeai
```

---

## 🔑 Configuration

### Option 1: `.env` file (recommended)

Create a `.env` file in the root directory:

```
BUSINESS_URL=https://example.com
GEMINI_API_KEY=your_api_key_here
```

---

### Option 2: `urls.txt`

Create a file:

```
https://example1.com
https://example2.com
```

The system will automatically use this if `.env` is not provided.

---

## ▶️ How to Run

### Using Jupyter Notebook

1. Open the notebook:

```bash
jupyter notebook
```

2. Run cells step by step:

   * Load configuration
   * Scrape website
   * Extract links
   * Process text
   * Run AI analysis

---

### Expected Flow

```
[INFO] Loading configuration...
[INFO] Using URL: ...
[INFO] Fetching pages...
[INFO] Extracting text...
[INFO] Sending to AI...
```

---

## 🧪 Example Output

### 🧾 Customer Card

```
Business Overview:
A professional air conditioning service provider...

Services:
- Installation
- Repair

USP:
- 24/7 service
- Fast response
```

---

### 📞 Call Script

```
Opening:
Hi, I noticed your business offers AC repair services...

Discovery:
How do customers currently find you online?

Value:
We can help increase your visibility...

Closing:
Would you like us to set up a mini-site?
```

---

## 🚀 Future Improvements

* Smarter link ranking (content-based selection)
* Full crawler with depth control
* Integration with CRM systems (e.g., Salesforce)
* Streamlit UI for user-friendly interaction
* Multilingual support (Hebrew/English)

---

## 💡 Key Design Decisions

* Limited scraping to **5 pages** for efficiency
* Used **LLM for semantic understanding** instead of rule-based parsing
* Designed system to be **modular and scalable**

---

## 🧠 What This Demonstrates

* Practical use of GenAI in real-world workflows
* Ability to transform unstructured data into actionable insights
* Product thinking + engineering implementation

---

## 👨‍💻 Author

Developed as part of a technical assignment for a **GenAI Exploration role**.

---

## 📬 Notes

This project is a prototype intended to demonstrate:

* Technical capability
* System design thinking
* Practical AI integration

---
