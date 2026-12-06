# Deloitte Australia · Data Analytics Job Simulation (Forage)

Two tasks from Deloitte's Data Analytics job simulation on Forage, completed in December 2026:

1. **Data analysis:** a **Power BI** dashboard that shows where Daikibo's factory machines lose the most time.
2. **Forensic technology:** an **Excel** classification of pay-equality scores for 37 job roles.

The simulation suggested Tableau for Task 1; I built the dashboard in **Power BI** instead.

> This is a job simulation by [Forage](https://www.theforage.com/), not employment at Deloitte. The data is made up for the simulation.

![Daikibo factory down-time dashboard](Power%20BI%20dashboard%20%E2%80%93%20Daikibo%20factory%20down-time.png)

---

## Task 1 · Factory down-time dashboard (Power BI)

### The question

Daikibo Industrials, a manufacturing client, has machines that keep breaking down in its 4 factories. Management wants to know **which factory loses the most time, and which machine type is causing it**, so maintenance can go where it is needed most.

### The data

| | |
|---|---|
| Source | Daikibo telemetry, provided in the simulation (one JSON file) |
| Period | 9 days in May 2021 |
| Size | **160,704 status messages** from **36 machines** (9 machine types × 4 factories) |
| One row | One status message from one machine (`healthy` or `unhealthy`), sent every **10 minutes** |
| Factories | Meiyo (Tokyo), Seiko (Osaka), Berlin, Shenzhen |

The JSON was nested (location and status inside each message), so I flattened it in **Power Query** before modelling.

### The key decision: messages → minutes

The data counts **messages**, but a manager loses money for every **minute** a machine stands still. Each message covers 10 minutes, so:

```DAX
Unhealthy =
COALESCE (
    CALCULATE ( COUNTROWS ( Telemetry ), Telemetry[status] = "unhealthy" ) * 10,
    0
)
```

`COALESCE(…, 0)` shows a factory or machine with no problems as **0** instead of a blank, so it doesn't disappear from the charts.

### Findings

- **1,030 minutes** of down-time in total, from 103 unhealthy messages out of 160,704.
- **Seiko (Osaka) lost the most: 480 minutes (47% of the total), all from its LaserWelder.**
- Shenzhen came second with 420 minutes, mostly from its LaserCutter (390 minutes). Together the two factories account for **87%** of all down-time.
- Meiyo (Tokyo) lost 110 minutes and Berlin only 20.

**Recommendation:** inspect Seiko's LaserWelder and Shenzhen's LaserCutter first. Fixing those two machines would remove most of the lost time.

**Limits:** only 9 days of data, no cost per minute, and no reason recorded for each failure.

### Dashboard design

- **KPI cards first:** total down-time, unhealthy messages, worst factory, worst machine.
- **One red bar among grey ones**, so the eye goes straight to the worst factory.
- **Bars sorted by value**, so each bar chart is a ranking.
- **Click a factory** to see its machines: the device-type chart and cards update for that factory.
- **Heatmap (factory × machine type):** darker cells mean more down-time.
- A custom theme ([`daikibo-quiet-theme.json`](daikibo-quiet-theme.json)) keeps the colours quiet: grey for everything, red only for the answer.

---

## Task 2 · Pay-equality classification (Excel)

### The question

A complaint said pay at Daikibo is not equal. Deloitte's forensic technology team has an **equality score** for each job role in each factory, and needs every role labelled so they can see where the problem is.

### The rule

| Equality score | Class |
|---|---|
| between −10 and +10 | Fair |
| below −10 or above +10, up to ±20 | Unfair |
| below −20 or above +20 | Highly Discriminative |

One formula in the new **Equality class** column, filled down for all 37 rows:

```excel
=IF(ABS(C2)<=10,"Fair",IF(ABS(C2)<=20,"Unfair","Highly Discriminative"))
```

`ABS` turns −25 and +25 into 25, so one check covers both directions. The nested `IF` gives three classes from one formula.

### Results

| Class | Roles |
|---|---|
| Fair | 19 |
| Unfair | 11 |
| Highly Discriminative | 7 |

- 6 of the 7 Highly Discriminative roles are **management roles** (from C-Level down to Jr. Manager).
- **Every engineer and machine-operator role is Fair.**

---

## Files

| File | What it is |
|---|---|
| [`deloitte-daikibo.pbix`](deloitte-daikibo.pbix) | The Power BI report (open with Power BI Desktop, free) |
| [Dashboard screenshot](Power%20BI%20dashboard%20%E2%80%93%20Daikibo%20factory%20down-time.png) | Screenshot of the dashboard |
| [`daikibo-quiet-theme.json`](daikibo-quiet-theme.json) | The Power BI colour theme used in the dashboard |
| [Task 5 Equality Table.xlsx](Task%205%20Equality%20Table.xlsx) | The Excel table with the new Equality class column |
| [Certificate (PDF)](Deloitte%20Data%20Analytics%20%E2%80%93%20Certificate.pdf) | Forage certificate of completion |

## Tools

Power BI Desktop (Power Query, DAX, custom theme) · Microsoft Excel

---

**Mohamed Guliye Mohamud** · Data Analyst · Mogadishu, Somalia · [GitHub](https://github.com/MohamedGulieMohamoud) · [LinkedIn](https://www.linkedin.com/in/mohamed-gulie-a55776260/)
