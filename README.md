<h1 align="center">Hi, I'm Diyae Eddine Sayakoul 👋</h1><p align="center">
  <strong>Software engineer · Founder of SmartDex · Morocco</strong>
</p><p align="center">
  <a href="https://smartdex.ma">SmartDex</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/diyae-eddine-sayakoul/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://github.com/HID4N1?tab=repositories">Public repositories</a>
</p>I build ERP systems, multi-tenant SaaS, and AI document workflows for teams that manage money, vehicles, and shipments. I also study AI and Data Science at EMSI.

My favorite engineering problems show up when a routine operation goes sideways. A driver collects payment but can't hand over the parcel. A ticket terminal resets its counter and two reports suddenly look identical. Those are the cases I want to understand before I design the database.
Selected work
Field operations & financial reconciliation
Django REST Framework · React · PostgreSQL · Celery · Redis

I built an ERP for tramway and busway field teams. An agent can work with several ticket terminals, and a single payment can settle several end-of-shift reports. Finance teams need to trace each amount back to the agent, terminal, and original document.

How I use AI here — OCR extracts the fields. The backend checks the document structure, terminal assignment, and totals. A reviewer can then resolve discrepancies against the original report before approving it.
<details>
<summary><strong>Follow a report from upload to settlement</strong></summary>```mermaid
flowchart TD
    A[Agent uploads report] --> B[Extract fields with AI and OCR]
    B --> C{Schema and business rules pass?}
    C -->|Yes| D[Human review]
    C -->|No| E[Resolve discrepancies]
    E --> C
    D -->|Correction needed| E
    D -->|Approved| F[Match reports to payment]
    F --> G[Reconcile balance]
```
One tricky case is a terminal counter reset. A repeated service number can belong to a new shift. To distinguish that from a duplicate upload, I look at the sequence of reports from that terminal.
</details>Parcel logistics across Morocco and France
Django REST Framework · Next.js · TypeScript · PostgreSQL

I'm building an ERP that tracks parcels from agency registration through hub transfers, driver handoffs, and final delivery. Each handoff has to answer two questions. Who has the parcel? Has anyone collected payment?

I model payment, custody, and delivery attempts separately. Here's what that means when a delivery fails after payment.
Event	Who has the parcel?	Payment
Driver collects payment	Driver	Paid
Handoff fails and the driver records why	Driver	Paid
Agency scans the returned parcel	Agency	Paid
Recipient collects the parcel after verification	Recipient	Paid
The next agent can see the failed attempt and complete the handoff without charging the recipient twice.
Rentivo · Car rental SaaS
Next.js · TypeScript · Django REST Framework · PostgreSQL

I'm building Rentivo so rental agencies can manage their fleets, reservations, contracts, and payments in one place. I use tenant isolation to keep each agency’s records private and role-based permissions to control what its staff can do.

Next up — I'm designing an ETL pipeline to move historical data into a separate analytics store. I want to start with one question. Which vehicles spend the most time idle between rentals?
Tools I work with
Area	Technologies
Backend	Python, Django, Django REST Framework, FastAPI, Node.js
Frontend	TypeScript, JavaScript, React, Next.js, Tailwind CSS, Material UI
Data & background jobs	PostgreSQL, MySQL, Redis, Celery
Infrastructure & CI/CD	Linux, Docker, Nginx, GitHub Actions, AWS, Cloudflare, Vercel
What still runs on a spreadsheet at your company? If it involves approvals, handoffs, or reconciling payments, I'd love to hear how your team handles it. Reach me on LinkedIn.
