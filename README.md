<img width="100%" alt="Diyae Eddine Sayakoul — Software Engineer and Founder of SmartDex" src="https://capsule-render.vercel.app/api?type=waving&color=0:090F24,55:193568,100:087F8C&height=210&section=header&text=Diyae%20Eddine%20Sayakoul&fontSize=48&fontColor=FFFFFF&fontAlignY=37&desc=Software%20Engineer%20%20%2F%2F%20%20Founder%20of%20SmartDex&descSize=19&descAlignY=56&descColor=BFF6F0" />

<div align="center">

**AI ENGINEERING &nbsp; / &nbsp; DATA ANALYSIS &nbsp; / &nbsp; SaaS & ERP**

Morocco 🇲🇦 &nbsp; · &nbsp; AI & Data Science at EMSI

[![SmartDex](https://img.shields.io/badge/SmartDex-087F8C?style=for-the-badge&logo=googlechrome&logoColor=white)](https://smartdex.ma)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-193568?style=for-the-badge)](https://www.linkedin.com/in/diyae-eddine-sayakoul/)
[![Repositories](https://img.shields.io/badge/Repositories-10182F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HID4N1?tab=repositories)

</div>

<br>

I build software for teams that move parcels, manage fleets, and reconcile payments. At **[SmartDex](https://smartdex.ma)**, I turn the spreadsheets, paper forms, and manual checks behind those operations into applications people use every day.

My favorite design question is **“What happens when only half the job succeeds?”** A driver collects payment, but the handoff fails. The next agent needs to know where the parcel is and that the customer has already paid. That one case shapes the database, the interface, and the numbers on the dashboard.

## 01 &nbsp; / &nbsp; AI & data

<table>
<tr>
<td width="50%" valign="top">

### AI engineering

**Document intelligence**  
OCR, LLMs, OpenAI APIs, structured extraction, and schema validation.

**Intelligent automation**  
Tool calling, agent workflows, human review, and business rule validation.

**Evaluation**  
Test datasets, error analysis, citation checks, and latency benchmarks.

</td>
<td width="50%" valign="top">

### Data analysis

**Exploration & quality**  
Python, SQL, data cleaning, duplicate detection, and anomaly investigation.

**Business intelligence**  
KPI design, financial reconciliation, operational dashboards, and Excel reporting.

**Data engineering**  
Relational modeling, PostgreSQL, ETL pipelines, and analytical data models.

</td>
</tr>
</table>

## 02 &nbsp; / &nbsp; Selected systems

### Field operations & financial reconciliation

`Django REST Framework` `React` `PostgreSQL` `Celery` `Redis`

I built an ERP for tramway and busway field teams. An agent can use several ticket terminals, and a single payment can settle multiple shift reports. Finance teams can trace each amount back to the agent, terminal, and original document.

<details>
<summary><strong>Inside the AI pipeline · From a scanned report to a reconciled balance</strong></summary>

```mermaid
flowchart TD
    A[Shift report] --> B[OCR and LLM extraction]
    B --> C{Schema, terminal and totals valid?}
    C -->|No| D[Investigate and correct]
    D --> C
    C -->|Yes| E[Human review]
    E -->|Correction needed| D
    E -->|Approved| F[Match reports to payment]
    F --> G[Reconcile balance and update KPIs]
```

**An edge case I care about** — A terminal can reset its counter. Two reports with the same service number may represent different shifts. The sequence of reports from that terminal helps distinguish a reset from a duplicate upload.

</details>

### Cross-border logistics · Morocco ↔ France

`Django REST Framework` `Next.js` `TypeScript` `PostgreSQL`

I'm building a parcel ERP that connects agencies, hubs, and drivers. I track **custody, payment, and delivery attempts** separately so a failed handoff preserves the payment record.

<details>
<summary><strong>Inside the data model · One parcel, two attempts, one payment</strong></summary>

| Event | Custody | Payment |
| --- | --- | --- |
| Driver collects payment | Driver | Paid |
| Handoff fails | Driver | Paid |
| Agency scans the return | Agency | Paid |
| Recipient completes pickup | Recipient | Paid |

**Why the distinction matters for analytics** — This counts as one delivered parcel, two attempts, and one payment. A dashboard that counts attempts as parcels would double the shipment volume.

</details>

### Rentivo · Multi-tenant car rental SaaS

`Next.js` `TypeScript` `Django REST Framework` `PostgreSQL`

I'm building Rentivo for rental agencies to manage fleets, reservations, contracts, and payments. Tenant isolation keeps each agency's records private. Role-based permissions control what staff can do within an agency.

**Analytics roadmap** — I'm designing a separate reporting layer to explore fleet utilization, idle time between rentals, and revenue per available vehicle.

## 03 &nbsp; / &nbsp; Engineering toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,django,fastapi,postgres,mysql,redis,nodejs,ts,react,nextjs,vite,tailwind,materialui,js,docker,linux,nginx,githubactions,aws,cloudflare,vercel&perline=7&theme=dark" alt="Backend, databases, frontend, and cloud technologies" />
</p>

<details>
<summary><strong>Full stack and infrastructure</strong></summary>

| Layer | Tools |
| --- | --- |
| APIs & services | Python, Django, Django REST Framework, FastAPI, Node.js |
| Storage & background jobs | PostgreSQL, MySQL, Redis, Celery |
| Interfaces | TypeScript, JavaScript, React, Next.js, Vite, Material UI, Tailwind CSS |
| Deployment | Ubuntu, Docker, Gunicorn, Nginx, GitHub Actions, AWS, Cloudflare, Vercel |

</details>

## 04 &nbsp; / &nbsp; What I'm exploring

- **AI agents** — How do I measure whether an agent chose the right tool and grounded its answer in the available evidence?
- **Analytics engineering** — How can I move historical reporting into a data warehouse while keeping operational queries fast?
- **Distributed systems** — How do I make retries safe when a background task can change a financial record?

---

<div align="center">

### What still runs on a spreadsheet at your company?

I'm especially interested in workflows involving documents, approvals, and payments.

**[Talk to me on LinkedIn](https://www.linkedin.com/in/diyae-eddine-sayakoul/) &nbsp; · &nbsp; [Visit SmartDex](https://smartdex.ma)**

</div>

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:090F24,55:193568,100:087F8C&height=90&section=footer" />
