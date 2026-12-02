# 💰 Personal Finance & Monte Carlo Retirement Planner

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)

> **🌐 Live Interactive App:** [https://p4rastoo.github.io/financial_planning_analysis/](https://p4rastoo.github.io/financial_planning_analysis/)

---

## 👋 What I Did (In Simple Terms)

I built a personal finance tracker and retirement simulator that combines live crypto prices, stock/bond ETFs, and long-term forecasting into one interactive web dashboard:

1. **🪙 Tracked Crypto Value:** Pulled live CAD prices for Bitcoin (`1.2 BTC`) and Ethereum (`5.3 ETH`) using a public API.
2. **📈 Checked Stock & Bond Investments:** Retrieved historical market prices for `SPY` (stocks) and `AGG` (bonds) using the Alpaca API.
3. **🏦 Tested Emergency Fund Health:** Combined all savings (`$96,849.26`) to see if they cover a 3-month (`$36,000`) and 10-month (`$120,000`) emergency fund goal.
4. **🎲 Simulated Retirement Growth:** Ran 500 Monte Carlo simulations to forecast how a `60% SPY / 40% AGG` portfolio could grow over **5, 10, and 30 years**.
5. **🚀 Published a Live Web Dashboard:** Turned the analysis into an interactive webpage hosted automatically with GitHub Pages.

---

## 📊 Quick Snapshot of Results

| Category | Details | Result |
| :--- | :--- | :--- |
| 🪙 **Crypto Wallet** | `1.2 BTC` + `5.3 ETH` (CAD) | **$56,302.26** |
| 📈 **ETF Portfolio** | `50 SPY` + `200 AGG` | **$40,547.00** |
| 💵 **Total Savings** | Crypto (`58.1%`) + ETFs (`41.9%`) | **$96,849.26** |
| 🛡️ **Emergency Fund** | 3-Mo Goal (`$36k`) vs. 10-Mo (`$120k`) | ✅ 3-Mo Met / ⚠️ `$23.1k` Short on 10-Mo |
| ⏳ **30-Year Forecast** | 95% Confidence Range (`$20k` start) | **$95,595 – $1,281,072** |
| ⚡ **5- & 10-Year Options** | 95% Confidence Range (`$60k` start) | **$57,091 – $95,196** (5y) / **$62,987 – $129,596** (10y) |

---

## 🗂️ Project Structure

```text
financial_planning_analysis/
├── 📂 .github/
│   └── 📂 workflows/
│       └── ⚙️ static.yml                      # Auto-deploys GitHub Pages on push to main
├── 📂 notebooks/
│   └── 📓 financial_planning_analysis.ipynb   # Unit 5 Python & Monte Carlo simulation notebook
├── 📂 reports/
│   └── 📄 financial_planning_summary.txt      # Plain-text executive summary of results
├── 🌐 index.html                              # Interactive Personal Finance & Monte Carlo web app
└── 📖 README.md                               # Project documentation & live link
