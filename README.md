# Sentix Fundamental Core (SFC)

Sentix Fundamental Core is a quantitative equity research platform designed to automate and scale stock valuation. 

Instead of building manual, static valuation models in Excel, this platform couples a highly secure database infrastructure with an interactive mathematical terminal. The architecture is split into two microservices that talk to each other over a local network, mimicking the data-handling setups used by real-world financial institutions.

---

## 🛠️ System Architecture & Data Flow

The project is split into two independent nodes to ensure clean separation of concerns:

### 1. The Core Data Vault (Java 17 / Spring Boot / MySQL)
This acts as the secure backend database engine. It handles messy financial data scraped from the web, cleans it, and locks it into permanent storage.
* **Why Java?** Python is fast for math but dangerous for database consistency because it is loosely typed. Java provides strict type safety, ensuring billion-dollar corporate financials are validated and stored with precise decimal formatting before hitting the MySQL database.
* **Clean Data Layering:** Built using an enterprise package structure that strictly separates Data Transfer Objects (DTOs), Entities, and JPA Repositories to prevent data corruption.

### 2. The Analytical Terminal (Python 3 / NumPy)
This is the interactive command line interface where the financial engineering happens. 
* **Fuzzy NLP Resolution:** The terminal allows the user to type common names (e.g., "goldman" or "citi") instead of rigid tickers, automatically resolving them to primary global listings.
* **Dynamic Macro Risk Modeling:** Runs statistical regressions against historical 10-year Treasury yields and S&P 500 movements to calculate a live, asset-specific Weighted Average Cost of Capital (WACC).

---

## 📈 Valuation Engines

Once an asset is locked, an algorithmic router automatically detects the sector and switches the mathematical model:

### 🚀 Standard Companies (Tech, Retail, Energy) → Stochastic DCF
For normal businesses, the engine runs a **10,000-iteration Monte Carlo simulation**. Instead of guessing a single, static growth rate, it simulates thousands of random variations to give you a realistic probability distribution of the stock's intrinsic value across Bull, Base, and Bear scenarios.

### 🏦 Financial Institutions (Banks & REITs) → Relative Comps Fallback
Traditional cash flow models fail on banks because debt functions as raw material, not a leverage tool. The engine automatically detects this condition, bypasses the DCF, and routes the user to a Relative Valuation matrix—calculating sector-median Price-to-Earnings (P/E) and Price-to-Book (P/B) ratios across chosen peers to find the stock's true market spread.

---

## 💻 Tech Stack
* **Backend Vault:** Java 17, Spring Boot, Maven, Spring Data JPA, Hibernate
* **Database:** MySQL
* **Math Terminal:** Python 3, NumPy, Pandas, yfinance, requests

---

## 🚀 How to Run It

1. Start your local MySQL instance.
2. Spin up the Java Spring Boot backend server (`port 8080`).
3. Open your terminal, navigate to the Python directory, and run the analytical engine:
```bash
python scripts/sentix_terminal.py
