<h1 align="center">Mohd Atif</h1>

<p align="center">
  <strong>Data Scientist · AI Software Engineer</strong>
</p>

<p align="center">
  I build data-driven systems that go beyond notebooks,<br>
  from forecasting and ML models to production APIs and LLM-powered applications.
</p>

<p align="center">
  <a href="https://atif0110.github.io/Portfolio/">
    <img src="https://img.shields.io/badge/Portfolio-atif0110.github.io-d01117?style=flat&logo=vercel&logoColor=white&labelColor=0d1117" alt="Portfolio"/>
  </a>
  <a href="https://linkedin.com/in/mohd-atif01">
    <img src="https://img.shields.io/badge/LinkedIn-Mohd_Atif-d01117?style=flat&logo=linkedin&logoColor=white&labelColor=0d1117" alt="LinkedIn"/>
  </a>
  <a href="mailto:data.atif001@gmail.com">
    <img src="https://img.shields.io/badge/Email-data.atif001%40gmail.com-d01117?style=flat&logo=gmail&logoColor=white&labelColor=0d1117" alt="Email"/>
  </a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Atif0110/Atif0110/main/assets/hero.svg"
       alt="Mohd Atif - Data Science and Software Engineering"
       width="900">
</p>

---

## `atif@github ~ $ whoami`

I'm a Data Scientist and AI Software Engineer working across the full lifecycle of data products.

My work spans data engineering, feature engineering, machine learning, time-series forecasting, experimentation, LLM integration, backend development, and deployment.

I particularly enjoy taking an idea from notebook to a usable application. That means thinking about validation, API design, failure handling, caching, monitoring, and what happens when an external dependency goes down.

Some of the results I've worked toward:

* 20% reduction in food waste through demand forecasting
* 15% improvement in gross margin through A/B-tested pricing
* 100K+ records processed across analytics and forecasting workflows

I studied **Data Science and Applications at IIT Madras (2022–2025)**.

---

## `atif@github ~ $ ls projects/`

### 01. AI Competitor Research Platform

`Python` `FastAPI` `Playwright` `Firecrawl` `RAG`

A research workflow that collects competitor evidence, validates structured observations against source material, and generates run-scoped reports. The repository includes layered web collection, schema validation, retries, telemetry, and retrieval over stored research.

[View source on GitHub](https://github.com/Atif0110/AI-competitor-research)

---

### 02. European Power Price Forecasting Demo

`Python` `XGBoost` `FastAPI` `ENTSO-E API` `LLM` `Backtesting` `PnL Simulation`

An hourly day-ahead price forecasting demo with an optional ENTSO-E source and deterministic synthetic sample data. It uses price history and calendar features only; load and renewable fundamentals are not ingested.

The model is evaluated one hour ahead against a lag-24 baseline. The trading view applies timestamp-level thresholds and writes an illustrative PnL series against a configured reference price. It excludes fees, slippage, position limits, and execution effects, so it does not establish profitability.

Optional Groq commentary summarizes measured metrics without inferring market drivers or giving a trade recommendation.

**What I worked on**

* Time-series feature engineering
* XGBoost forecasting
* Rolling one-hour evaluation
* Lag-24 baseline comparison
* Time-series data checks
* Illustrative PnL simulation
* Optional metric summary

[View source on GitHub](https://github.com/Atif0110/power-forecast-pipeline)

---

### 03. AI Customer Churn Scoring Demo

`Python` `FastAPI` `Scikit-learn` `LLM APIs` `Streamlit`

An early FastAPI and Streamlit prototype with a logistic-regression score fit on 18 hand-authored toy profiles, simple profile rules, and optional Groq commentary. There is no real customer training cohort, held-out accuracy, calibration, percentile reference, or causal evidence.

The displayed number is an illustrative model score, not a reliable churn probability. The what-if view changes an input and shows how the demo score moves; it cannot estimate the effect of a real retention intervention. Do not use it to make customer decisions.

**What I worked on**

* Synthetic-data model prototype
* Input validation and API error handling
* Rule-based signals
* Bounded CSV demo
* Optional LLM commentary and local fallback
* Illustrative what-if scoring

[Live application](https://ai-customer-churn-intelligence.streamlit.app/) · [View source on GitHub](https://github.com/Atif0110/ai-customer-churn-intelligence)

### 04. OpenClaw Local Assistant Prototype

`Node.js` `SQLite` `Ollama` `OpenAI`

A local chat prototype with approval-gated agent drafts and scheduled dry-run logs. It does not include browser automation or publish comments or posts to external platforms. Its current security model is for loopback-only local use, not a multi-user deployment.

[View source on GitHub](https://github.com/Atif0110/openclaw-desktop-assistant)

---

### 05. TrustLayer Agent Authorization

`FastAPI` `PostgreSQL` `SQLAlchemy` `React` `Docker Compose`

A multi-tenant authorization API for agent actions. It combines a default-deny policy evaluator with organization-scoped approvals and an append-only audit trail. Agent credentials are stored as hashes and shown only when created or rotated.

[View source on GitHub](https://github.com/Atif0110/TrustLayer)

---

### 06. Meteograph

`Python` `FastAPI` `JavaScript` `OpenWeatherMap` `TomTom` `OpenStreetMap`

A weather dashboard that combines traditional forecasting with smart-city analytics.

Meteograph brings weather, air quality, traffic, alerts, and trend information into a single interface. The application supports both live API data and deterministic mock data, allowing the entire system to run without API keys.

The backend keeps external API calls server-side, adds short-lived caching, and aggregates multiple data sources into a consistent frontend response.

The frontend intentionally avoids a JavaScript framework or build system. It is built with plain HTML, CSS, and modular JavaScript.

**What I worked on**

* FastAPI backend architecture
* External API integration
* Weather and air-quality aggregation
* Traffic data processing
* API caching
* Mock-data fallback
* Interactive dashboard
* Animated weather scenes
* REST API design

[View source on GitHub](https://github.com/Atif0110)

---

### 07. Real-Time Urban Analytics Dashboard

`Python` `REST APIs` `ARIMA` `Anomaly Detection` `Streamlit` `PyDeck`

A real-time analytics system combining traffic, weather, and air-quality data from three external APIs.

The pipeline validates incoming schemas, handles API failures, and caches responses for three minutes. I omit an uptime metric because the repository does not include a documented monitoring window.

Forecasting and anomaly-detection modules identify unusual conditions while the dashboard provides multi-city comparison, geospatial visualization, and real-time alerts.

**What I worked on**

* Multi-source API integration
* Data validation
* Error handling
* Real-time caching
* ARIMA forecasting
* Anomaly detection
* Geospatial analytics
* Interactive dashboards

[Live application](https://smart-city-analytics.streamlit.app/) · [View source on GitHub](https://github.com/Atif0110)

---

### 08. Shravan

`Flutter` `Flask` `Groq` `Selenium`

A voice-first health companion application built around conversational interaction, medicine reminders, and hospital discovery.

The project placed **5th out of 30 teams at IIT Madras**.

I later revisited the application from a security perspective and fixed several architectural issues, including exposed API keys, overly permissive CORS, missing authentication checks, and a root-cause session-credential issue where frontend requests were not sending authentication information.

**What I worked on**

* Flask backend
* Flutter application
* LLM integration
* Voice interaction
* Web scraping
* Authentication
* API security
* CORS configuration

[View source on GitHub](https://github.com/Atif0110/Shravan-Application)

---

## `atif@github ~ $ cat stack.md`

### Machine Learning

<p>
  <img src="https://img.shields.io/badge/Python-0d1117?style=flat&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost-0d1117?style=flat&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-0d1117?style=flat&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-0d1117?style=flat&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-0d1117?style=flat&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/statsmodels-0d1117?style=flat&logoColor=white" />
</p>

Time-series forecasting, feature engineering, classification, cross-validation, A/B testing, anomaly detection, backtesting, PnL simulation.

### AI and LLM Systems

<p>
  <img src="https://img.shields.io/badge/OpenAI_API-0d1117?style=flat&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Anthropic_API-0d1117?style=flat&logoColor=white" />
  <img src="https://img.shields.io/badge/Groq-0d1117?style=flat&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-0d1117?style=flat&logoColor=white" />
</p>

Programmatic LLM integration, agent development, RAG, embeddings, vector search, prompt engineering, structured outputs, tool calling, retry logic, fallback systems.

### Backend and Infrastructure

<p>
  <img src="https://img.shields.io/badge/FastAPI-0d1117?style=flat&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-0d1117?style=flat&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-0d1117?style=flat&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-0d1117?style=flat&logo=git&logoColor=white" />
</p>

REST APIs, Docker, AWS EC2, AWS Lambda, CI/CD, Kubernetes fundamentals, Render, Streamlit Cloud.

### Data

<p>
  <img src="https://img.shields.io/badge/SQL-0d1117?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/R-0d1117?style=flat&logo=r&logoColor=white" />
  <img src="https://img.shields.io/badge/Power_BI-0d1117?style=flat&logo=powerbi&logoColor=white" />
  <img src="https://img.shields.io/badge/Tableau-0d1117?style=flat&logo=tableau&logoColor=white" />
</p>

SQL, CTEs, window functions, query optimization, database design, data pipelines, analytics, visualization.

---

## `atif@github ~ $ cat experience.md`

### Data Scientist · Arabania Indo Arabic Restaurant

**Lucknow, India**

* Built demand-forecasting models across **100K+ inventory records**, reducing food waste by 20% and procurement cost by 12%.
* Designed and analyzed end-to-end A/B pricing experiments, resulting in a **15% gross-margin improvement** within two months.
* Developed supervised classification models for SKU performance using transactional and behavioral features, contributing to a 12% operational improvement.
* Built automated SQL analytics pipelines using CTEs and window functions across 100K+ records, reducing manual reporting time by 40%.

---

## `atif@github ~ $ cat education.md`

**Indian Institute of Technology Madras**
B.S. in Data Science and Applications · 2022–2025

**Google Data Analytics Professional Certificate**

---

## `atif@github ~ $ cat currently.md`

I'm particularly interested in building systems at the intersection of:

```text
Machine Learning
      +
Data Engineering
      +
LLM Applications
      +
Backend Engineering
      +
Production Systems
```

I like problems where the interesting part isn't just training the model, but making the whole system reliable enough to use.

---

## `atif@github ~ $ contact`

If you're working on something involving machine learning, data products, AI applications, or backend systems, I'd be happy to talk.

<p>
  <a href="https://atif0110.github.io/Portfolio/">Portfolio</a> ·
  <a href="https://linkedin.com/in/mohd-atif01">LinkedIn</a> ·
  <a href="mailto:data.atif001@gmail.com">Email</a>
</p>
