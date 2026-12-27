# Nöbetçi — Multi-Agent AI Test Automation System

Nöbetçi turns business rules into reviewed, executable tests so teams can trace failures back to product decisions and spot gaps before release.

**2 open-source projects** · **23 issues reported** · **17 upstream fixes**

Claude Code · Agentic AI · Multi-Agent Systems · Playwright · TypeScript · BDD · CI/CD

[Bagisto](case-studies/BAGISTO.md) · [Twenty CRM](case-studies/TWENTY_CRM.md) · [Evidence guide](docs/RESULTS.md) · [Demo script](demo/DEMO_SCRIPT.md)

## Project Overview
Nöbetçi helps a QA team answer two release questions. Which business rules have tests? Which failures need a product decision?

## Problem Statement
A paid order can still be waiting for shipment. A test that checks only the payment response can pass while fulfillment is incorrectly marked complete.

## Solution
Nöbetçi records the relevant rules, asks a separate AI reviewer to challenge the proposed checks, then turns approved scenarios into executable tests. A product owner can review disputed expectations before they become regression criteria.

## Key Capabilities
- Map states, permissions and side effects to [testable rules](docs/SYSTEM_OVERVIEW.md).
- Coordinate specialist agents and retain human decision points.
- Generate browser and API checks and distinguish test failures from product candidates.
- Identify rules without linked scenarios.

## High-Level Architecture
![Analysis, knowledge base, reviewed planning, generation, execution, triage and coverage](architecture/system-overview.svg)

[Responsibilities and boundaries](docs/ARCHITECTURE.md)

## End-to-End Workflow
Select a change → review the rules → challenge and approve the plan → generate and run tests → investigate failures → review coverage. [Walk through one order](docs/WORKFLOW.md).

## Technology Stack
Claude Code, Node.js, TypeScript, Gherkin, playwright-bdd and Playwright. CI templates support GitHub Actions and GitLab CI. [Technology choices](docs/TECH_STACK.md)

## Real-World Validation
The [Bagisto pilot](case-studies/BAGISTO.md) explored sales and fulfillment. The [Twenty CRM pilot](case-studies/TWENTY_CRM.md) explored permissions, workflows and data integrity.

## Measurable Results

| Open-source pilot | Issues reported | Reports with upstream fixes |
| --- | ---: | ---: |
| Bagisto | 6 | 6 |
| Twenty CRM | 17 | 11 |
| **Total** | **23** | **17** |

[See all 23 outcomes](docs/RESULTS.md). Fixes are credited to upstream projects. The counts measure reporting outcomes across the pilots, without attributing discovery to AI alone.

## Screenshots
No screenshots are included. [Planned views](screenshots/README.md)

## Demo
[Four-minute walkthrough](demo/DEMO_SCRIPT.md) · [Recording checklist](demo/DEMO_CHECKLIST.md). Video pending.

## Known Limitations
Implementation can diverge from intent. A linked test can still miss a critical assertion. [How to interpret the evidence](docs/LIMITATIONS.md)

## Author
**Berke Özkan — QA Automation Engineer (SDET)**

[LinkedIn](https://www.linkedin.com/in/ozkanberke) · [GitHub](https://github.com/ozkanberkee)

## Source Code Availability
The implementation remains private. This portfolio contains documentation and public issue evidence only. [Disclosure boundaries](SECURITY.md)
