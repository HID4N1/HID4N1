<img width="100%" alt="Diyae Eddine Sayakoul — Software Engineer and Founder of SmartDex" src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1B32,65:152D4F,100:C45123&height=210&section=header&text=Diyae%20Eddine%20Sayakoul&fontSize=46&fontColor=FFFFFF&fontAlignY=37&desc=AI%20Engineering%20%20%2F%2F%20%20Data%20%26%20ERP%20Systems%20%20%2F%2F%20%20Founder%20of%20SmartDex&descSize=17&descAlignY=56&descColor=F4ECE6" />

<div align="center">

**Casablanca, Morocco 🇲🇦 &nbsp; · &nbsp; 5th-Year AI & Data Science Engineer @ EMSI**

[![SmartDex](https://img.shields.io/badge/SmartDex-C45123?style=for-the-badge&logo=googlechrome&logoColor=white)](https://smartdex.ma)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0B1B32?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/diyae-eddine-sayakoul/)
[![Repositories](https://img.shields.io/badge/Repositories-152D4F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HID4N1?tab=repositories)

</div>

<br>

> I build software for teams that move parcels, manage fleets, and reconcile payments. At **[SmartDex](https://smartdex.ma)**, I turn the spreadsheets, paper forms, and manual checks behind those operations into reliable applications people use every day.

My favorite design question is **“What happens when only half the job succeeds?”** A driver collects payment, but the handoff fails. The next agent needs to know where the parcel is *and* that the customer has already paid. That single edge case shapes the database schema, the interface, and every KPI on the dashboard.

---

## 01 &nbsp; / &nbsp; Core Focus

<table>
<tr>
<td width="50%" valign="top">

### 🤖 AI Engineering

- **Document intelligence** — OCR, LLMs, structured extraction, and strict schema validation.
- **Intelligent automation** — Tool calling, agent workflows, human-in-the-loop review, and business rule checks.
- **Evaluation & MLOps** — Test datasets, error analysis, citation checks, drift tracking, and latency benchmarks.

</td>
<td width="50%" valign="top">

### 📊 Data & Analytics

- **Exploration & quality** — Python, SQL, deduplication, anomaly detection, and root-cause analysis.
- **Business intelligence** — KPI design, financial reconciliation, operational dashboards, and reporting.
- **Data engineering** — Relational modeling, PostgreSQL, ETL pipelines, and analytical data models.

</td>
</tr>
</table>

---

## 02 &nbsp; / &nbsp; Selected Systems

### 1. Field Operations & Financial Reconciliation ERP
`Django REST Framework` `React` `PostgreSQL` `Celery` `Redis`

Built for **tramway and busway field teams**. An agent can operate multiple ticket terminals, and a single payment can settle multiple shift reports. Finance teams can trace every dirham back to the agent, terminal, and original scanned document.

<details>
<summary><strong>🔍 Inside the AI pipeline · From scanned report to reconciled balance</strong></summary>

```mermaid
flowchart TD
    A[Shift report scan] --> B[OCR + LLM extraction]
    B --> C{Schema, terminal & totals valid?}
    C -->|No| D[Investigate & correct]
    D --> C
    C -->|Yes| E[Human review]
    E -->|Correction needed| D
    E -->|Approved| F[Match reports to payment]
    F --> G[Reconcile balance & update KPIs]
