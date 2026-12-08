# Diagrams

Both diagrams render directly on GitHub. The designed versions are in the playbook PDFs.

## The method

```mermaid
flowchart TB
    S1["1. AI scan<br/>Avaya exports, read-only<br/>Architect approves"]
    S2["2. Driver contracts<br/>Owned, approved, versioned<br/>Signature 1: sponsor"]
    S3["3. Rationalization<br/>An agent proposes one R per component<br/>Architect approves, adjusts or rejects"]
    S4["4. Target architecture<br/>An agent designs it from AWS references<br/>Architect validates"]
    P1["Approval 1<br/>Signature 2: plan with the pilot as phase 1"]
    PI["Pilot<br/>One line of business, real hours measured"]
    P2["Approval 2<br/>Signature 3: plan recalibrated with real hours"]
    W["Waves"]
    S1 --> S3
    S2 --> S3
    S3 --> S4
    S4 -. "back to 3 on a clash" .-> S3
    S4 --> P1 --> PI --> P2 --> W
```

## C4 level 2: reference containers on AWS

Dashed borders in the PDF mark what retires at the end of the migration: Avaya and the external voice transfer connector.

```mermaid
flowchart TB
    AG["Agents and supervisors<br/>[Person]"]
    CA["Carrier<br/>[External system]<br/>Local and toll-free numbers"]
    AV["Avaya, temporary<br/>[External system]<br/>Until the closing wave"]
    subgraph AWS["AWS, chosen Region, client account"]
        WS["Agent workspace<br/>[Web, Connect Customer]"]
        CC["Connect Customer<br/>[Contact flows and queues]<br/>Routes voice and chat"]
        EVT["External voice transfer<br/>[SIP connector]<br/>Sends what has not migrated"]
        LEX["Amazon Lex V2 bots<br/>[Lex V2 + Polly]"]
        LAM["Integration service<br/>[AWS Lambda]"]
        CL["Contact Lens and AI<br/>[Analytics and agent assist]"]
        DATA["Data and reports<br/>[S3, Athena, QuickSight]<br/>Recordings and CMS archive"]
    end
    CRM["CRM<br/>[External system]"]
    ERP["ERP or core<br/>[External system]"]
    WFM["Current QM and WFM<br/>[External system]<br/>If it is retained"]
    AG --> WS
    CA -- SIP --> CC
    WS --> CC
    CC --> EVT
    EVT -. "voice, no public network" .-> AV
    CC -- invokes --> LEX
    CC --> LAM
    CC --> CL
    LEX --> LAM
    LAM -- API --> CRM
    LAM -- API --> ERP
    CL --> DATA
    DATA -- recordings --> WFM
```
