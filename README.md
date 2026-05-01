
#  Overview
This project visualizes every shot Kevin Durant has taken in his NBA career using real shot-level data from *2004 to 2023* . Beyond basic shot charts, it introduces three original analytical layers:

- Clutch vs Normal shot distribution comparison
- Fadeaway signature shot breakdown (KD's most iconic move)
-  short AI-powered natural language scouting report using Groq's LLaMA 3.3 70B

OUTPUT:
<img width="1447" height="720" alt="image" src="https://github.com/user-attachments/assets/1d5d50a6-b35b-4504-8b6c-cd0711dada2d" />
(Every KD shot)
<img width="691" height="624" alt="image" src="https://github.com/user-attachments/assets/5d82b3a9-c574-4c1c-88c3-1e48aa4ebb30" />
(clutch vs normal)
<img width="764" height="690" alt="image" src="https://github.com/user-attachments/assets/c569d1a3-fd5e-43cc-b041-fffeb3e83b7e" />
(fadeaway breakdown)
<img width="1115" height="426" alt="image" src="https://github.com/user-attachments/assets/ad9afc26-45d4-4471-b586-01bfe8e3c5b6" />
(FG % by year, proving him as one of the most consistent players ever)
<img width="1676" height="526" alt="image" src="https://github.com/user-attachments/assets/10cd0e14-971a-4cca-aa09-78e7025aadff" />
(A.I report- ZOOM for clarity.)

#  Dataset

Source: [NBA Shots Dataset — Kaggle (mexwell)](https://www.kaggle.com/datasets/mexwell/nba-shots)

The dataset contains ball by ball shot data for every NBA player from 2004 to 2023, split into one CSV per season.

# Key columns used:
 `PLAYER_NAME`  Player who took the shot 
 `LOC_X / LOC_Y`  X/Y coordinates on the court (in tenths of a foot from the basket) 
 `SHOT_MADE` 1 = made, 0 = missed 
 `QUARTER` Which quarter the shot was taken in 
 `MINS_LEFT`  Minutes remaining in that quarter 
 `ACTION_TYPE`  Type of shot (Jump Shot, Fadeaway, Layup, Dunk etc.) 
 `ZONE_NAME` Named zone on the court (Left Corner 3, Paint, Mid-Range etc.) 
 `SEASON_1` Season year (e.g. 2015) 


# why are these featues included?

# 1. Clutch Filter
Most shot charts show you **where** a player shoots — they don't tell you how they perform **when it actually matters**. Clutch moments (Q4/OT, last 5 minutes) are where legacies are made. Comparing KD's shot chart and FG% in clutch vs normal situations tells a story no basic chart can.

# 2. Fadeaway Breakdown
KD's fadeaway is widely considered one of the most unguardable shots in NBA history(Even Kobe said it he couldn't figure it out). Isolating it separately lets us measure exactly how efficient it is and where on the court he uses it most.

# 3. Season-by-Season Efficiency
KD's career spans all the way to the 3-point revolution. Tracking his FG% and shot selection year by year shows how he adapted a story that's more interesting than a single career average.

# 4. AI Natural Language Analysis
Numbers alone don't tell a story. The Groq AI layer takes KD's stats and zone breakdowns and answers questions like *"Where does KD struggle the most?"* in plain English — the way a real analyst would present to a coaching staff.

---

#  How the Plots Work

# Shot Chart (Scatter Plot)
Each dot = one shot attempt in KD's career.
- 🔴 Red dot = missed shot
- 🔵 Blue dot = made shot
- Coordinates come directly from `LOC_X` and `LOC_Y` in the dataset
- The court lines (hoop, three-point arc, paint, free throw circle) are drawn using `matplotlib.patches` — Circle, Rectangle, and Arc shapes layered on top of each other
- `ax.set_ylim` and `ax.set_xlim` control the zoom level — set to show only the offensive half court

# Clutch vs Normal (Side by Side)
Two shot charts rendered next to each other using `plt.subplots(1, 2)`. The left shows all non-clutch shots, the right shows only clutch shots (filtered by `QUARTER >= 4` and `MINS_LEFT <= 5`). FG% is calculated and displayed as the title of each chart.

# Fadeaway Chart
Same scatter plot but filtered to only rows where `ACTION_TYPE` contains "Fadeaway". Shows exactly where on the court KD attempts and makes his signature shot.

# Season Bar Chart
Groups shots by `SEASON_1`, calculates FG% per season using `.groupby().agg()`, and plots as a bar chart with a career average reference line.

# How the AI Works

The AI layer uses *Groq's free API* running *LLaMA 3.3 70B* — an open source large language model.

Here's the flow:

1. After all charts are generated, the notebook builds a `stats_summary` string containing KD's key numbers (overall FG%, clutch FG%, fadeaway FG%, zone breakdown)
2. This summary is inserted into a prompt that tells the AI to act as an NBA analyst
3. The prompt is sent to Groq's API via an HTTP request
4. Groq runs the prompt through LLaMA 3.3 70B and returns a natural language response
5. The response is printed as a scouting report

The AI doesn't see the charts  it reads the numbers and generates human-readable insight from them. Think of it as the difference between showing someone a spreadsheet vs having an analyst explain what it means.

# How to Run

On Google Colab

1. Open the notebook in Colab
2. Run Cell 1 — upload the Kaggle zip file when prompted
3. Run Cell 2 — unzips and loads all seasons into one dataframe
4. Run remaining cells top to bottom
5. For AI commentary: get a free Groq API key at https://console.groq.com and paste it in the AI cell

# Key Findings

- KD's clutch FG% vs normal FG% reveals whether he truly elevates in big moments
- His fadeaway is most concentrated in the mid-range on both sides of the floor
- Zone analysis via AI shows his weakest areas on the court in plain English

 Credits
- Dataset — [mexwell on Kaggle](https://www.kaggle.com/datasets/mexwell/nba-shots)
