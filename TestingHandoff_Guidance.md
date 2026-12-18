# Testing Hand-off Guide

*Working draft v0.1 — December 18, 2026*

## Purpose

A repeatable way to test a feature end to end when part of the checking needs a person. The agent does every check it can, hands the owner a step-by-step checklist page for the rest, then goes back and verifies on the backend what the owner did.

Use it when a feature touches things only the owner can see or do: a real mailbox, a real phone, a dashboard behind the owner's sign-in, an admin page that opens only for the owner, or a judgement call such as wording, terms or the look of a screen.

## The workflow in five phases

### 1. Plan by scenario

Organize the test as **scenarios**: one thing a role (customer, staff, admin) does, from start to end. For each scenario record:

- what it proves, in one sentence;
- who checks it: the agent, the owner, or both;
- its status, with a date.

Keep one test plan document in the project repository as the plan of record. When a plan is reorganized, keep a column that maps old step numbers to the new scenarios, so that older references still resolve.

### 2. The agent does everything it can

- Run the automated suites, then drive the real flows through the API and a scripted browser on a development or test server.
- Use the external services' test modes (payments, email, text messages) and read their own records to confirm what happened.
- Read the server's logs and telemetry for errors during the run.
- **Make clean test data, one set per scenario**, so that one scenario's figures never mix with another's. Name test accounts after their scenario ("Marina Payouts", "Diego Disputes"). Before deleting old data, back it up and ask the owner.
- **Predict the exact result of each step the owner will take**: the figures, the sentences, which row appears where. The owner then checks for equality, not for plausibility.

### 3. Hand off only what needs a person

**Before handing a step over, look for a tool that lets the agent check it**: the service's API or command-line tool, a connector (MCP) to the service, or a connector to the mailbox the test writes to. Reading what happened is usually safe, even in production. An action that sends a real message, moves real money or changes a live account uses the service's test or sandbox mode where one exists; otherwise it needs the owner's go-ahead or stays with the owner. Which tools and sign-ins exist is in each machine's record (`Development_Tools.md`). If a missing tool would remove a hand-off step, tell the owner which step and ask before installing it. Reading the owner's own mailbox or accounts needs the owner's go-ahead each time.

A step goes to the owner only when one of these is true; say which one beside the step:

- it needs the owner's identity or sign-in (an admin page, a dashboard, a mailbox);
- it needs a real device the agent cannot drive;
- it needs human judgement (wording, legal terms, design);
- it is an irreversible action in production that the owner should take with their own hands.

Everything else stays with the agent. Never ask the owner to paste a secret into the chat.

### 4. The hand-off page

Give the owner one page (in Claude, an artifact) per test round. Update that page as the round goes on; do not make a new page for each step. The page stands on its own: the owner may not remember the project's details.

| Part | What it holds |
|---|---|
| Title and progress strip | Every scenario with its status (passed, yours, later), so the owner sees at a glance where things stand |
| What this tests, and why now | A few sentences, plus anything that changed for the owner (data reset, a new publish, an account to sign in to again) |
| The test data | One row per test account: what it plays, what was done to it, what waits for the owner |
| Numbered steps | Each step: **why** it needs the owner; **what to do**, with every button and field named exactly as on screen; **"You should see"** with the exact predicted figures and sentences; a **picture** of the screen taken from the live data; a **Done** checkbox remembered in the browser |
| Order | Any reason the steps must be done in order, stated where it matters ("the server refuses a fee while a request is open, so cancel the request first") |
| When you are done | What the owner tells the agent, and what the agent will then verify |
| What already passed | One line per scenario the agent checked, with the date |

Pictures and examples show test data only, never a real person's details or a secret.

### 5. Verify after the owner

When the owner says the steps are done, the agent checks every predicted result on the backend:

- the database rows and the figures each role sees through the API;
- the history or audit rows each action should have written;
- the server's log for the owner's session: every action recorded, no errors, nothing unexpected.

Read what actually happened, not only what the checklist asked for. The owner may explore beyond the steps; that is welcome, and it often finds what the script could not. (Example: re-typing a fee five times showed that each change wrote a new history row reading as a separate fee.)

Then report:

- what matched;
- each finding: what goes wrong with an example, why (file and line), and the suggested fix, ending with the decision the owner needs to make.

Record the results and findings in the test plan, and update the progress strip on the hand-off page.

## How to ask for it

One sentence is enough for a future session:

> Use the testing hand-off workflow (`GitHub_WorkingWithAI/TestingHandoff_Guidance.md`) for «the feature»: test everything you can, give me a checklist page for what needs me, and verify on the backend after I confirm.

## Using it as a Claude Code skill

To have Claude Code offer this workflow by itself, copy this file to `~/.claude/skills/testing-handoff/SKILL.md` and put these lines at its very top:

```markdown
---
name: testing-handoff
description: End-to-end testing with an owner hand-off. The agent runs every check it can, gives the owner one checklist page (an artifact) with exact expected results and pictures for the steps that need a person, then verifies those steps on the backend. Use when testing a feature that involves the owner's mailbox, phone, dashboards, admin pages or judgement.
---
```
