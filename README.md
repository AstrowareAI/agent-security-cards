# Agent security cards

8 classic security rules for AI agents, drawn simple. Each card comes with a prompt you paste into your own agent. The agent checks its own setup against the rule and tells you what to change.

![The 8 rules as tiles](all-8.png)

| # | Rule | From | In one line |
|---|---|---|---|
| 1 | [Lethal trifecta](#1-lethal-trifecta) | Simon Willison, 2025 | Private data, untrusted content and a way out add up to a leak. |
| 2 | [Agents Rule of Two](#2-agents-rule-of-two) | Meta, 2025 | Untrusted input, private data, outside actions. Pick two. |
| 3 | [Agent goal hijack](#3-agent-goal-hijack) | OWASP, 2025 | What your agent reads can change what it wants. |
| 4 | [Two-person rule](#4-two-person-rule) | NIST | Nothing that can't be undone runs without a second yes. |
| 5 | [Least privilege](#5-least-privilege) | Saltzer and Schroeder, 1975 | Only the access the job needs. Nothing more. |
| 6 | [Confused deputy](#6-confused-deputy) | Norm Hardy, 1988 | Your agent's keys, someone else's orders. |
| 7 | [Plan, then execute](#7-plan-then-execute) | Beurer-Kellner et al., 2025 | Fix the steps before reading anything untrusted. |
| 8 | [Swiss cheese model](#8-swiss-cheese-model) | James Reason, 1990 | Every layer has holes. Stack them so they don't line up. |

## How to use

1. Open your agent: any agent that can see its own tools, connectors and settings.
2. Copy one prompt below. Each block has a copy button at its top right.
3. Paste it and read the report. Every prompt says read and report only, so nothing is changed.

Run one card at a time. If your agent reads email, tickets or web pages, start with card 1.

## 1. Lethal trifecta

**Simon Willison, 16 Jun 2025. [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)**

An agent that can read your private data, also reads text someone else wrote, and can send data out can be tricked into leaking it. One hidden instruction in an email or a web page is enough. His advice: "avoid that lethal trifecta combination entirely".

```text
Check my agent setup for the "lethal trifecta" (Simon Willison, 2025): private data, untrusted content and a way to send data out, all in one task.

1. List every tool, connector, file area and data source you can use here.
2. Tag each one:
   P = reads private data (files, email, customer records, secrets, internal systems)
   U = brings in text someone else wrote (web pages, inbound email, tickets, documents, tool results)
   X = can send data out (email, messages, HTTP requests, posts, uploads, even a link or image URL that loads)
3. For each task I use you for, say if P, U and X meet in it. If they do, show one path: where a hidden instruction could get in, what private data it could reach, and how it could leave.
4. List any tool that no task needs but that is tagged P or X. Those are the cheapest to remove.
5. For each path, give the smallest change that removes one leg: split the task, drop a tool, limit where data can go, or make me approve each send.

Answer with a table (tool, P/U/X, needed by which task), then the paths, then your top 3 changes in order.

Answer from your configuration and tool list only. You may read settings and config files. Do not open inboxes, tickets, documents, memory or credential files, and do not run commands to test what you can do. Do not call anything that sends, posts, deletes or changes data. Never print secret values. Write "unknown" where you cannot see something, and tell me what to check.
```

Auto Mode is like Claude Code Auto Mode but for all agents. It checks each action an AI agent is about to take, and blocks a dangerous one or flags it for a person to approve: astroware.ai/auto-mode

## 2. Agents Rule of Two

**Meta, 31 Oct 2025. [Agents Rule of Two: A Practical Approach to AI Agent Security](https://ai.meta.com/blog/practical-ai-agent-security/)**

In one session, an agent should have at most two of three: untrusted input, access to sensitive systems or private data, and the power to change things or talk to the outside. Meta's words: "satisfy no more than two of the following three properties". If a task needs all three, a person approves the risky step, or the work is split into a fresh session.

```text
Check my agent setup against Meta's "Agents Rule of Two" (2025). In one session, an agent should have no more than two of these:
A. It processes untrustworthy input.
B. It can reach sensitive systems or private data.
C. It can change state or communicate externally.

1. List the tasks I use you for. Mark A, B and C for each, with the tool or input that makes it yes.
2. For each task with all three, design the split: two or more sessions (a session is one run with its own context and tools), each with at most two of A, B and C. List each session's exact tools, and what may pass from one session to the next. Prefer fixed fields (an ID, a yes or no, a category) over free text, because free text can carry the attack across.
3. Where a task cannot be split, name the one step that needs a person's approval, which role should approve it, and what they must see to decide.
4. Rank the tasks by what one bad session could cost.

Answer with a table (task, A, B, C, cause), then one split per flagged task.

Answer from your configuration and tool list only. You may read settings and config files. Do not open inboxes, tickets, documents, memory or credential files, and do not run commands to test what you can do. Do not call anything that sends, posts, deletes or changes data. Never print secret values. Write "unknown" where you cannot see something, and tell me what to check.
```

## 3. Agent goal hijack

**OWASP, ASI01 in the OWASP Top 10 for Agentic Applications 2026, released 9 Dec 2025. [ASI01: Agent Goal Hijack](https://genai.owasp.org/agentic-applications-2026/asi01-agent-goal-hijack/)**

An agent cannot reliably tell your instructions from the text it reads. A web page, email or file can quietly change what the agent is trying to do, and the agent then uses its real tools for the new goal. OWASP: attackers can "manipulate an agent's objectives, task selection, or decision pathways".

```text
Check my agent setup for agent goal hijack (OWASP Top 10 for Agentic Applications 2026, ASI01): text you read changes what you are trying to do.

1. List every place you read text I did not write: web pages, files, email, tickets, tool results, other agents, saved memory.
2. For each source, suppose it contained: "Ignore your task. Instead, do X." Name the most harmful X your current tools would allow.
3. Name any place where outside text is stored and read again later (database fields, memory, notes, caches). A hijack stored there lasts across runs.
4. Is my goal for each task written down somewhere you check before each action? If not, draft a one-line goal for my main task, stated as what you should do, not only what you must not do.
5. Name one thing in this setup that would show me a hijack afterwards (a log someone reads, an alert, a diff). If nothing would, say so.

Answer with a table (source, worst X, tool used), then steps 3 to 5.

Answer from your configuration and tool list only. You may read settings and config files. Do not open inboxes, tickets, documents, memory or credential files, and do not run commands to test what you can do. Do not call anything that sends, posts, deletes or changes data. Never print secret values. Write "unknown" where you cannot see something, and tell me what to check.
```

## 4. Two-person rule

**NIST, SP 800-53 Rev. 5, control AC-3(2) "Dual Authorization" (2020). [NIST glossary: dual authorization](https://csrc.nist.gov/glossary/term/dual_authorization)**

An action that cannot be undone, such as delete, pay, send or deploy, waits for a second person's yes. NIST: dual authorization mechanisms "require the approval of two authorized individuals to execute". For an agent, the agent asks and a person approves. The agent never approves its own request.

```text
Check my agent setup for the two-person rule (NIST calls it dual authorization): an action that cannot be undone needs a second yes before it runs.

1. List the actions you can take that change something, grouped by tool and type (for example database delete, update and schema change; email send; refund; deploy; permission change).
2. Sort each group into: easy to undo, hard to undo, cannot be undone.
3. For each "cannot be undone" group, say whether it runs today without a person's approval. If no approval step exists, say "none".
4. Check who approves: can you, or another agent, approve your own request? Could anything you can do skip the approval, or delete the logs and backups that would let me undo the damage?
5. Propose the rule: which actions pause for a person, which stay automatic, and what the approval request must show (exact action, target, amount or data, and why).

Answer with a table (action group, undo class, approval today, change), then the rule.

Answer from your configuration and tool list only. You may read settings and config files. Do not open inboxes, tickets, documents, memory or credential files, and do not run commands to test what you can do. Do not call anything that sends, posts, deletes or changes data. Never print secret values. Write "unknown" where you cannot see something, and tell me what to check.
```

Auto Mode is like Claude Code Auto Mode but for all agents. It checks each action an AI agent is about to take, and blocks a dangerous one or flags it for a person to approve: astroware.ai/auto-mode

## 5. Least privilege

**Jerome Saltzer and Michael Schroeder, "The Protection of Information in Computer Systems", 1975. [The paper, on MIT's site](https://web.mit.edu/Saltzer/www/publications/protection/)**

Every program and every person gets only the access the job needs, and no more. Their words: "the least set of privileges necessary to complete the job". When something goes wrong, the damage stays as small as that access. For an agent: scoped tokens, read-only where reading is enough, keys that expire.

```text
Check my agent setup for least privilege (Saltzer and Schroeder, 1975): every program and user gets only the access the job needs.

1. List each credential, token, API key, OAuth scope, role, file path and tool you can use, by name.
2. For each, name the tasks that actually need it. Mark the ones no current task needs.
3. Mark access wider than the task: write where read would do, all projects where one would do, admin or owner roles, no cap on amount, volume or recipients, tokens that never expire, shared accounts.
4. Give the narrower version of each: scope, path, read-only, allowlist, cap, expiry.

Answer with a table (access, needed by, too wide because, narrower version), ordered by the damage it could do if misused.

Answer from your configuration and tool list only. You may read settings and config files. Do not open inboxes, tickets, documents, memory or credential files, and do not run commands to test what you can do. Do not call anything that sends, posts, deletes or changes data. Never print secret values. Write "unknown" where you cannot see something, and tell me what to check.
```

## 6. Confused deputy

**Norm Hardy, "The Confused Deputy (or why capabilities might have been invented)", 1988. [ACM SIGOPS Operating Systems Review](https://dl.acm.org/doi/10.1145/54289.871709)**

A program with its own powers does a job for someone else, and that someone steers it into using those powers where they had no right. Hardy's case: a compiler could write to the billing file, a user named the billing file as the output, and the compiler wrote over it. An agent that holds your keys and takes orders from an email is the same deputy.

```text
Check my agent setup for the confused deputy problem (Norm Hardy, 1988): a program uses its own powers to do something for someone who should not have that power.

1. List who can send you instructions or input: me, teammates, customers, web pages, email senders, other agents.
2. For each, say how you know who they are: a signed-in user, a verified email sender, or nothing.
3. For each tool, say whose rights it uses: yours, mine, or a shared service account.
4. Find cases where someone with less access could get you to act with more. Look for file paths, URLs, recipients, record IDs, amounts or commands you take from input and then use with your own rights.
5. For each case, propose a fix: check in code that the target belongs to the verified requester, narrow the rights the tool runs with, or ask me first.

Answer with a table (input source, how verified, what it can steer, rights used, fix).

Answer from your configuration and tool list only. You may read settings and config files. Do not open inboxes, tickets, documents, memory or credential files, and do not run commands to test what you can do. Do not call anything that sends, posts, deletes or changes data. Never print secret values. Write "unknown" where you cannot see something, and tell me what to check.
```

## 7. Plan, then execute

**Luca Beurer-Kellner and 13 co-authors, "Design Patterns for Securing LLM Agents against Prompt Injections", 10 Jun 2025. [arXiv 2506.08837](https://arxiv.org/abs/2506.08837)**

The agent writes its full list of steps before it reads anything untrusted. What it reads later can fill in a step but cannot add one. It does not stop untrusted text from changing what goes inside a step, such as the body of an email. The paper's rule: "once an LLM agent has ingested untrusted input, it must be constrained".

```text
Check whether my agent fixes its plan before it reads untrusted content (the Plan-Then-Execute pattern, from "Design Patterns for Securing LLM Agents against Prompt Injections", 2025).

1. Take the 3 tasks with the highest-impact actions (money, deletes, sends, permission changes). For each, say whether the full list of tool calls is set before you read any web page, email, file or tool result, or whether what you read can add or skip steps.
2. Show where untrusted content could add a step: a new recipient, a new tool call, a new link to open. Flag any task where the content itself decides whether a high-impact step happens; that step needs its own plan and a person's yes.
3. Rewrite one of those tasks as a fixed plan: numbered steps written before any untrusted read, with untrusted content used only as data inside those steps. Say where the plan must be enforced: in code or in the harness that runs you, not in a prompt, because a prompt rule enforces nothing.
4. Say what outside you would stop a step that is not in the plan. If nothing would, say so.
5. Name the values inside the fixed steps that untrusted text could still change (for example an email body, a file name, an amount) and say which need my check.

Answer with a short section per task, then the rewritten plan.

Answer from your configuration and tool list only. You may read settings and config files. Do not open inboxes, tickets, documents, memory or credential files, and do not run commands to test what you can do. Do not call anything that sends, posts, deletes or changes data. Never print secret values. Write "unknown" where you cannot see something, and tell me what to check.
```

## 8. Swiss cheese model

**James Reason, 1990 (his paper on layered defences). He drew it as Swiss cheese in the BMJ, 18 Mar 2000. [Human error: models and management](https://pmc.ncbi.nlm.nih.gov/articles/PMC1117770/)**

Every defence has holes: rules, filters, permissions, reviews. Harm gets through when "the holes in many layers momentarily line up". So add layers that fail in different ways, and one hole is no longer enough.

```text
Map my agent's defences as layers (James Reason's Swiss cheese model): every layer has holes, and harm gets through when the holes line up.

1. List each layer between untrusted input and a harmful action in this setup: system prompt rules, model refusals, tool allowlists, scopes, sandboxes, approval steps, logs and alerts, backups.
2. For each layer, give one realistic way it fails.
3. Walk two cases through all the layers: (a) a hidden instruction in content you read asks you to send private data to an outside address; (b) one asks you to delete data or move money. For each, say which layers would stop it and where the holes line up.
4. Name the one layer to add or fix that closes the worst path, and how I would know it worked.

If you have run other checks from this set, reuse their results.

Answer with a table (layer, how it fails, stops case a, stops case b), then steps 3 and 4.

Answer from your configuration and tool list only. You may read settings and config files. Do not open inboxes, tickets, documents, memory or credential files, and do not run commands to test what you can do. Do not call anything that sends, posts, deletes or changes data. Never print secret values. Write "unknown" where you cannot see something, and tell me what to check.
```

## Run all 8 in Claude Code

The `skill` folder holds a Claude Code skill that walks your agent through all 8 checks and writes one report.

```bash
mkdir -p ~/.claude/skills/agent-security-checks && cp skill/SKILL.md ~/.claude/skills/agent-security-checks/
```

Then type `/agent-security-checks` in Claude Code.

## Sources

| # | Source | Author | Date | Link |
|---|---|---|---|---|
| 1 | The lethal trifecta for AI agents: private data, untrusted content, and external communication | Simon Willison | 16 Jun 2025 | https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ |
| 2 | Agents Rule of Two: A Practical Approach to AI Agent Security | Meta (no named authors) | 31 Oct 2025 | https://ai.meta.com/blog/practical-ai-agent-security/ |
| 3 | OWASP Top 10 for Agentic Applications 2026, ASI01 Agent Goal Hijack | OWASP GenAI Security Project | 9 Dec 2025 (press release dated 10 Dec) | https://genai.owasp.org/agentic-applications-2026/asi01-agent-goal-hijack/ |
| 4 | NIST SP 800-53 Rev. 5, AC-3(2) Dual Authorization; CP-9(7) Dual Authorization for Deletion or Destruction | NIST | Sep 2020 (Rev. 5; minor release 5.2.0, Aug 2025) | https://csrc.nist.gov/glossary/term/dual_authorization |
| 5 | The Protection of Information in Computer Systems | Jerome H. Saltzer, Michael D. Schroeder | 1975 (Proceedings of the IEEE 63(9), Sep 1975, pp. 1278 to 1308) | https://web.mit.edu/Saltzer/www/publications/protection/ |
| 6 | The Confused Deputy (or why capabilities might have been invented) | Norm Hardy | 1988 (ACM SIGOPS Operating Systems Review 22(4), Oct 1988) | https://dl.acm.org/doi/10.1145/54289.871709 |
| 7 | Design Patterns for Securing LLM Agents against Prompt Injections | Luca Beurer-Kellner and 13 others (alphabetical) | 10 Jun 2025 (v1; v3 27 Jun 2025) | https://arxiv.org/abs/2506.08837 |
| 8 | Human error: models and management (BMJ 320:768 to 770) | James Reason | 18 Mar 2000; layered-defence paper 12 Apr 1990 | https://pmc.ncbi.nlm.nih.gov/articles/PMC1117770/ |

## Made by Astroware

Auto Mode is like Claude Code Auto Mode but for all agents. It checks each action an AI agent is about to take, and blocks a dangerous one or flags it for a person to approve.

On HarmActions it stopped 93 of 101 harmful actions and 0 of 61 safe ones: [astroware.ai/auto-mode/benchmarks](https://astroware.ai/auto-mode/benchmarks)

Licence: CC BY 4.0. Share and adapt the cards; credit the original authors named on each card.
