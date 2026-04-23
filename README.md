# 🎮 Video Game Sales Analysis (1980–2016)

> **Exploratory Data Analysis** on 16,500+ video game records to uncover the market forces, regional dynamics, and commercial patterns that shaped the golden age of gaming.

---

## 📌 Project Overview

This project investigates what drove commercial success in the global video game industry across nearly four decades. Using a dataset of over 16,500 titles spanning 31 platforms, 12 genres, and 578 publishers, the analysis identifies key trends in sales performance, regional preferences, platform dominance, and publisher strategy.

The goal is to move beyond surface-level summaries and answer a specific business question:

> **What actually made video games sell — and what caused the industry to peak and decline?**

---

## 🛠️ Tools & Skills

| Area | Tools |
|---|---|
| Data Manipulation | Python, Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Statistical Analysis | SciPy (skewness, correlation) |
| Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

**Key DA skills demonstrated:** data cleaning, exploratory data analysis, distribution analysis, correlation analysis, time-series trend analysis, regional segmentation, Pareto/concentration analysis, and business-driven storytelling.

---

## 📂 Dataset

- **Source:** [Video Game Sales — Kaggle](https://www.kaggle.com/datasets/gregorut/videogamesales)
- **Records:** ~16,500 games
- **Coverage:** 1980–2016 (post-2016 excluded due to data incompleteness)

| Column | Description |
|---|---|
| Name | Game title |
| Platform | Console / platform of release |
| Year | Release year |
| Genre | Game genre |
| Publisher | Publishing company |
| NA_Sales | North America sales (millions) |
| EU_Sales | Europe sales (millions) |
| JP_Sales | Japan sales (millions) |
| Other_Sales | Rest of world sales (millions) |
| Global_Sales | Total worldwide sales (millions) |

---

## 🔍 Analysis Structure

The notebook is organised into 7 analytical sections, each paired with visualisations and business-level insight commentary:

1. **Global Market Overview** — Regional revenue breakdown and market share distribution
2. **The Golden Era** — Annual sales and release trends; identifying the peak and its cause
3. **Genre Analysis** — Production volume vs. sales performance; regional genre heatmap
4. **Platform Wars** — Historical platform dominance and console generation lifecycle
5. **Publisher Landscape** — Top publishers by total sales; classic vs. modern era comparison
6. **The Blockbuster Economy** — Sales distribution, top 20 all-time games, and Pareto concentration curve
7. **Regional Preferences & Correlations** — Cross-regional correlation matrix and genre preference divergence

---

## 💡 Key Insights

**1. "The North American Empire"**
North America accounts for ~49% of all global video game sales — nearly equal to Europe, Japan, and the rest of the world combined. NA performance is the single strongest predictor of global commercial success.

![Regional Market Share](charts/01_regional_market_share.png)

---

**2. "The Quantity Trap"**
The industry peaked in 2008 (~679M copies sold). After 2009, annual release counts *increased* while total sales *declined* — a clear market saturation effect. More games did not equal more revenue.

![Sales vs Releases Over Time](charts/02_sales_vs_releases.png)

---

**3. "The Action Throne"**
Action is the #1 genre in both production volume and total sales across all major markets — except Japan, which uniquely prefers Role-Playing Games (RPGs). 11 out of 12 genres are led by North American sales.

![Genre Region Heatmap](charts/03_genre_region_heatmap.png)

![Top Genres by Region](charts/06_top_genres_by_region.png)

---

**4. "The Blockbuster Economy"**
Game sales follow a power-law distribution. The top 20% of titles generate the vast majority of all revenue. A single game — Wii Sports (~82M copies) — accounts for over 1% of total dataset sales on its own.

![Blockbuster Pareto Curve](charts/04_blockbuster_pareto.png)

---

**5. "The Japan Divergence"**
Japan's sales correlate weakly with North America (~0.40–0.50), the lowest of any regional pair. Japan operates as a culturally distinct market — RPG-dominant, with strong Nintendo franchise loyalty and limited appetite for Western shooters and sports titles.

![Regional Correlation Matrix](charts/05_regional_correlation.png)

## 🚀 Getting Started

**1. Clone the repository**
```bash
git clone https://github.com/locnguyenphu107/video_game_sales_analysis.git
cd video-game-sales-analysis
```

**2. Set up the virtual environment**
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**3. Download the dataset**

Download `vgsales.csv` from [Kaggle](https://www.kaggle.com/datasets/gregorut/videogamesales) and update the `DATA_PATH` variable in the first code cell of the notebook.

**4. Launch the notebook**
```bash
jupyter notebook vgsales_analysis.ipynb
```

---

## 📁 Project Structure

```
video_game_sales/
├── vgsales_analysis.ipynb   # Main analysis notebook
├── generate_charts.py       # Script to regenerate chart PNGs
├── charts/                  # Chart images embedded in README
│   ├── 01_regional_market_share.png
│   ├── 02_sales_vs_releases.png
│   ├── 03_genre_region_heatmap.png
│   ├── 04_blockbuster_pareto.png
│   ├── 05_regional_correlation.png
│   └── 06_top_genres_by_region.png
├── requirements.txt         # Python dependencies
└── README.md
```

---

## 👤 About

This project is part of my data analytics portfolio. I'm actively looking for Data Analyst roles where I can apply Python, SQL, and data storytelling to drive business decisions.

📫 Connect with me on [LinkedIn](https://www.linkedin.com/in/locnguyenphu107/)
