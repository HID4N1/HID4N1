<div align="center">

<!-- Replace the URL below with your own banner image saved in this repo, e.g. ./assets/banner.svg -->
<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=34&duration=3000&pause=1000&color=FFFFFF&background=0B1B32&center=true&vCenter=true&width=820&height=110&lines=Diyae+Eddine+Sayakoul;AI+Engineer+%26+Data+Scientist;Founder+of+SmartDex" alt="Diyae Eddine Sayakoul" />

<br>

**Casablanca, Morocco 🇲🇦 &nbsp; · &nbsp; AI & Data Science @ EMSI &nbsp; · &nbsp; Building ERPs, SaaS & AI Agents**

<br>

[![SmartDex](https://img.shields.io/badge/SmartDex-C45123?style=for-the-badge&logo=googlechrome&logoColor=white)](https://smartdex.ma)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0B1B32?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/diyae-eddine-sayakoul/)
[![Repositories](https://img.shields.io/badge/Repositories-152D4F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HID4N1?tab=repositories)

</div>

<br>

I turn spreadsheets, paper forms, and broken handoffs into production software. At **[SmartDex](https://smartdex.ma)**, I build systems for teams that **move parcels, manage fleets, and reconcile payments**—starting from one question:

> **“What happens when only half the job succeeds?”**
> A driver collects payment, then the handoff fails. The next agent needs to know *where the parcel is* and *that the customer already paid*. That edge case drives the schema, the UI, and the KPIs.

---

### ⚡ What I Build

<table>
<tr>
<td width="50%" valign="top">

**🤖 AI Engineering & MLOps**
- Document intelligence (OCR, LLMs, schema validation)
- Tool-calling agents & human-in-the-loop workflows
- Evaluation pipelines, drift tracking & latency benchmarks

</td>
<td width="50%" valign="top">

**📊 Data & ERP Systems**
- Multi-tenant SaaS & financial reconciliation ledgers
- Python, SQL, PySpark, ETL & anomaly detection
- Executive KPI design & operational dashboards

</td>
</tr>
</table>

---

### 🛠️ Selected Systems

| System | Stack | Core Problem Solved |
| :--- | :--- | :--- |
| **TPVS Field Ops & Reconciliation** | `Django` `React` `PostgreSQL` `Celery` | Traces every payment across multiple ticket terminals and shift reports (`N° SCE` counter resets vs. duplicates). |
| **ColisDex** *(Morocco ↔ France)* | `Next.js` `TypeScript` `Django` `PostgreSQL` | Decouples **custody, payment, and delivery attempts** as separate state machines so failed handoffs never corrupt volume or revenue. |
| **Rentivo** *(Multi-Tenant SaaS)* | `Next.js` `TypeScript` `Django` `PostgreSQL` | Fleet, contract & payment isolation per rental agency with RBAC and a utilization/RevPAV analytics roadmap. |
| **CaféVision** *(Computer Vision / MLOps)* | `YOLO` `FastAPI` `MLflow` `Docker` `GitHub Actions` | Containerized drink-detection pipeline with versioned logging, API-key hardening, and drift evaluation. |

<details>
<summary><strong>🔍 Peek inside the reconciliation AI pipeline</strong></summary>
<br>

```mermaid
flowchart LR
    A[Shift Scan] --> B[OCR + LLM] --> C{Valid?}
    C -->|No| D[Fix / Audit] --> C
    C -->|Yes| E[Human Review] --> F[Match Payment] --> G[Reconcile KPIs]
