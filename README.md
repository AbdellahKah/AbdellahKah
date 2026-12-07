# Abdellah Kahlaoui

**Data Engineer & Full-Stack Developer · ML Engineer · Applied Mathematics**

I build end-to-end data pipelines, automated reporting systems, and full-stack applications that turn operational data into actionable information. My experience spans logistics, industrial operations, and training management, with an applied mathematics background in machine learning, stochastic simulation, and optimization.

- **Professional experience:** Speedaf Express · OCP Group · Safran
- **Core strengths:** Python · SQL · ETL/ELT · PostgreSQL · Power BI · Docker · APIs · Full-Stack Development · Machine Learning
- **Education:** M.Sc. Applied Mathematics, FST Settat — final stage; thesis defense planned for January 2027
- **Location:** Morocco
- **Languages:** Arabic · French (B2) · English (C1)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kahabdu1808)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:kahlaouiabdellah6@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AbdellahKah)

---

## Internship Experience

### Speedaf Express — Data Engineering & Business Intelligence Intern
**Casablanca, Morocco · November–December 2026**  
*Python · SQL · PostgreSQL · Power BI · DAX · Excel · Docker · Playwright*

Designed data pipelines, automated reporting workflows, and operational monitoring tools for commercial and logistics teams.

**Data Engineering & CRM Analytics**
- Developed a Python ETL pipeline integrating CRM API data into PostgreSQL, with containerized execution, scheduled synchronization, and historical snapshots.
- Implemented data-quality checks, lead deduplication, ownership attribution, and daily/weekly KPI calculations for commercial activity and conversion tracking.
- Prepared validated, analysis-ready SQL datasets and views for Power BI reporting.

**Commercial Performance & Reporting Automation**
- Built automated Excel reporting and Power BI dashboards from operational parcel exports, covering individual and team performance, sales targets, customer acquisition, and period-over-period comparisons.
- Implemented salesperson and team mappings, reconciliation checks, bilingual reporting layouts, and recurring report-generation workflows.

**Logistics & Operational Monitoring**
- Developed a parcel-monitoring workflow that reconciles multiple operational exports, tracks scan histories, and flags parcels exceeding a 48-hour inactivity threshold.
- Designed reporting for delivery exceptions, lost and damaged parcels, and affected customers, with traceability and validation across operational and commercial datasets.

*Internal systems and company datasets are not included in this public portfolio.*

### OCP Group — Data Engineering & Full-Stack Development Intern
**Khouribga, Morocco · 2026**  
*Python · Pandas · Django · REST APIs · React · TypeScript · Excel · Power BI · Docker*

Contributed to the development of an internal HR and training-management platform supporting operational workflows for training teams.

**Data Engineering & Data Quality**
- Built and maintained data-ingestion and transformation workflows for structured Excel workbooks used in HR and training operations.
- Standardized and reconciled organizational and planning data, with validation rules to flag inconsistencies and suspicious values for review.
- Consolidated information from planning, attendance, and training-related files into datasets used by downstream application workflows and reporting.
- Implemented business-rule calculations for training-duration indicators and workload reporting, keeping derived metrics consistent across views and exports.

**Full-Stack Development**
- Developed and maintained Django backend functionality and REST API workflows for operational training-management features.
- Contributed to React and TypeScript interfaces for managing agents, training plans, allocations, attendance, and evaluations.
- Worked on automated document generation, including training convocations, alongside email-related workflow automation.
- Supported the generation of structured Excel outputs and operational reports for users.

**Delivery & Integration**
- Worked across data processing, backend services, frontend workflows, and reporting rather than treating them as isolated components.
- Contributed to packaging and application delivery, including Docker-related deployment work.

### Safran — Data Engineering & Full-Stack Development Intern
**Temara, Morocco · March–September 2024**  
*SQL · Power BI · DAX · ETL · C# · REST APIs*

Worked across data preparation, business intelligence, and internal application development in a production-oriented environment.

**Data Engineering & Business Intelligence**
- Built and maintained ETL workflows from SQL data sources into Power BI, transforming source data into analysis-ready reporting datasets.
- Wrote and refined complex SQL queries to extract, combine, and prepare operational data for analysis.
- Developed and maintained Power BI reports and DAX measures for KPI tracking and business reporting.
- Supported production-data processing and helped validate reporting outputs for consistency and usability.

**Full-Stack & API Development**
- Developed REST API components and C# application functionality for internal business workflows.
- Connected data-oriented workflows with application features, helping support the movement and use of information across systems.
- Collaborated across database, reporting, and application layers to address operational requirements.

**Core contribution:** combining data pipelines and BI with backend/API and application development to deliver practical internal tools.

---

## Selected Projects

### 1. [Deep Reinforcement Learning for the Traveling Salesperson Problem](https://github.com/AbdellahKah/tsp-drl-pfe)
**Master's thesis · Python · PyTorch · Reinforcement Learning · Combinatorial Optimization**

Implemented and evaluated an LSTM-based Pointer Network trained with REINFORCE and a learned baseline for the Euclidean TSP. Three independent models were trained on 20-city instances and evaluated on 20, 50, and 100 cities using greedy and best-of-512 decoding, with comparisons against Nearest Neighbour, 2-opt, and Ant Colony Optimization.

The public repository includes selected model checkpoints, experimental notebooks, inference and verification scripts, tests, aggregated results, reproducibility documentation, and the thesis. The results examine both solution quality and generalization limits; classical heuristics remain competitive or superior on the tested instances.

### 2. [F1 Pit Stop Strategy — ML Pipeline](https://github.com/AbdellahKah/f1-pitstop-strategy)
**Python · LightGBM · XGBoost · CatBoost · scikit-learn · SciPy**

Tabular prediction pipeline for next-lap pit-stop decisions, featuring tyre and stint feature engineering, fold-aware data augmentation, out-of-fold target encoding, stratified cross-validation, and optimized model blending. The repository reports an **OOF ROC-AUC of 0.952266**.

### 3. [Neural Volatility Calibrator](https://github.com/AbdellahKah/neural-vol-calibrator)
**Python · PyTorch · NumPy · SciPy · Plotly**

Neural calibration experiments for Heston and SABR stochastic-volatility models. Synthetic implied-volatility surfaces are used to train a feedforward model and compare its parameter estimates and inference time with a SciPy Levenberg–Marquardt baseline. The project is marked in progress; performance figures in the repository are project benchmarks, not universal guarantees.

### 4. [JobAgent-AI](https://github.com/AbdellahKah/JobAgent-AI)
**FastAPI · React · Gemini · SQLite**

AI-assisted job discovery and application tracker with multi-source search, profile-aware relevance scoring, persistent application statuses, and tailored cover-letter generation.

### 5. [Monte Carlo Statistical Modeling](https://github.com/AbdellahKah/monte-carlo-statistical-modeling)
**Python · NumPy · SciPy · Plotly**

Simulation and statistical-validation exercises covering distribution sampling, goodness-of-fit tests, convergence toward the central limit theorem, and Monte Carlo pricing of European call options under Black–Scholes.

### 6. [World Cup 2026 Tournament Simulation](https://github.com/AbdellahKah/worldcup-2026-predictor)
**Python · PyMC · Bayesian Modeling · Monte Carlo**

A probabilistic tournament simulation and decision-optimization study built around the 48-team, 104-match 2026 format. It combines a hierarchical Dixon–Coles goal model, auxiliary count models, dynamic rating updates, travel/rest adjustments, and bracket generation. The tournament has concluded; this is best understood as a computational modeling case study, and predictive skill requires evaluation against observed results.

---

## Technical Toolkit

**Data Engineering & Analytics**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat-square&logoColor=black)

ETL/ELT · REST API ingestion · Data modeling · SQL views · Data quality and reconciliation · Scheduled pipelines · KPI reporting

**Machine Learning & Scientific Computing**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-3776AB?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-249B73?style=flat-square)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![PyMC](https://img.shields.io/badge/PyMC-4B0082?style=flat-square)

**Application Engineering**  
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C Sharp](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

REST APIs · Django REST Framework · Browser automation · Containerized applications · Git/GitHub · Linux/WSL

---

## Additional Projects

- **[PharmaManager](https://github.com/AbdellahKah/pharma-manager)** — pharmacy management application built with Django REST Framework, PostgreSQL, React/Vite, and container tooling.
- **[Automated Data Cleaning Pipeline](https://github.com/AbdellahKah/Automated-Data-Cleaning-Pipeline)** — data cleaning and transformation workflow with missing-value handling, standardization, derived metrics, and Power BI integration.
- **[Blackjack Monte Carlo](https://github.com/AbdellahKah/BlackJack_MonteCarlo)** — stochastic simulator exploring card counting, Kelly-style bet sizing, bankroll dynamics, and risk.

---

## Education & Certifications

**M.Sc. Applied Mathematics — FST Settat**  
2024–2026 (coursework) · Thesis defense planned for January 2027  
Focus areas: stochastic calculus, statistical learning, numerical optimization, time-series modeling, and data analysis.

Selected certifications:
- Fundamentals of Quantitative Modeling — Coursera (2026)
- Introduction to Financial Engineering & Risk Management — Coursera (2026)
- Neural Networks and Deep Learning — Coursera (2026)
- ALX AICE Certified (2024)
- EF SET English C1 (2023)
- MATLAB Certified — MathWorks (2022)

---

## GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=AbdellahKah&show_icons=true&hide_border=true&theme=tokyonight&rank_icon=github" alt="GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=AbdellahKah&layout=compact&hide_border=true&theme=tokyonight" alt="Most-used languages" />
</p>
