<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:36BCF7&height=200&section=header&text=Omkar%20S%20S&fontSize=46&fontColor=ffffff&fontAlign=50&fontAlignY=38&desc=Backend-focused%20Full%20Stack%20Engineer&descAlign=50&descAlignY=58&descSize=18&animation=fadeIn" width="100%"/>
</p>

<p align="center">
  <a href="mailto:omkarsuresh14@gmail.com">
    <img src="https://img.shields.io/badge/Email-omkarsuresh14%40gmail.com-red?style=flat-square&logo=gmail&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/omkar-s-s-b85655295/">
    <img src="https://img.shields.io/badge/LinkedIn-Omkar%20S%20S-0A66C2?style=flat-square&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/omkarsureshs/ap-automation">
    <img src="https://img.shields.io/badge/Featured-AP%20Automation-black?style=flat-square&logo=github" />
  </a>
  <a href="https://github.com/omkarsureshs/ap-automation/actions/workflows/ci.yml">
    <img src="https://github.com/omkarsureshs/ap-automation/actions/workflows/ci.yml/badge.svg" />
  </a>
</p>

Computer Science undergrad (6th semester), building production-shaped backend systems — not tutorial clones. I design for the failure cases first: race conditions, hostile input, OCR noise, third-party API outages — then make it work.

<br/>

## Featured project — AP Automation

A full invoice-to-payment automation system: OCR intake, validation, PO/GRN matching, a configurable multi-role approval engine, and payment tracking.

**[Live demo →](https://ap-automation-frontend-dhgz.onrender.com/)** &nbsp;·&nbsp; **[Source →](https://github.com/omkarsureshs/ap-automation)**

- Django + DRF backend across 7 domain-separated apps, 175 automated tests, 4-role RBAC via a custom permission layer.
- OCR (Tesseract) + regex extraction for compliance-critical fields, validated against a modulo-36 GSTIN checksum algorithm; an LLM (Gemini) handles unstructured line-item parsing as a best-effort enrichment that never blocks the core pipeline.
- 2-way/3-way PO–GRN–invoice matching with 1% tolerance logic, and a configurable amount-banded parallel approval workflow with automatic SLA escalation.
- Prevented double-payment and double-approval race conditions under concurrent requests using PostgreSQL row-level locking (`SELECT ... FOR UPDATE`) inside atomic transactions.
- Vendor banking data encrypted at rest (Fernet/AES-128) with role-based field masking at the API layer.
- Deployed live (Render), React + TypeScript + Tailwind frontend.

<p align="center">
  <img src="https://raw.githubusercontent.com/omkarsureshs/omkarsureshs/main/assets/ap-automation-dashboard.png" width="49%" />
  <img src="https://raw.githubusercontent.com/omkarsureshs/omkarsureshs/main/assets/ap-automation-invoices.png" width="49%" />
</p>
<p align="center"><sub>Live screenshots — AP dashboard (real KPIs/charts) and the invoice register (match status + flagged exceptions)</sub></p>

<br/>

## Other work

| Project | What it is |
|---|---|
| **[campus-platform](https://github.com/omkarsureshs/campus-platform)** | Full-stack campus notes & events platform |
| **[neetcode-submissions](https://github.com/omkarsureshs/neetcode-submissions)** | DSA problem solutions (Python) |

<br/>

## Stack

`Python` · `Django` / `DRF` · `PostgreSQL` · `React` · `TypeScript` · `Tailwind` · `JWT` · `Docker` · `Git`

<br/>

## Currently working on

Deepening system-design fundamentals and concurrency/consistency patterns in distributed and database-backed systems, ahead of SWE internship interviews.

<br/>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/omkarsureshs/omkarsureshs/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/omkarsureshs/omkarsureshs/output/github-contribution-grid-snake.svg" />
    <img alt="contribution snake animation" src="https://raw.githubusercontent.com/omkarsureshs/omkarsureshs/output/github-contribution-grid-snake.svg" width="100%"/>
  </picture>
</p>
