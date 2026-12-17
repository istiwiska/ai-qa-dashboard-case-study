# AI-Assisted QA Dashboard: Case Study

An internal tool I designed and built for my QA team. It reads a helpdesk ticket and its attachments, drafts test cases for review, and publishes the approved ones to Testmo.

The source code belongs to my employer, so this repository describes the work without code, screenshots, or company data.

## Problem

Test design for one ticket took 2 to 3 days. Requirements were spread across ticket text, comments, and documents, and testers had to remember how older tickets affected the same feature.

## Result

The dashboard replaced that manual step and is used by a team of 3 QA engineers.

## How it works

```mermaid
flowchart LR
A[Ticket and documents] --> B[AI drafts test cases]
B --> C[AI coverage review]
C --> D[QA reviews and edits]
D --> E[Testmo cases, milestone, run]
D --> F[Playwright draft]
F --> G[Run in isolated copy]
G --> H[Suggested repair if it fails]
H --> D
```

| Step | What it does |
| --- | --- |
| Draft | Turns the requirement into test cases with steps and expected results |
| Review | Compares the cases with the requirement and similar past cases, then lists missing coverage and up to five questions worth asking |
| Publish | Creates the cases, milestone, and test run in Testmo |
| Automate | Writes a Playwright test that follows the patterns of the existing repository, runs it, and suggests a repair from the actual failure |

## Decisions that mattered

**People stay in control.** AI output is a draft. A tester reviews it before it counts.

**Unknown stays unknown.** When the requirement does not define a result, the tool writes "Requires confirmation" instead of inventing one.

**Generated tests run in a temporary copy.** A draft never changes the real automation repository, and credentials are removed from the logs.

**Repairs must not hide bugs.** The repair step may fix locators, but it is told never to weaken an assertion just to make a test pass.

**More than one AI provider.** If one provider is unavailable, the next one takes over.

## Tech stack

React, Vite, Node.js, Express, SQLite, Playwright, GitHub Copilot SDK, Cursor SDK. Built with AI coding assistants.

## My role

Problem definition, workflow design, implementation, testing, and rollout to the team.
