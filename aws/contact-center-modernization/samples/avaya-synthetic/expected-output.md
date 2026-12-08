# Expected output from the scan agent

These records are synthetic. They follow the format of Avaya Communication Manager and CMS output so the scan agent can practice every rule in its prompt. Assume the driver contract sets a traffic threshold above 3 calls in 90 days.

## Input files

| File | Command or report | Records |
|---|---|---|
| `list-vdn.txt` | `list vdn` | 3 VDNs |
| `list-hunt-group.txt` | `list hunt-group` | 4 skills |
| `agents.txt` | `display agent-loginID`, summarized | 3 agents |
| `display-vector-10.txt` | `display vector 10` | 1 vector |
| `display-vector-20.txt` | `display vector 20` | 1 vector |
| `cms-vdn-90d.csv` | CMS report by VDN, last 90 days | 3 rows |

## What the agent should find

| Finding | Source | What the agent proposes |
|---|---|---|
| VDN 5300 | CMS: 3 calls in 90 days | RETIREMENT CANDIDATE. Vector 30 is not in the exports, so it is also listed as missing data. |
| Vector 10 | `display vector 10` | Draft contact flow: hours check, a two-option menu or an Amazon Lex intent, two queues. Question for the business: is 6pm to 8am still the closing time? |
| Vector 20, step 01 | `adjunct routing` through AES | GAP: no direct equivalent. Maps to an AWS Lambda call to the CRM. Dependency: vector 20 needs the CRM integration. |
| Vector 20, steps 03 to 05 | Overdue balance goes to skill 22, top priority | Question for the business: who owns this rule? The answer goes into the driver contract. |
| Vector 20, step 07 | `route-to number 5999` | Missing data: 5999 is not in the exports. Flagged, not guessed. |
| Agents 7001 to 7003 | Skill combinations and levels | Three routing profiles: Billing + Payments, Payments, Collections + Billing. Level equivalence is a PROPOSAL FOR A BUSINESS DECISION. |

## Checks

- Each of the 3 agents is in exactly one profile.
- VDNs 5100 and 5200 have traffic and each has a draft contact flow.
- The summary totals (3 VDNs, 4 skills, 3 agents, 2 vectors exported, 1 vector missing) match the tables.
