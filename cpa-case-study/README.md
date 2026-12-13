# Institutional Evaluation System (CPA): case study

> 🇧🇷 [Leia em português](README.pt-BR.md)

> The source code and data belong to the institution and are private. This repository documents the problem, the architecture and the engineering decisions. Screenshots have values, course names and branding hidden.

**Context:** FAAMA, a higher-education institution in Brazil, runs a mandatory institutional self-evaluation (CPA) every semester. Students rate courses, instructors and infrastructure. The results feed management decisions and the Ministry of Education (MEC) review.

**My role:** I designed and built the system end to end: data ingestion, data-quality rules, statistics, dashboards, the web app, tests and deployment.

**Stack:** Python · Pandas · SQL Server · Streamlit · Power BI · Docker · pytest

---

## The problem

- Survey answers come from the TOTVS RM academic ERP through its REST API.
- The raw data contained **invalid evaluations**: instructors from previous terms, duplicated answers and questions applied by mistake. Reporting on raw data distorted the results.
- Participation had to be compared across classes of very different sizes. A class with 3 of 3 students answering is not "better" than one with 40 of 44.
- Results had to be shared with different audiences, including an **anonymized** version for an external review.

## Architecture

![Data flow](assets/arquitetura.png)

1. **Ingestion (Python):** paginated extraction from the TOTVS RM REST API.
2. **Data quality (SQL + Pandas):** rules that drop invalid evaluations and flag publishing errors in the surveys.
3. **Storage and metrics (SQL Server):** validated data, participation by program and class.
4. **Delivery:** two Power BI dashboards, a Streamlit web app with role-based access, and Excel/PDF reports.

## Key decisions

| Decision | Why |
| --- | --- |
| Data-quality rules before any metric | Most of the value was in making the source data trustworthy, not in the charts |
| Wilson score interval to rank participation | Ranks small and large classes fairly by accounting for uncertainty |
| Tests that recompute each KPI independently (pytest) | Every metric shown to management is checked against a separate calculation |
| Anonymized dashboard as a separate artifact | Results could be shared externally without exposing students or instructors |
| Role-based access, bcrypt, access logs, HTTPS | The data is confidential by design of the evaluation |

## Results

- **10,000+ responses** processed from 400–700 students across 6 programs
- Invalid evaluations removed automatically every term, instead of manual clean-up
- **37 automated tests** (pytest) covering data processing, KPIs, authentication and comment moderation, run on every push
- Participation dashboard used by coordinators to follow classes below the 60% target

![Participation dashboard, values hidden](assets/painel-participacao.png)

## What I learned

- In analytics work, data quality is the product. A dashboard is only as good as its source.
- Statistics matter in simple metrics: a ranking without uncertainty can be unfair.
- Testing metrics like code (independent recalculation) builds trust with stakeholders.

## Author

**João Victor Reis de Lima** · [LinkedIn](https://www.linkedin.com/in/joaolimareis) · [GitHub](https://github.com/joaolimareis)
