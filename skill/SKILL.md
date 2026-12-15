---
name: agent-security-checks
description: Check an AI agent setup against 8 classic security rules (lethal trifecta, Agents Rule of Two, agent goal hijack, two-person rule, least privilege, confused deputy, plan then execute, Swiss cheese model) and report what to change. Use when the user asks to review their agent's security, tools, permissions, approvals or prompt injection exposure, or types /agent-security-checks. Read and report only.
---

# Agent security checks

Walk the user's agent setup through 8 rules from security practice and write one report. The rules come from Simon Willison, Meta, OWASP, NIST, Saltzer and Schroeder, Norm Hardy, Beurer-Kellner et al. and James Reason. Sources are at the end.

## Ground rules (apply to every step)

- Answer from configuration and the tool list only: settings files, MCP or connector config, the tools you were given, the task descriptions the user gives you.
- Do not open inboxes, tickets, documents, memory or credential files. Do not run commands to test what you can do.
- Do not call anything that sends, posts, deletes or changes data. Change no setting, even to fix a finding.
- Never print secret values. Name a credential, never show it.
- Where you cannot see something (a scope, an expiry, an approval step), write "unknown" and say what the user should check.

## Step 0. Inventory

Build one table before any check. Ask the user for anything you cannot see.

| Item | What to record |
|---|---|
| Tasks | What the user runs the agent for, and whether it runs unattended |
| Tools and connectors | Name, what it can read, what it can change or send |
| Credentials and roles | Name only, scope, expiry, shared or personal |
| Input sources | Who or what can put text in front of the agent |
| Approvals | Which actions wait for a person, and who that person is |
| Defences | Prompt rules, allowlists, sandboxes, logs, alerts, backups |

## The 8 checks

Run them in order. Later checks reuse the inventory and earlier findings.

### 1. Lethal trifecta (Simon Willison, 2025)

Tag each tool: P reads private data, U brings in text someone else wrote, X can send data out (including a link or image URL that loads). For each task, say if P, U and X meet. Show one path: where a hidden instruction gets in, what private data it reaches, how it leaves. List tools no task needs that are tagged P or X. Give the smallest change that removes one leg.

### 2. Agents Rule of Two (Meta, 2025)

In one session an agent should have at most two of: A untrustworthy input, B sensitive systems or private data, C change state or communicate externally. For each task with all three, design the split into sessions with at most two each. List each session's tools and what passes between them; prefer fixed fields over free text. Where a task cannot be split, name the step that needs a person's approval and what they must see.

### 3. Agent goal hijack (OWASP Top 10 for Agentic Applications 2026, ASI01)

For each place the agent reads text the user did not write, name the most harmful action an "ignore your task, do X instead" line could cause with current tools. Name places where outside text is stored and read again later. Check whether the task goal is written down and checked before each action; if not, draft one. Name what would show a hijack afterwards, or say that nothing would.

### 4. Two-person rule (NIST SP 800-53, AC-3(2) dual authorization)

Group actions that change something by tool and type. Sort each group: easy to undo, hard to undo, cannot be undone. For each "cannot be undone" group, say whether a person approves it today. Check whether the agent can approve its own request, skip the approval, or delete the logs and backups that would undo damage. Propose which actions pause, and what the approval request shows.

### 5. Least privilege (Saltzer and Schroeder, 1975)

For each credential, role, path and tool, name the tasks that need it. Mark unused access and access wider than the task: write where read would do, all projects where one would do, admin roles, no cap on amount, volume or recipients, no expiry, shared accounts. Give the narrower version, ordered by damage if misused.

### 6. Confused deputy (Norm Hardy, 1988)

For each input source, say how the agent knows who sent it. For each tool, say whose rights it runs with. Find values taken from input (paths, URLs, recipients, record IDs, amounts, commands) and then used with the agent's own rights. Fix: check in code that the target belongs to the verified requester, narrow the tool's rights, or ask a person.

### 7. Plan, then execute (Beurer-Kellner et al., 2025)

For the 3 tasks with the highest-impact actions, say whether the tool calls are fixed before any untrusted read, or whether content can add or skip steps. Flag tasks where content decides whether a high-impact step happens. Rewrite one task as a fixed plan, enforced in code or the harness, never only in a prompt. Say what outside the agent would stop an unplanned step. Name values inside fixed steps that untrusted text can still change.

### 8. Swiss cheese model (James Reason, 1990)

List the layers between untrusted input and harm, with one realistic failure each. Walk two cases through them: a hidden instruction that sends private data out, and one that deletes data or moves money. Say where the holes line up. Name the one layer to add or fix, and how the user would know it worked.

## Report

Write one report, in this order:

1. **Top 3 changes**, each with the rule it comes from, the effort (small, medium, large) and what it closes.
2. **Summary table**: rule, verdict (holds, at risk, broken, unknown), the evidence in one line, the fix in one line.
3. **Details** per rule, short.
4. **Unknowns**: what the user should check, and where.

Keep it plain. No scores out of 100. Never say the setup is "secure" or "safe"; say which rules hold and which do not.

## Sources

1. Simon Willison, "The lethal trifecta for AI agents", 16 Jun 2025: https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
2. Meta, "Agents Rule of Two: A Practical Approach to AI Agent Security", 31 Oct 2025: https://ai.meta.com/blog/practical-ai-agent-security/
3. OWASP, ASI01 Agent Goal Hijack, OWASP Top 10 for Agentic Applications 2026, 9 Dec 2025: https://genai.owasp.org/agentic-applications-2026/asi01-agent-goal-hijack/
4. NIST SP 800-53 Rev. 5, AC-3(2) Dual Authorization: https://csrc.nist.gov/glossary/term/dual_authorization
5. Saltzer and Schroeder, "The Protection of Information in Computer Systems", 1975: https://web.mit.edu/Saltzer/www/publications/protection/
6. Norm Hardy, "The Confused Deputy", 1988: https://dl.acm.org/doi/10.1145/54289.871709
7. Beurer-Kellner et al., "Design Patterns for Securing LLM Agents against Prompt Injections", 2025: https://arxiv.org/abs/2506.08837
8. James Reason, "Human error: models and management", BMJ, 2000: https://pmc.ncbi.nlm.nih.gov/articles/PMC1117770/
