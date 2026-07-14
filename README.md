# 🏎️ Formula 1 Race Strategy Analytics

A data analytics project exploring over 70 years of Formula 1 history using Python. The project analyzes driver performance, constructor dominance, qualifying impact, pit stop strategies, and race reliability through exploratory data analysis and data visualization.

## Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Google Colab

---

## Project Highlights

- Cleaned and merged multiple Formula 1 datasets.
- Performed exploratory data analysis (EDA) on race, driver, and constructor performance.
- Analyzed qualifying position vs race results.
- Studied pit stop strategies and their impact on finishing position.
- Evaluated constructor and driver reliability using DNF rates.
- Visualized insights using professional charts.

---

## Dataset

The project uses the **Formula 1 World Championship (1950–2024)** dataset containing:

- Drivers
- Constructors
- Races
- Results
- Qualifying
- Pit Stops
- Lap Times
- Circuits

---

# Key Insights

- Ferrari leads all constructors in championship points and race wins.
- Lewis Hamilton holds the highest career points and race wins.
- Starting grid position strongly influences finishing position.
- Most races are completed using one or two pit stop strategies.
- Monaco has recorded the highest number of DNFs.
- Italy has hosted the most Formula 1 Grand Prix events.

---

# Visualizations

### Constructor Performance

![Constructors Points](screenshots/top%20constructors%20points.png)

![Constructor Wins](screenshots/top%20constructors%20by%20race%20wins.png)

---

### Driver Performance

![Driver Points](screenshots/top%20drivers%20by%20points.png)

![Driver Wins](screenshots/top%20drivers%20by%20race%20wins.png)

![Podium Percentage](screenshots/drivers%20podium%20pecentage.png)

---

### Qualifying Analysis

![Grid vs Finish](screenshots/position%20vs%20finish.png)

![Pole Starts](screenshots/pole%20start%20vs%20pole%20wins.png)

![Positions Gained](screenshots/avg%20position%20gained.png)

---

### Pit Stop Strategy

![Fastest Pit Stops](screenshots/Fastest%20Constructors%20by%20pit%20stop%20time.png)

![Pit Stop Distribution](screenshots/pit%20stops%20per%20race.png)

![Pit Stops vs Finish](screenshots/avg%20finish%20vs%20no%20of%20pit%20stops.png)

---

### Reliability Analysis

![Reliable Constructors](screenshots/reliable%20constructors.png)

![Reliable Drivers](screenshots/reliable%20drivers.png)

![Circuit DNFs](screenshots/circuits%20with%20most%20dnf.png)

![Countries Hosting F1](screenshots/countries%20hosting%20f1.png)

---

## Project Structure

```
Formula1-Race-Strategy-Analytics/
│
├── data/
├── screenshots/
├── Formula1_Race_Strategy_Analytics.ipynb
└── README.md
```

---