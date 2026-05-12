# 🏏 IPL Data Analysis — Sports Analytics Project

> A comprehensive exploratory data analysis of Indian Premier League (IPL) matches and player statistics from 2008 to 2020, uncovering team performance trends, top player rankings, and match insights through rich visualizations.

---

## 📌 Project Overview

This project performs in-depth analysis on IPL cricket data using Python. It covers everything from team win rates and title counts to individual batting and bowling performances, over-by-over trends, and fielding contributions — all visualized using Matplotlib and Seaborn.

Built as part of the **SyntecxHub Internship — Project 2: IPL / Sports Data Analysis**.

---

## 📁 Repository Structure

```
IPL-Data-Analysis/
│
├── _IPL_Project.ipynb       # Main Jupyter Notebook with full analysis
├── deliveries.csv           # Ball-by-ball delivery data (260,920 records)
├── matches.csv              # Match-level data (1,095 matches)
└── README.md
```

---

## 📊 Dataset Description

### `matches.csv` — 1,095 rows × 20 columns
Match-level information for every IPL game played.

| Column | Description |
|---|---|
| `id` | Unique match identifier |
| `season` | IPL season year |
| `city` | City where match was played |
| `date` | Match date |
| `team1`, `team2` | Competing teams |
| `toss_winner` | Team that won the toss |
| `toss_decision` | Bat or field decision |
| `winner` | Winning team |
| `result`, `result_margin` | Win type and margin |
| `player_of_match` | Best performer award |
| `venue` | Stadium name |
| `method` | D/L method indicator |
| `umpire1`, `umpire2` | Match officials |

### `deliveries.csv` — 260,920 rows × 17 columns
Ball-by-ball data for every delivery bowled.

| Column | Description |
|---|---|
| `match_id` | Links to `matches.csv` |
| `inning` | Innings number |
| `batting_team`, `bowling_team` | Teams in play |
| `over`, `ball` | Over and ball number |
| `batter`, `bowler`, `non_striker` | Players involved |
| `batsman_runs`, `extra_runs`, `total_runs` | Runs breakdown |
| `is_wicket` | Wicket flag (1/0) |
| `dismissal_kind` | Mode of dismissal |
| `player_dismissed`, `fielder` | Dismissed player and fielder |

---

## 🔍 Analysis Performed

### 🧹 Data Cleaning
- Standardized inconsistent team names (e.g., *Rising Pune Supergiants*, *Royal Challengers Bangaluru*)
- Filled missing values in `city` (→ `'Unknown'`) and `method` (→ `'Non D/L'`)

### 📈 Visualizations & Insights

| # | Analysis | Chart Type |
|---|---|---|
| 1 | **Team Win Success Rate** | Bar Chart |
| 2 | **Most IPL Title Wins** | Bar Chart |
| 3 | **Top 10 Run Scorers** (all-time) | Bar Chart |
| 4 | **Best Individual Batting Performances** (strike rate + runs) | Scatter Plot |
| 5 | **Top 10 Wicket-Takers** (all-time) | Line Chart |
| 6 | **Best Bowling Performances in a Match** (wickets + economy) | Scatter + Line |
| 7 | **Top 10 Match-Hosting Cities** | Pie Chart |
| 8 | **Dismissal Kind Distribution** | Count Plot |
| 9 | **Top 10 Fielders** (catches + run-outs) | Bar Chart |
| 10 | **Over-by-Over Analysis** (runs, wickets, extras) | Multi-panel Line |
| 11 | **Toss Decision Trends** | Bar Chart |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Python 3** | Core programming language |
| **Pandas** | Data loading, cleaning, aggregation |
| **NumPy** | Numerical operations, strike rate calculations |
| **Matplotlib** | Custom charts and multi-panel figures |
| **Seaborn** | Styled statistical visualizations |
| **Jupyter Notebook** | Interactive development environment |

---

## ⚙️ Setup & Usage

### 1. Clone the Repository
```bash
git clone https://github.com/assistant12nausheen/IPL-Data-Analysis.git
cd IPL-Data-Analysis
```

### 2. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Launch the Notebook
```bash
jupyter notebook _IPL_Project.ipynb
```

> Make sure `deliveries.csv` and `matches.csv` are in the same directory as the notebook, then run all cells from top to bottom.

---

## 💡 Key Findings

- **Mumbai Indians** and **Chennai Super Kings** consistently top the title win and success rate charts
- **Virat Kohli** and **Suresh Raina** rank among the all-time highest run scorers in IPL history
- **SL Malinga** leads the wicket-takers chart across all IPL seasons up to 2020
- The **death overs (16–20)** see a sharp spike in both total runs and wickets
- **Mumbai** and **Kolkata** host the highest number of IPL matches historically
- **Caught** is overwhelmingly the most common mode of dismissal

---

## 📦 Data Source

IPL ball-by-ball and match datasets (2008–2020), sourced from public cricket analytics repositories (e.g., Kaggle IPL Dataset).

---

## 🤝 Acknowledgements

Developed under the guidance of **SyntecxHub** as part of their Data Analytics Internship Program — Project 2: IPL / Sports Data Analysis.

---

## 📄 License

This project is intended for educational and portfolio purposes. Dataset credits belong to their respective original publishers.
