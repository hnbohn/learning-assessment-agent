# Learning Assessment Agent

An AI agent that finds a student's knowledge gaps from their own course material. Built in [Base44](https://base44.com) for the Women in Big Data Northwest Chapter **Agentic AI Systems Buildathon** (Data Science Varsity 2026, Education vertical).

**Live app:** https://learn-gap-check.base44.app
**Sample replay (public, no AI used):** https://learn-gap-check.base44.app/sample-replay
**Video presentation:** [Watch the full presentation on YouTube](https://youtu.be/5usvtvkBI0M)
**FAQ:** [docs/FAQ.md](docs/FAQ.md)
**Full guide:** [docs/USER_GUIDE.md](docs/USER_GUIDE.md) ([PDF](docs/Learning-Assessment-Agent-Development-and-Usage-Guide.pdf))

![Agent flow](docs/images/agent-flowchart.png)

## What it does

A student uploads course files. The agent extracts the text and proposes learning objectives, writes and validates multiple-choice or other questions from the approved pages, grades the answers, and reports gaps with the study page to review. The student can dispute any grade, and every agent decision is logged and exportable.

| Checkpoint | What the student controls |
|---|---|
| 1. Approve the text | Reviews extracted text, with warnings for images and math, before it is used |
| 2. Confirm the objectives | Edits, skips or adds learning objectives before any question is written |
| 3. Dispute a grade | Explains why; the answer is re-graded and flagged for human review |

## How it works

One orchestrator agent (`assessment_orchestrator`) coordinates eleven tools: `process_documents`, `extract_objectives`, `retrieve_course_content`, `generate_validate_question`, `evaluate_response`, `update_knowledge_assessment`, `identify_gaps`, `generate_recommendations`, `log_decision`, `verify_code_output` and `delete_course_data`.

- Code verifies what code can check: multiple choice is graded from a stored key with no AI call, and code answers run in an external sandbox.
- Questions are validated before use and rewritten if a check fails; failed grading calls are retried.
- Student data is private per user. Sessions are capped at 4 questions and 16 AI calls.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Screenshots

| | |
|---|---|
| ![Home](docs/screenshots/01-home.png) | ![Objectives](docs/screenshots/04-objectives.png) |
| ![Assessment](docs/screenshots/06-assessment.png) | ![Results](docs/screenshots/08-results.png) |
| ![Sample replay](docs/screenshots/10-sample-replay.png) | ![Audit log](docs/screenshots/11-audit-log.png) |

The full step-by-step walkthrough, with all screenshots, is in the [user guide](docs/USER_GUIDE.md).

## Security and testing

An independent ArgosX Pro scan with two signed-in test users scored the app **96/100** with **no cross-user data exposure**; free scans of the public pages scored 95 and 98. Findings and their context are in [SECURITY.md](SECURITY.md), and the full report is here: [ArgosX Pro verification report (PDF)](docs/ArgosX-Pro-Verification-Report.pdf).

## Limitations

Strict extraction skips some supported objectives, sessions are capped at four questions, images and math are flagged but not interpreted, and learning impact has not yet been measured with students.

## Roadmap

Read code files (`.py`, `.R`), looser student-confirmed extraction, an opt-in instructor view, LMS integration such as Canvas, and a pilot with a tutoring center.

## Repository layout

```
README.md              Overview
SECURITY.md            Security posture, scan results, reporting
ATTRIBUTION.md         Research citation and third-party credits
LICENSE                MIT (documentation and original content)
docs/USER_GUIDE.md     Development and usage guide
docs/ARCHITECTURE.md   Agent, tools and data design
docs/FAQ.md            Design, testing, safety and impact questions
docs/screenshots/      Numbered walkthrough screenshots
docs/images/           Diagrams
docs/ArgosX-*.pdf      Independent security scan reports
```

## Code and platform

The application runs on Base44, which hosts the frontend, backend functions and database. This repository holds the documentation and design record. Source exported from Base44 can be added under an `app/` folder.

## Author

Haley Bohn, Team 9, Data Science Varsity 2026.
