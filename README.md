<img src="thumb.png" alt="rashid. — Data Engineer" />

# Mohammed Rashid

Data engineer at **[MA Financial Group](https://mafinancial.com/)**, a global alternative
asset manager, based in Australia. I build the pipelines and warehouse infrastructure that
investment teams rely on — and after hours I'm building a system that turns written
investment rules into software that runs them.

Most of my work lives at the seam between **data engineering and finance**: making data
trustworthy enough that someone is willing to make a decision on it.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
<br/>
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Dagster](https://img.shields.io/badge/Dagster-654FF0?style=for-the-badge&logo=dagster&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
<br/>
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
<br/>
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)

---

## What I'm doing now

- 🏦 **Data engineering at MA Financial Group** — pipelines, modelling and warehouse
  infrastructure in private credit, real estate and hospitality.
- 🤖 **Building [Mutual AI](https://mutual-ai.fyi)** — investment philosophies compiled
  into rules a machine can run and audit. More below.
- 📚 **Studying machine learning** — currently working through
  [Machine Learning with Python](https://www.coursera.org/learn/machine-learning-with-python)
  (IBM, on Coursera), heading toward deep learning.
- 📈 **Learning finance properly** — valuation, balance-sheet analysis and portfolio
  construction, mostly by implementing them.

---

## 🧪 Mutual AI — [mutual-ai.fyi](https://mutual-ai.fyi)

> *Rules in. A fund opened. The record in public.*

An investment philosophy — Benjamin Graham's criteria for the defensive investor, say — is
a set of rules written in plain English. Mutual AI compiles one into a specification the
platform can actually execute, then runs it every trading day: ingest market data, screen
on **point-in-time filings**, research the survivors against their own documents, record a
probabilistic judgement on each, construct a portfolio **deterministically**, paper trade
it, and explain every pick.

Every published philosophy gets a named **$10,000 simulated fund** that trades those rules
in public and writes up what it did.

**The constraints are the interesting part.** A language model reads filings and answers
questions about them — it does not set weights, decide qualification or send orders. Fund
ledgers are append-only. Records are measured forward from the day a fund opened and are
**never backfilled**. No money is pooled, held or managed for anyone.

> ⚠️ The public site currently runs in **fixture mode** — prices and fundamentals are
> synthetic and generated for demonstration, so no figure on it describes a real company,
> and no fund has a measured track record yet.

**Built with** — TypeScript monorepo (pnpm + Turborepo) · Next.js · PostgreSQL + pgvector ·
Drizzle ORM · BullMQ on Redis · Clerk · S3-compatible object storage · ECharts · Docker
Compose · Vitest, Playwright and fast-check for property-based testing · 17 architecture
decision records.

*Source is private — happy to walk through the architecture.*

---

## 📦 Selected work

| Project | What it is |
| --- | --- |
| **[azure_dbt_core](https://github.com/RashidCodes/azure_dbt_core)** | Runs **dbt-core on Azure Container App Jobs** — Terraform-managed, with Blob Storage, Container Registry, Azure DevOps and Snowflake as the warehouse. A starting point for teams adopting dbt-core. |
| **[dbt_clean](https://github.com/RashidCodes/dbt_clean)** | Finds and drops the orphaned materialised models dbt development leaves behind in a Snowflake target database. Role-aware, with a confirmation step before anything is dropped. |
| **[manage-snowflake-roles-with-tf](https://github.com/RashidCodes/manage-snowflake-roles-with-tf)** | Managing **Snowflake with Terraform**: users, team roles and access roles, databases, schemas and warehouses — with key-pair auth for the Terraform service user. |
| **[mini-dbt](https://github.com/RashidCodes/mini-dbt)** | dbt-style project structure as a plain bash script, for when your organisation won't let you install dbt. Targets `sqlcmd` / SQL Server. |
| **[Azure-SQL-CICD](https://github.com/RashidCodes/Azure-SQL-CICD)** | A CI/CD process for Azure SQL and SQL Server database projects, using `sqlpackage` and Docker — plus notes on managing VSDB projects. |
| **[EEG-Analysis](https://github.com/RashidCodes/EEG-Analysis)** | My master's thesis: predicting **depth of anaesthesia from EEG** with a support vector machine. Collection, preprocessing, feature extraction and selection, modelling, evaluation — each branch is an incremental model. |

Earlier work includes ELT pipelines for [crypto](https://github.com/RashidCodes/project-one)
and [stock trades](https://github.com/RashidCodes/stocks-etl), a
[dockerised ELT pipeline](https://github.com/RashidCodes/dvdrental) for a DVD rental store,
and [data warehousing with SQL Server](https://github.com/RashidCodes/DataWareHousing).

---

## 🛠️ Toolbox

| | |
| --- | --- |
| **Languages** | TypeScript, Python, SQL (T-SQL), Bash, R |
| **Data** | dbt, Snowflake, PostgreSQL (+ pgvector), SQL Server, Dagster, Airflow, Redis |
| **Cloud & infra** | Azure (Container Apps, Blob Storage, Functions, ACR), Terraform, Docker, GitHub Actions, Azure DevOps |
| **Application** | Next.js, React, Node.js, Drizzle ORM, BullMQ |
| **Testing** | pytest, Vitest, Playwright, fast-check |

---

## 🔗 Elsewhere

- 💼 **LinkedIn** — [rashid-mohammed](https://www.linkedin.com/in/rashid-mohammed-1a19a6179/)
- ✍️ **Blog** — [kingmoh.hashnode.dev](https://kingmoh.hashnode.dev/)
- 📊 **Tableau Public** — [rashid.mohammed6565](https://public.tableau.com/app/profile/rashid.mohammed6565)
- 📫 **Email** — rasheed.rmoh@gmail.com

---

<p align="left">
  <img src="https://komarev.com/ghpvc/?username=RashidCodes&style=for-the-badge&color=0078D4&label=Profile+views" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/RashidCodes?style=for-the-badge&logo=github&label=Followers&color=181717" alt="GitHub followers" />
  <img src="https://img.shields.io/github/stars/RashidCodes?style=for-the-badge&logo=github&label=Stars&color=181717" alt="Total stars" />
</p>
