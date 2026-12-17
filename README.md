# NovaPay — AI-Agent-Driven Infrastructure Assessment on AWS

**Role:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · AI agents · AWS Systems Manager ·
CloudWatch · Linux · Git/GitHub

![Solution architecture](architecture.png)

## The problem
A payments platform deployed in my own AWS account, in an engagement based on a real fintech scenario: a serverless app (API Gateway,
Lambda, DynamoDB, S3) plus one legacy EC2 server that pays the merchants every evening. No documentation, no inventory,
and the previous admin was gone. The ask from the engineering lead: "Tell me what we have."

## What I did
- Directed a team of AI agents (Claude Code), each defined as a file in `.claude/agents/`, and wrote the agent's
  memory (`CLAUDE.md`) with the rules: read-only, never print a secret, plan first and wait for my OK.
- Had the `infra-engineer` agent assess the legacy server through AWS Systems Manager (SSM Run Command: no passwords,
  no SSH keys) and the serverless side in CloudWatch (Lambda metrics, logs, alarms).
- Reviewed every plan before approving it, and checked every finding myself.
- Had a second, independent `security-reviewer` agent review the runbook.

## Results
- **6 operational risks found** and each one matched to a row of the platform's status page:

| # | Risk | Evidence | Impact |
|---|---|---|---|
| 1 | Disk 93% full (a debug log that never stops) | `df -h` through SSM | When it fills, the payouts stop |
| 2 | Payouts job scheduled twice | two timers in `/etc/cron.d` | Merchants paid twice: [$ amount] over [N] evenings |
| 3 | SSH open to the internet with root login, and an old admin page on port 8081 with a default password | security group + `sshd` settings | Anyone could try to get in, or change where payouts go |
| 4 | Backups stopped [N] days ago, and none ever left the server | backup folder + empty backups bucket | No way to recover the data |
| 5 | The API has no alarm | CloudWatch alarms | If checkout breaks, nobody is told |

- **Incident runbook:** `RUNBOOK.md`, one card per risk (symptom, how to confirm, safe fix, how to verify, who to call),
  validated by a second, independent security-review agent.
- **Prioritized remediation plan:** `FINDINGS.md`, one page for the engineering lead, ordered by risk, in business terms
  (money, customers, data).

## Evidence
| What it shows | Screenshot |
|---|---|
| The agent's plan and my approval | ![plan](01-plan-and-go-01.png) ![plan](01-plan-and-go-02.png)|
| The agents and CLAUDE.md in the repo | ![agents](02-agents-and-claud-md-01.png) ![agents](02-agents-and-claud-md-02.png)|
| The read-only commands on the legacy server through SSM | ![ssm](03-ssm-command-inventory-md.png) |
| The inventory and a runbook card | ![runbook](05-inventory-md-github.png) ![runbook](05-runbook-md-github.png)|
| The findings next to the status page | ![findings](06-findings-md-novapay-status-page.png) |

## How it works
1. The platform runs in my AWS account (one CloudFormation stack).
2. The agent gets its own limited AWS identity, read-only.
3. I give the `infra-engineer` agent the assessment, review its plan, then approve it.
4. I review the inventory, the runbook, and the findings, and commit them.

## What I learned
- In this exercise, one thing that is important when directing AI is to: give the context and the resources, be clear about what you are expecting the AI and the agents to be able to do, give the guidelines and the restrictions that you want them to have, so they don't have too much power when performing things, and always plan and wait for your approval.
- Your experience is going to be important here because you will be able to review and understand what the agent is proposing based on your role and the agent's role that you set up. 
-  Some of the solutions have a legacy server. Some solutions may not require a full server in their architecture, but in this case, they do. It also requires reviewing the server's security and health, which will be important for the proper functioning of the application. Having the agent go through this server and compile the findings also helps you create the runbook, which outlines how you plan to resolve the issues you are finding. The agent and the AI came up with them and have them ready for you, along with all the comments for you to review and have approved by the server owner. 

---
[John Berrocal] · [[LinkedIn](https://www.linkedin.com/in/johnstevebh/)] · [[Medium](https://www.medium.com/)]]

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
