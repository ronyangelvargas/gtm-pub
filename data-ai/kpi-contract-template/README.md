# KPI Contract Template and Self-Assessment

Your 10 critical KPIs, written as contracts: the official definition used by people, dashboards and AI agents. Includes a 5-question self-assessment to check whether your data warehouse is ready for agents, and a 90-day plan.

| Download | Language | Pages |
|---|---|---|
| [KPI Contract Template](kpi-contract-template-en.pdf) | English | 2 |
| [Plantilla: Contrato de KPI](plantilla-contrato-de-kpi-es.pdf) | Spanish | 2 |

| Field | Value |
|---|---|
| Format | PDF, landscape, ready to print and fill in |
| Platform | Microsoft Fabric and Azure (works with any semantic layer) |
| Built from | A 3PL billing data warehouse built in 2018 with SQL Server, SSIS and SQL Server Agent |
| Shared with | The LinkedIn post and carousel "Your agents don't need more data. They need to understand your business.", December 1, 2026 |

## What's inside

| Page | Content |
|---|---|
| 1. KPI contract | One row per KPI with its definition in business language, grain, source, owner, and version and date. The first row is an illustrative example: monthly billing. |
| 2. Self-assessment | 5 yes-or-no questions: written definitions approved by the business, a business owner per KPI, a known definition version per report, data failures fixed in under a day without depending on one person, and new customers or sources added without new ETL |
| 2. Scoring | 5 yes: connect an agent and evaluate it with real business questions. 3 or 4: start by writing contracts for your critical KPIs. 0 to 2: definitions and owners first; then the agent. |
| 2. 90-day plan | Days 1 to 30: pick 10 critical KPIs and assign a business owner. Days 31 to 60: write them as versioned contracts in your semantic layer, for example Fabric IQ in Microsoft Fabric. Days 61 to 90: connect an agent and evaluate it with real business questions. |

## Related

- [Driver contract template](../../templates/driver-contract.md): the same idea applied to modernization drivers (objectives, rules, why now, constraints, weights)
