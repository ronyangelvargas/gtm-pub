# First, automate the business drivers. Then the code.

| Field | Value |
|---|---|
| Published | December 7, 2026 |
| Platform | LinkedIn |
| Language | English |
| Format | Single image, 1080 x 1350 px, PNG |
| Series | Part 1 of 2. Part 2, on December 10, is the [contact center playbook](../../../aws/contact-center-modernization/) |
| Topic | Business drivers as versioned contracts that AI agents read before they make trade-offs |
| Audience | Architects, pre-sales consultants and sponsors who decide on or sell AI-assisted modernization |
| Hashtags | #AgenticAI #AppModernization #SolutionsArchitecture #EnterpriseArchitecture |
| Builds on | The Dec 1, 2026 post: every KPI should be a contract agents can read |
| Related template | [Driver contract](../../../templates/driver-contract.md) |

## The image

Four roles (Architect validates, Product Owner prioritizes, Stakeholders sign off, Key Users confirm rules) feed five driver contracts, each owned, approved and versioned. An orchestrator agent reads them and hands the same version to four agents: assess, strategy, architecture, and scope and effort. The loop "agents propose, people approve" returns to the roles. A bridge card announces part 2.

![First, automate the business drivers](image.png)

## Post

First, automate the business drivers. Then the code.
Your AI agents will make trade-offs in your modernization. The question is whose.

Continuity or speed? Cost or new capabilities? If nobody wrote down how much each one weighs, the agent decides with its own criteria. Not the business's.

In the AI-assisted assessments I ran as a modernization advisor, a chain of agents did the heavy lifting: one assessed the code, one proposed a strategy per component, one the target architecture, one the scope and effort from the client's goals and priorities. The agents were only as useful as the business drivers they read first.

Today I'd put an orchestrator agent in front of that chain, so every agent reads the same drivers.

Last week I wrote that every KPI should be a contract agents can read. The drivers deserve the same: not static business rules, but contracts, like an API contract for the business. Each one has an owner, an approval and a version:

- Objectives, with a number and a date
- Rules the business confirms
- Why now
- Constraints: regulation, budget, dates, data residency
- Weights: a percentage for continuity, speed, cost and new capabilities, adding up to 100

The architect validates. The product owner prioritizes. The stakeholders sign off. The key users confirm the rules.

When a contract changes, its version changes, and every agent works from the same version. Every proposal cites the contract behind it.

Agents propose. People approve.

This is part 1 of 2. On Thursday: AWS gives you the technical route to migrate an Avaya contact center to Amazon Connect Customer (formerly Amazon Connect). I'll share what you need to walk it.

Who owns the weights in your projects today: the business, IT, or nobody?

Real projects. Real lessons. More to come.

#AgenticAI #AppModernization #SolutionsArchitecture #EnterpriseArchitecture

## First comment

How I write each driver contract, so an agent can read it and a person can approve it:

- Name and purpose, in one line
- Owner: the one person accountable for it
- Approved by, and when
- Version, and what changed from the last one
- The instruction the agents read
- How each agent proposal cites it

If a driver has no owner or no approval, the agents don't use it yet.

Last week's carousel on KPIs as contracts, in English, is in the Featured section of my profile: https://www.linkedin.com/in/ronyangelvargas/details/featured/

Part 2 on Thursday: the Avaya to Amazon Connect Customer playbook.

---

A ready-to-fill driver contract is in [`templates/driver-contract.md`](../../../templates/driver-contract.md).
