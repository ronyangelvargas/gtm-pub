# AWS gives you the technical route. Here's what you need to walk it.

| Field | Value |
|---|---|
| Published | December 10, 2026 |
| Platform | LinkedIn |
| Language | English |
| Format | Document carousel, 13 slides, 1080 x 1350 px, PDF |
| Carousel | [carousel-en.pdf](carousel-en.pdf) |
| Post on LinkedIn | https://lnkd.in/p/e9v89PFQ |
| Document title on LinkedIn | AWS gives you the route: Avaya to Amazon Connect Customer |
| Document description | Part 2 of 2. A 5-stage method to walk AWS's route from an Avaya contact center to Amazon Connect Customer: an AI scan of the Avaya exports, driver contracts with the business, a rationalization agent that proposes one R per component, an architecture agent that lands it in C4 on AWS, and a measured pilot with two approvals. Ends with a 3-question test before you migrate. |
| Series | Part 2 of 2. Part 1, Dec 7: [First, automate the business drivers. Then the code.](../first-automate-the-business-drivers/) |
| Topic | A method to walk the AWS route from an Avaya contact center to Amazon Connect Customer: AI scan, driver contracts, rationalization agent, architecture agent and a measured pilot |
| Audience | Contact center and cloud architects, pre-sales consultants and sponsors planning an Avaya exit; architects and leaders at AWS who evaluate how the author thinks |
| Hashtags | #AmazonConnect #ContactCenter #AWS #AgenticAI #AppModernization |
| Full playbook | [aws/contact-center-modernization](../../../aws/contact-center-modernization/), English and Spanish, 20 pages each |

## The carousel, slide by slide

| Slide | Content |
|---|---|
| 1 | Cover: "Part 2 of 2" and a route from Avaya to Amazon Connect Customer with five stops |
| 2 | What AI can read (8 sources: routing, agents, IVR flows, prompts, integrations, numbers and trunks, CMS usage, recordings) versus what only people know |
| 3 | Built on their work, not instead of it: Foundation, Update and Complete, plus the evidence from Avaya's AI tests |
| 4 | The method in one view: two inputs in parallel and three business signatures |
| 5 | Stage 01: the AI scan |
| 6 | Stage 02: driver contracts, with contact center examples |
| 7 | Stage 03: the rationalization agent, the R per component and the Voice ID gap |
| 8 | Stage 04: the architecture agent and the coexistence architectures |
| 9 | C4 level 2: where it lands, containers on AWS |
| 10 | Stage 05: the pilot, the two approvals and the build order |
| 11 | Same process, different domain: the WMS on Azure versus the contact center on AWS |
| 12 | The 3-question test |
| 13 | Close and signature |

## Post

AWS gives you the technical route to migrate an Avaya contact center to Amazon Connect Customer (formerly Amazon Connect).
Here's what you need to walk it.

On Monday I wrote that the first thing to automate isn't the code. It's the business drivers, written as contracts with an owner, an approval and a version. This is part 2: the same method, applied to a contact center migration on AWS.

The route assumes you already know why every routing rule exists. Most teams don't. Years of vectors, VDNs and IVRs that nobody documented. An AI scan reads the configuration. It can't read why each rule exists, or who owns it.

So I built a playbook on top of AWS's official guide. It takes the guide's principles and coexistence architectures as the foundation, updates them with newer capabilities like external voice transfer, and completes them with what execution needs:

01 AI scan of the Avaya exports: draft contact flows and routing profiles.
02 Driver contracts, in parallel: the business signs what the agents will read.
03 A rationalization agent proposes one of the 7 Rs per component, from the scan, the contracts and a decision rule per R.
04 A second agent designs the target architecture in C4, starting from the coexistence architectures in the AWS guide.
05 A measured pilot on one line of business, with the plan approved before and after it.

AI prepares. The architect validates every step. The business signs three times.

The process isn't new to me. As a modernization advisor, I ran AI-assisted assessments where agents proposed a strategy per component and the client approved the plan. I'm applying the same process to my custom .NET WMS. The contact center is a new domain. What repeats is the process, not the cloud.

Before you migrate, can you answer these 3?
1. Why does each routing rule exist, and who owns it?
2. How much does continuity weigh against cost, speed and new capabilities?
3. Which line of business goes first, and how will you measure it?

How many can your team answer today? Reply 0 to 3.

Full playbook, in English and Spanish: Featured section of my profile.

Real projects. Real lessons. More to come.

#AmazonConnect #ContactCenter #AWS #AgenticAI #AppModernization

## First comment

Full playbook, in English and Spanish: https://www.linkedin.com/in/ronyangelvargas/details/featured/

Try the scan agent yourself, no AWS account needed: the prompt, synthetic Avaya exports and the expected output are on GitHub: https://github.com/ronyangelvargas/gtm-pub/tree/main/aws/contact-center-modernization

Sources:
AWS Prescriptive Guidance, Migrating an on-premises Avaya contact center to Amazon Connect and Amazon Lex: https://docs.aws.amazon.com/prescriptive-guidance/latest/migrate-avaya-to-connect-lex/introduction.html
Amazon Connect external voice transfers (Dec 2024): https://aws.amazon.com/about-aws/whats-new/2024/12/amazon-connect-external-voice-transfers
Amazon Connect Customer API reference, Voice ID end of support (May 20, 2026): https://docs.aws.amazon.com/connect/latest/APIReference/Welcome.html
Avaya, How Avaya Uses AI to Modernize Contact Center Workflows (35 CM vectors converted, 30 scored A+): https://www.avaya.com/en/blogs/ai-assisted-contact-center-modernization/

Part 1, Monday's post on business drivers as contracts, is on my profile.
