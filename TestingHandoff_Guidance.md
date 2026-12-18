# Testing Hand-off Guide

*Working draft v0.2 — December 18, 2026*

For testing a feature end to end when part of the checking needs the owner: the agent checks everything it can, hands the owner one checklist page for the rest, then verifies the owner's steps on the backend.

## 1. Plan by scenario

Organize the test as scenarios: one thing a role does from start to end, each with what it proves, who checks it and a dated status. Keep the plan as one document in the project repository.

## 2. Check everything the agent can

Run the automated tests, drive the real flows on a development or test server, and read the services' records and the server log. Give each scenario its own test data so that figures never mix; back up and ask before deleting old data. Predict the exact result of each step the owner will take.

## 3. Hand over only what needs a person

Before handing a step over, look for a tool that lets the agent check it: an API, a command-line tool, or a connector (MCP) to the service or the test mailbox. Reading is usually safe, even in production. An action that sends a real message, moves real money or changes a live account uses a test or sandbox mode where one exists; otherwise it needs the owner's go-ahead. Installed tools and sign-ins are in `Development_Tools.md`. Ask before installing a tool, and before reading the owner's own mailbox or accounts.

A step goes to the owner only when it needs the owner's sign-in, a real device, human judgement, or an irreversible action in production. Never ask the owner to paste a secret.

## 4. The checklist page

One page (in Claude, an artifact) per test round, updated as the round goes on and readable without the project's background:

- the status of every scenario at a glance;
- the test data: each account, what was done to it, what waits for the owner;
- numbered steps, each with why it needs the owner, the actions with their on-screen names, the exact expected result, a picture from live data and a checkbox;
- what the agent verifies once the owner is done.

It shows test data only: no real person's details, no secrets.

## 5. Verify, then report

When the owner is done, check every predicted result on the backend: stored data, what each role sees, history rows, the log of the owner's session. Look at what actually happened, not only at what the checklist asked; the owner's own exploration often finds what the script missed. Report what matched and each finding with its cause and a suggested fix, then record the results in the test plan and on the page.

## Asking for it

> Use the testing hand-off workflow (`GitHub_WorkingWithAI/TestingHandoff_Guidance.md`) for «the feature».

To use it as a Claude Code skill, copy this file to `~/.claude/skills/testing-handoff/SKILL.md` and put this header at its top:

```markdown
---
name: testing-handoff
description: End-to-end testing with an owner hand-off. The agent checks what it can, gives the owner one checklist page for the rest, then verifies on the backend.
---
```
