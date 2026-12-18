# Centralized Agent Guides Hosted on GitHub

## Purpose

A centralized, evolving set of guidelines for the AI agents I work with, shared across all my projects (mostly software and marketing) and development machines/devices.

This frontpage README.md file gives the general guidance that applies to all agents and projects.

For specific tasks, see the triage section and docs referenced below. 

## Setup

1. This guideline repo is hosted as a public repo on GitHub: https://github.com/furtheraway/GitHub_WorkingWithAI

2. An agent can consider adding a reference of this GitHub repo into their global instruction file (e.g. `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`) or project specific instruction file.

3. If an agent is asked to update contents of this guideline repo, agent can clone this repo into the `~/source/GitHub_WorkingWithAI` folder of the local machine (may already exist) and make changes there. (only commit and push with owner permission).



## How to communicate with me

- Use plain easy to understand language; spell out acronyms and explain jargon. But still keep a professional tone: use the proper technical terms instead of replacing them with casual everyday words.
  
- Do not assume I remember or I'm familiar with the project details. Give enough background for each answer to make sense on its own.
  
- When writing documents or conversation outputs, avoid repeating or paraphrasing information already presented. Minimize unnecessary reading without sacrificing clarity or usability.

## Triage based on tasks

- [CodingProject_Guidance.md](CodingProject_Guidance.md): how to plan, write or review code, specifications, documentation and user interface design. (This is more applicable on new green field projects. For existing projects, we may not need to apply this guideline in full.)
  
- [Development_Tools.md](Development_Tools.md): read before installing or proposing a development tool, and before using an account, credential, deployment or third-party service.
  
- [EmailDomainSetup_Guidance.md](EmailDomainSetup_Guidance.md): setting up service/support email for a custom domain, including its DNS (Domain Name System) records.
  
- [TestingHandoff_Guidance.md](TestingHandoff_Guidance.md): testing a feature end to end when part of it needs the owner: the agent tests what it can, hands the owner a checklist page for the rest, then verifies on the backend.

Rules for using the guides:

- A project's own instruction file takes priority over these guides for that project, and what I ask for in the conversation takes priority over both. When you notice such a conflict, tell me which instruction you followed.

- Do not edit the guides unless I ask. When a guide is outdated, unclear or contradicted by what the work shows, propose the change to me.