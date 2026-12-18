# Architecture

## Overview

A single orchestrator agent, `assessment_orchestrator`, decides which tool to call next. Each tool does one job and writes its result to a shared database, so every step is saved and traceable.

![Agent flow](images/agent-flowchart.png)

## Tools

| Tool | Purpose |
|---|---|
| process_documents | Extracts text from uploaded files and splits it into pages |
| extract_objectives | Proposes learning objectives from the approved pages |
| retrieve_course_content | Finds the passages a question or grade must rely on |
| generate_validate_question | Writes a question and checks it against its source before use |
| evaluate_response | Grades the answer and explains the result |
| update_knowledge_assessment | Updates the running estimate of what the student knows |
| identify_gaps | Lists objectives where understanding is weak |
| generate_recommendations | Suggests what to review, tied to the student's own pages |
| log_decision | Writes each decision, reason and confidence to the audit log |
| verify_code_output | Runs code-based answers in an external sandbox |
| delete_course_data | Removes a course and all its data on request |

## Design principles

1. One orchestrator, many small tools.
2. Code verifies what code can check.
3. Every decision is logged with reason and confidence.
4. Humans keep the final say at three checkpoints.

## Self-correction

Validate then fix (reject questions that leak answers or misquote sources), adapt after wrong answers, retry failed grading calls, and re-grade disputes with the student's reason before flagging for human review. Examples appear in the audit log excerpt in the [user guide](USER_GUIDE.md#31-how-the-agent-corrects-itself).

## Limits

Sessions are capped at four questions and sixteen AI calls to keep cost and behavior predictable.

## Data and privacy

Course, Response, Question, QuestionKey and AssessmentSession records are private per user. The sample run is the only public record and is written by an administrator only. Students can delete a course and all its data at any time.

## Administrator-only features

The Admin tab (Tool Tester), "Save this course as the demo course", "Set as demo course" and "Save as sample run" are visible to administrators only.
