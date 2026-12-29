# Health Data Analytics System for Malaria in Zambia

A web-based surveillance and early-warning system that turns routine malaria data into **next-month risk predictions, case forecasts, hotspot maps, alerts and recommended actions** for all **114 districts** of Zambia.

Final-year project, Information and Communication University (Systems Engineering).
Authors: Stephania Bwalya 
Supervisor: Moses Mupeta.

> **Documentation only.** This repository contains the write-up and screenshots, not the source code.
> **Data note:** the case numbers shown in the screenshots are **synthetic**, generated for development and demonstration. They are not real Ministry of Health figures. The village-level hotspot data is also simulated.

---

## The problem

Malaria is one of Zambia's leading causes of illness. The National Malaria Elimination Strategic Plan (NMESP) aims to cut incidence from about 340 to 201 cases per 1,000 people by 2026 (Ministry of Health, 2022).

Reaching that target needs timely decisions, but the tools used for surveillance are fragmented:

- Reporting, analysis, stock management and communication live in separate tools.
- Data is mostly **looked at after the fact**. There is no routine forward-looking view of which districts are about to get worse.
- Hotspots inside a district are hard to see from district totals alone.
- Warnings reach health workers slowly, and stock planning is rarely linked to expected cases.

There was no single platform that combined analysis, trends, prediction, hotspots and alerts.

## The solution

One Django web application that brings these together:

| Capability | What it does |
|---|---|
| **Risk prediction** | Predicts each district's **next-month NMEC risk band** (Very Low, Low, Moderate, High) with a Neural Network. |
| **Case forecast** | Forecasts the number of cases **1, 2 and 3 months ahead** per district. |
| **Dashboard** | National summary: reported cases, incidence, test positivity, priority districts, reported vs forecast trend, district map. |
| **Alerts** | Districts ranked worst first. A red banner and an audible beep appear for high-risk districts. |
| **Village hotspots** | Getis-Ord Gi* spatial statistics find statistically significant clusters of cases, including clusters that cross district borders. |
| **Decision support** | Recommended response, treatment guidance, logistics and a checklist for the selected area. |
| **Commodities** | Estimates RDT and ACT needs from the forecast (with a 25% safety buffer) and flags low stock. |
| **Data entry** | Three channels for reporting data, including inbound WhatsApp commands such as `STOCK` and `CASE`. |
| **Messaging** | Alerts and digests sent by WhatsApp and SMS **after a human reviews them**. |
| **Weather** | Rainfall, temperature and humidity (OpenWeatherMap) feed the models. |
| **Access control** | Role-based access, admin-only account creation. |

### Risk bands

Bands use annualised incidence per 1,000 people, the NMEC categories:

| Band | Incidence per 1,000 per year |
|---|---|
| High | 500 or more |
| Moderate | 200 to 499 |
| Low | 50 to 199 |
| Very Low | under 50 |

## Screenshots

### Dashboard
National summary, reported vs forecast cases, district map and highest-severity alerts.

![Dashboard](screenshots/01-dashboard.png)

### Village hotspots
Getis-Ord Gi* hot spots found in simulated village-level data (November 2025 shown).

![Village hotspots](screenshots/02-village-hotspots.png)

### District detail
Current risk, predicted next-month risk, and the 1 to 3 month case forecast against actual cases.

![District detail](screenshots/03-district-detail.png)

### Alerts
Districts ranked worst first, with predicted next-month risk and low-stock warnings.

![Alerts](screenshots/04-alerts.png)

### Decision support
Risk classification, urgency, recommended response and a checklist.

![Decision support](screenshots/06-decision-support.png)

### Model evaluation
Eight algorithms compared on the same data. The Neural Network scored highest.

![Model evaluation](screenshots/05-model-evaluation.png)

## Architecture

```mermaid
flowchart LR
    subgraph Inputs
        A1[Web data entry]
        A2[WhatsApp commands<br/>STOCK / CASE]
        A3[Bulk data upload]
        A4[OpenWeatherMap<br/>daily weather]
    end

    subgraph Backend["Django backend (Python)"]
        B1[Apps: users, care,<br/>malaria, notifications]
        B2[(SQLite database)]
        B3[Spatial analysis<br/>Getis-Ord Gi*]
        B4[ML models<br/>scikit-learn]
        B5[Incidence, bands,<br/>alerts, decision rules]
    end

    subgraph Frontend["Web interface"]
        C1[Dashboard]
        C2[District detail]
        C3[Alerts + banner/beep]
        C4[Hotspot map]
        C5[Decision support]
    end

    subgraph Messaging["Reviewed messaging"]
        D1[WhatsApp bridge<br/>Node + Baileys]
        D2[SMS gateway]
    end

    A1 --> B1
    A2 -->|Meta Cloud API webhook| B1
    A3 --> B1
    A4 --> B1
    B1 <--> B2
    B2 --> B4
    B2 --> B3
    B4 --> B5
    B3 --> B5
    B5 --> C1
    B5 --> C2
    B5 --> C3
    B5 --> C4
    B5 --> C5
    B5 -->|reviewed by a person| D1
    B5 -->|reviewed by a person| D2
```

**How a prediction reaches the screen:** monthly district data and weather are stored in the database, the Neural Network models are trained offline and saved, and Django loads them to predict next month's band and the 1 to 3 month case forecast. The results are written to a prediction history table, so past predictions can be compared with what actually happened.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11, Django 5.2 |
| Database | SQLite |
| Machine learning | scikit-learn (MLP Neural Network), XGBoost (comparison only), pandas, NumPy, SciPy, joblib |
| Spatial statistics | esda and libpysal (Getis-Ord Gi*, 6 nearest neighbours, 999 permutations) |
| Front end | HTML templates, Bootstrap, Chart.js, Leaflet maps with Esri tiles, Font Awesome, Web Audio API (alert beep) |
| Messaging | WhatsApp via a Node.js, Express and Baileys bridge exposed through ngrok; Android SMS gateway; Meta Cloud API webhook for inbound commands |
| Weather | OpenWeatherMap API |
| Serving and hosting | WhiteNoise for static files, Passenger on DirectAdmin |
| Testing | Django test framework, 176 automated tests |

## Machine learning results

- **Data:** 114 districts, monthly, January 2019 to September 2026 (10,489 district-months). Trained on data before 2024 and tested on January 2024 onward (5,130 training rows, 3,306 test rows).
- **Risk band model (Neural Network):** **85.1% accuracy and 83.2% macro F1** on unseen months, against **70.9% and 69.2%** for a baseline that simply predicts "same band as this month".
- **High band:** precision 84.6%, recall 77.9%. About 1 in 5 High cases is missed.
- **Case forecast:** typically about 13% off at a 1-month horizon.
- **Algorithm comparison** (16 districts, same inputs, 8 algorithms): Neural Network 74.9%, K-Nearest Neighbours 74.3%, Random Forest 74.3%, Extra Trees 73.3%, XGBoost 73.1%, Histogram Gradient Boosting 70.2%, Logistic Regression 66.5%, Decision Tree 65.1%, majority-class baseline 39.4%. Scores on the larger 114-district data are not directly comparable to this table because it is a different test.

## Evaluation

A questionnaire of 31 respondents gave these results:

- 90.3% found SMS and WhatsApp alerts useful.
- 58.1% rated district forecasts very or extremely useful.
- 64.5% were willing to use the system.
- Top concerns were privacy and forecast accuracy (22.6% each).

## Limitations

- Case data is **synthetic**, so the results show the method works on this data, not how it would perform on real surveillance records.
- Village hotspot data is simulated.
- The system is a decision-support aid and does not replace routine surveillance review.
- The WhatsApp bridge runs on a single machine behind a tunnel, with no automatic retry if that machine is offline.
- The separate outbreak yes/no model did not detect outbreaks (zero recall) and is not relied on.
