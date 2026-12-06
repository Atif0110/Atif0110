
<h1 align="center">Mohd Atif</h1>

<p align="center">
  <samp>Data Science · Applied AI · Software Systems</samp>
</p>

<p align="center">
  I enjoy turning ideas into working systems, from data pipelines and forecasting models to AI-powered applications and backend services.
</p>

<p align="center">
  <a href="https://atif0110.github.io/Portfolio/">Portfolio</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/mohd-atif01/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:data.atif001@gmail.com">Email</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Atif0110/Atif0110/main/assets/hero.svg"
       width="100%"
       alt="Animated data flow showing data moving through engineering, machine learning, AI and applications">
</p>

---

## `whoami`

I'm interested in the space between data, software engineering and applied AI.

My work usually starts with a problem or an idea. I explore the data, build the logic, connect the pieces and try to turn the result into something people can actually use.

Areas I've worked across:

- Data analysis and machine learning
- Time-series forecasting and experimentation
- AI applications, LLMs and retrieval workflows
- Backend development and REST APIs
- Automation and data-driven applications

I studied **Data Science and Applications at IIT Madras**.

A few outcomes from my previous work:

| | |
|:--|:--|
| **20%** | Reduction in food waste through demand forecasting |
| **15%** | Gross-margin improvement through pricing experiments |
| **100K+** | Inventory records analysed |

---

## `projects/`

### 01. AI Competitor Research

`Python` `FastAPI` `Playwright` `Firecrawl` `RAG`

A research workflow that collects competitor evidence, validates structured observations against source material, and generates run-scoped reports.

Includes layered web collection, schema validation, retries, telemetry and retrieval over stored research.

[Repository](https://github.com/Atif0110/AI-competitor-research) · [Live application](https://ai-competitor-research-web.onrender.com/)

---

### 02. European Power Price Forecasting

`Python` `XGBoost` `FastAPI` `ENTSO-E API` `Backtesting`

An hourly day-ahead price forecasting demo with an optional ENTSO-E source and deterministic synthetic sample data.

The model uses price history and calendar features, and is evaluated one hour ahead against a lag-24 baseline. It also includes an illustrative PnL simulation.

The trading view excludes fees, slippage, position limits and execution effects. It does not establish profitability.

[Repository](https://github.com/Atif0110/power-forecast-pipeline)

---

### 03. AI Customer Churn Scoring

`Python` `FastAPI` `Scikit-learn` `Groq` `Streamlit`

An early FastAPI and Streamlit prototype with a logistic-regression score fit on 18 hand-authored toy profiles, simple profile rules and optional Groq commentary.

The displayed score is illustrative. There is no real customer training cohort, held-out accuracy, calibration or causal evidence. It is not suitable for real customer decisions.

[Repository](https://github.com/Atif0110/ai-customer-churn-intelligence) · [Live application](https://ai-customer-churn-intelligence.streamlit.app/)

---

### 04. OpenClaw Local Assistant

`Node.js` `SQLite` `Ollama` `OpenAI`

A local chat prototype with approval-gated agent drafts and scheduled dry-run logs.

The current prototype does not include browser automation or publishing to external platforms. Its security model is intended for loopback-only local use, not multi-user deployment.

[Repository](https://github.com/Atif0110/openclaw-desktop-assistant)

---

### 05. TrustLayer

`FastAPI` `PostgreSQL` `SQLAlchemy` `React` `Docker`

A multi-tenant authorization API for agent actions.

It combines a default-deny policy evaluator with organization-scoped approvals and an append-only audit trail. Agent credentials are stored as hashes and shown only when created or rotated.

[Repository](https://github.com/Atif0110/TrustLayer)

---

### 06. Meteograph

`Python` `FastAPI` `JavaScript` `OpenWeatherMap` `TomTom` `OpenStreetMap`

A weather and smart-city dashboard combining weather, air quality, traffic, alerts and trend information.

The backend handles external API calls, short-lived caching and data aggregation. The frontend uses plain HTML, CSS and modular JavaScript, without a framework or build system.

It supports live API data as well as deterministic mock data.

[GitHub profile](https://github.com/Atif0110)

---

### 07. Real-Time Urban Analytics Dashboard

`Python` `REST APIs` `ARIMA` `Anomaly Detection` `Streamlit` `PyDeck`

A multi-source analytics dashboard combining traffic, weather and air-quality data.

The pipeline validates incoming schemas, handles API failures and caches responses for three minutes. Forecasting and anomaly-detection modules help identify unusual conditions.

Includes multi-city comparison, geospatial visualisation and real-time alerts.

[GitHub profile](https://github.com/Atif0110) · [Live application](https://smart-city-analytics.streamlit.app/)

---

### 08. Shravan

`Flutter` `Flask` `Groq` `Selenium`

A voice-first health companion built around conversational interaction, medicine reminders and hospital discovery.

The project placed **5th out of 30 teams at IIT Madras**.

I later revisited the application and fixed security and architecture issues involving exposed API keys, permissive CORS, missing authentication checks and session credentials.

[Repository](https://github.com/Atif0110/Shravan-Application)

---

## `toolbox/`

**Languages and data**

<p>
  <img src="https://img.shields.io/badge/Python-18181b?style=flat&logo=python&logoColor=3776AB" alt="Python">
  <img src="https://img.shields.io/badge/SQL-18181b?style=flat&logo=postgresql&logoColor=4169E1" alt="SQL">
  <img src="https://img.shields.io/badge/R-18181b?style=flat&logo=r&logoColor=276DC3" alt="R">
  <img src="https://img.shields.io/badge/Pandas-18181b?style=flat&logo=pandas&logoColor=150458" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-18181b?style=flat&logo=numpy&logoColor=013243" alt="NumPy">
  <img src="https://img.shields.io/badge/scikit--learn-18181b?style=flat&logo=scikitlearn&logoColor=F7931E" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/XGBoost-18181b?style=flat&logoColor=white" alt="XGBoost">
</p>

**AI and LLMs**

<p>
  <img src="https://img.shields.io/badge/OpenAI-18181b?style=flat&logo=openai&logoColor=white" alt="OpenAI">
  <img src="https://img.shields.io/badge/Anthropic-18181b?style=flat&logoColor=white" alt="Anthropic">
  <img src="https://img.shields.io/badge/Groq-18181b?style=flat&logoColor=white" alt="Groq">
  <img src="https://img.shields.io/badge/LangChain-18181b?style=flat&logo=chainlink&logoColor=white" alt="LangChain">
</p>

**Backend and infrastructure**

<p>
  <img src="https://img.shields.io/badge/FastAPI-18181b?style=flat&logo=fastapi&logoColor=009688" alt="FastAPI">
  <img src="https://img.shields.io/badge/Docker-18181b?style=flat&logo=docker&logoColor=2496ED" alt="Docker">
  <img src="https://img.shields.io/badge/PostgreSQL-18181b?style=flat&logo=postgresql&logoColor=4169E1" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Git-18181b?style=flat&logo=git&logoColor=F05032" alt="Git">
  <img src="https://img.shields.io/badge/AWS-18181b?style=flat&logo=amazonaws&logoColor=FF9900" alt="AWS">
</p>

**Analytics and visualisation**

<p>
  <img src="https://img.shields.io/badge/Power_BI-18181b?style=flat&logo=powerbi&logoColor=F2C811" alt="Power BI">
  <img src="https://img.shields.io/badge/Tableau-18181b?style=flat&logo=tableau&logoColor=E97627" alt="Tableau">
  <img src="https://img.shields.io/badge/Streamlit-18181b?style=flat&logo=streamlit&logoColor=FF4B4B" alt="Streamlit">
</p>

---

## `experience/`

### Data Scientist · Arabania Indo-Arabic Restaurant

*Lucknow, India*

- Built demand-forecasting models across **100K+ inventory records**, reducing food waste by 20% and procurement cost by 12%.
- Designed and analysed A/B pricing experiments, contributing to a **15% gross-margin improvement** within two months.
- Developed SKU performance models using transactional and behavioural features, contributing to a 12% operational improvement.
- Built automated SQL analytics pipelines, reducing manual reporting time by 40%.
- Created 5+ Power BI KPI dashboards.

---

## `education/`

**Indian Institute of Technology Madras**

B.S. in Data Science and Applications

**Google Data Analytics Professional Certificate**

---

<p align="center">
  <samp>Curiosity → Experiments → Systems → Iteration</samp>
</p>

<p align="center">
  <a href="https://atif0110.github.io/Portfolio/">Portfolio</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/mohd-atif01/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:data.atif001@gmail.com">Email</a>
</p>
