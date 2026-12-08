# Contact Center Modernization with AI: From Avaya to Amazon Connect Customer

A repeatable method to migrate an on-premises Avaya contact center to Amazon Connect Customer (formerly Amazon Connect). AI scans the technical side, the business sets the priorities, and every step has a human approval before the next.

**AI prepares. The architect validates. The business signs.**

[Leer en español](README.es.md)

## What's in this repository

| Folder | What you get |
|---|---|
| [`playbook/`](playbook/) | The full playbook as a PDF, in English and Spanish (20 pages each) |
| [`prompts/`](prompts/) | The scan agent prompt, ready to adapt to each client |
| [`samples/avaya-synthetic/`](samples/avaya-synthetic/) | Synthetic Avaya exports (VDNs, skills, agents, vectors, CMS volumes) and the output the scan agent should return |
| [`templates/driver-contract.md`](../../templates/driver-contract.md) | A driver contract template for the business |
| [`diagrams/`](diagrams/) | The method and the C4 level 2 reference architecture, as Mermaid diagrams that render on GitHub |

## The method in five stages

```mermaid
flowchart TB
    S1["1. AI scan<br/>Avaya exports, read-only"]
    S2["2. Driver contracts<br/>Owned, approved, versioned<br/>Signature 1"]
    S3["3. Rationalization<br/>An agent proposes one R per component"]
    S4["4. Target architecture<br/>An agent designs it from AWS references"]
    S5["5. Plan and pilot<br/>Signatures 2 and 3: before and after the pilot"]
    S1 --> S3
    S2 --> S3
    S3 --> S4
    S4 -. "back to 3 on a clash" .-> S3
    S4 --> S5
```

1. **AI scan.** Agents read read-only exports from Communication Manager, Experience Portal, CMS and AES. What no scan can read (why each rule exists, who owns it) comes from stage 2.
2. **Driver contracts.** Objectives, rules, why now, constraints, weighted priorities and stakeholders. Each contract has an owner, an approval and a version, like an API contract for the business. The sponsor signs.
3. **Rationalization.** An agent combines the scan, the contracts and decision rules per R, and proposes one R per component. The architect approves, adjusts or rejects each one.
4. **Target architecture.** A second agent designs the target from one of the coexistence architectures in the AWS guide, documented in C4.
5. **Plan and pilot.** One real line of business is migrated end to end. The plan is approved before and after the pilot, then the rest migrates in waves.

## Try the scan agent without an AWS account

1. Open [`prompts/scan-agent.md`](prompts/scan-agent.md) and paste it into the AI assistant of your choice.
2. Give it the files in [`samples/avaya-synthetic/`](samples/avaya-synthetic/) as inputs.
3. Compare its answer with [`expected-output.md`](samples/avaya-synthetic/expected-output.md): a retirement candidate, a draft contact flow, a gap, a dependency, a question for the business and a missing data point.

To build what the agents propose, AWS Builder Center offers free 8-hour sandboxes for selected Amazon Connect Customer workshops.

## Built on the AWS guide, not instead of it

This playbook takes the [AWS Prescriptive Guidance for migrating Avaya to Amazon Connect and Amazon Lex](https://docs.aws.amazon.com/prescriptive-guidance/latest/migrate-avaya-to-connect-lex/introduction.html) as its foundation. It updates it with later capabilities such as [external voice transfer](https://docs.aws.amazon.com/connect/latest/adminguide/external-voice-transfer.html), and completes it with an AI-assisted assessment, driver contracts, traceable rationalization and a measured pilot.

All sample data in this repository is synthetic. No client data is included.

## License

- Playbook, prompts, templates and diagrams: [CC BY 4.0](../../LICENSE.md). You can use and adapt them if you credit the author.
- Sample files in `samples/`: [MIT](samples/LICENSE).

Amazon Connect, Amazon Lex and the other AWS services named are trademarks of Amazon.com, Inc. or its affiliates. Avaya and its product names are trademarks of Avaya LLC. This playbook is an independent method and is not endorsed by either company.

## Author

**Rony Vargas Miranda**, Solutions Architect and Cloud Specialist working on application modernization, data and AI.
[linkedin.com/in/ronyangelvargas](https://www.linkedin.com/in/ronyangelvargas)
