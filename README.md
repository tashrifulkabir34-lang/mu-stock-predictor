# 📈 Micron Technology (MU) — Stock Prediction Model

> An interactive, data-driven stock prediction model built exclusively for **Micron Technology, Inc. (NASDAQ: MU)** — one of the most undervalued AI-era stocks in 2026.

---

## 🖥️ Live Demo

👉 **[View the Model](https://Tasriful_Kabir.github.io/mu-stock-predictor/)**

---

## 📸 Preview

![MU Stock Prediction Model Preview](docs/preview.png)

---

## 🧠 Why Micron Technology?

Micron was selected after a comprehensive analysis of undervalued stocks with asymmetric upside potential:

| Factor | Detail |
|---|---|
| **Forward P/E** | ~12× vs Nvidia's 24× and AMD's 35× |
| **Q2 FY2026 Revenue** | $23.9B — up +196% year-over-year |
| **EPS Beat** | $12.20 vs $8.60 est. — beat by 42% |
| **Analyst Consensus** | Strong Buy from 25/25 analysts |
| **Avg Price Target** | $530 (avg of 50 analysts) |
| **AI Tailwind** | Sole US maker of HBM — structural shortage through 2030 |

---

## ⚙️ How the Model Works

The prediction engine uses **six adjustable inputs** to calculate a forward price target:

```
Price = EPS × P/E Multiple × AI Demand Multiplier × Sentiment Multiplier × Revenue Boost Factor
```

### Inputs
| Input | Range | Default |
|---|---|---|
| Revenue Growth Rate (FY2026E) | 40% – 120% | 65% |
| Target P/E Multiple | 10× – 35× | 18× |
| EPS Estimate (FY2026) | $20 – $60 | $42 |
| AI Memory Demand Multiplier | 0.8× – 2.0× | 1.3× |
| Time Horizon | 1 – 4 years | 2 years |
| Market Sentiment (Bear/Bull) | 0 – 10 | 7 |

### Tabs
- **Prediction Model** — Interactive sliders, live price projection chart, and qualitative factor ratings
- **Financials** — FY2024–FY2027E revenue, gross margin, EPS, and cash flow table + dual-axis chart
- **Scenarios** — Bull / Base / Bear case breakdown with price targets

---

## 🛠️ Tech Stack

- **HTML5** — single-file, no build step required
- **Chart.js 4.4.1** — interactive charts (CDN)
- **Vanilla JavaScript** — all prediction logic
- **Google Fonts** — Geist + DM Mono + Instrument Serif
- **Responsive CSS** — works on desktop and mobile

---

## 🚀 Getting Started

### Option 1 — Open locally
```bash
git clone https://github.com/Tasriful_Kabir/mu-stock-predictor.git
cd mu-stock-predictor
open index.html   # macOS
# or just double-click index.html on Windows/Linux
```

### Option 2 — GitHub Pages (recommended)
1. Fork this repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, root `/`
4. Your model will be live at `https://Tasriful_Kabir.github.io/mu-stock-predictor/`

---

## 📊 Data Sources

- [Micron Technology Investor Relations](https://investors.micron.com)
- [Yahoo Finance — MU](https://finance.yahoo.com/quote/MU)
- Wall Street analyst consensus estimates (March 2026)
- Q2 FY2026 Earnings Release (March 18, 2026)

---

## 📁 Repository Structure

```
mu-stock-predictor/
├── index.html          # Main application (self-contained)
├── README.md           # This file
├── LICENSE             # MIT License
└── docs/
    └── preview.png     # Screenshot for README
```

---

## ⚠️ Disclaimer

> **This model is designed exclusively for Micron Technology (NASDAQ: MU) and cannot be applied to other stocks.**

This tool is for **educational and research purposes only**. It does not constitute financial advice, investment advice, a solicitation, or a recommendation to buy or sell any security.

Stock prediction is inherently uncertain. The model's outputs are hypothetical projections based on publicly available data and analyst estimates. Past performance is not indicative of future results.

Always consult a licensed financial advisor before making investment decisions.

---

## 📄 License

MIT License — see [LICENSE](./LICENSE) for details.

---

## 👤 Author

Built by [@Tasriful_Kabir](https://github.com/Tasriful_Kabir) · March 2026

*Data sourced from Yahoo Finance, Micron IR, and Wall Street consensus estimates.*
