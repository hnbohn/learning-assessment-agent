# Learning Assessment Agent: Development and Usage Guide

Haley Bohn · Team 9 · DSV 2026 · December 18, 2026

*Built with Base44; documentation drafted and reviewed on December 18, 2026.*

## Abstract

The Learning Assessment Agent is a web application that turns a student’s own course files into a short adaptive quiz, then reports where the student’s understanding is weak and what to review. A single orchestrator agent coordinates eleven tools. It extracts text and learning objectives, writes and validates questions, grades answers, tracks knowledge, identifies gaps and logs every decision. Three human checkpoints keep the student in control: approving extracted text, confirming learning objectives and disputing a grade. This guide documents the design, the self-correction behavior, a step-by-step usage walkthrough, and the security and testing evidence. The application was built by one developer in Base44 for the Women in Big Data Northwest Chapter Agentic AI Systems Buildathon (Data Science Varsity 2026, Education vertical).

## 1. Introduction and Motivation

Students often misjudge what they know and study without real feedback. Walck-Shannon, Rowell and Frey (2021) studied study habits in one introductory biology course (about 424 to 471 students per analysis). Self-quizzing was associated with exam scores 4.4% and 5.4% higher on exams 1 and 2, and each additional active study strategy with scores 1.9% and 2.8% higher. These findings are correlational and based on self-reported habits, but they point to a practical need: ready, course-specific practice questions that give honest feedback.

Generating such questions is easy to automate but hard to trust. A model can write a question whose answer is not in the course material, or grade an answer unfairly. The Learning Assessment Agent therefore treats trust as the central design problem. Questions come only from approved pages of the student’s own files, code checks what code can check, every step is logged, and the student can contest any result.

This guide serves two purposes. Sections 2 and 3 explain how the agent is designed and how it corrects itself. Section 4 is a screenshot-based walkthrough of every screen. Section 5 summarizes the security, privacy and testing evidence, and Section 6 states the current limits and next steps.

## 2. System Design and Architecture

### 2.1 Design principles

Four principles shaped the build, and each is enforced in the application rather than only described.

- **One orchestrator, many small tools.** A single agent, `assessment_orchestrator`, decides which tool to call next. Each tool does one job and writes its result to a shared database, so every step is saved and traceable.
- **Code verifies what code can check.** Multiple-choice answers are graded against a stored answer key with no AI call. Code-based questions are checked by running the code in an external sandbox.
- **Every decision is logged.** The agent records what it did, why, and how confident it was, and the log can be exported.
- **Humans keep the final say.** The student approves, edits or disputes at three points (Section 3).

The build also followed Base44 custom instructions: no model or outside API calls from frontend code, no secrets in the frontend, per-user private data, and pasted code used exactly as written.

### 2.2 The orchestrator and its eleven tools

| Tool | Purpose |
| --- | --- |
| process\_documents | Extracts text from uploaded files and splits it into pages |
| extract\_objectives | Proposes learning objectives from the approved pages |
| retrieve\_course\_content | Finds the passages a question or grade must rely on |
| generate\_validate\_question | Writes a question and checks it against its source before use |
| evaluate\_response | Grades the student’s answer and explains the result |
| update\_knowledge\_assessment | Updates the running estimate of what the student knows |
| identify\_gaps | Lists objectives where understanding is weak |
| generate\_recommendations | Suggests what to review, tied to the student’s own pages |
| log\_decision | Writes each decision, reason and confidence to the audit log |
| verify\_code\_output | Runs code-based answers in an external sandbox |
| delete\_course\_data | Removes a course and all of its data on request |

To keep cost and behavior predictable, each session is capped at four questions and sixteen AI calls.

### 2.3 Agent flow

Figure 1 shows the path from upload to results. Student steps are drawn separately from agent steps, and the numbered circles mark the three human checkpoints.

![Agent flow](images/agent-flowchart.png)

*Figure 1. Agent flow, upload to results: 3 human checkpoints, 1 loop*

The agent repeats the question loop until it has enough evidence about each confirmed objective or reaches the session cap, then moves to gap analysis and recommendations. Steps shaded in the figure are tool calls or decisions made by the agent; Section 3 describes what happens when one of them fails.

## 3. Self-Correction and Human Checkpoints

### 3.1 How the agent corrects itself

The agent does not assume its own output is correct. Four mechanisms handle failure without the student having to notice it.

- **Validate, then fix.** Every generated question is checked before it is shown. The checks cover whether the source passage is quoted verbatim, whether the question leaks its own answer, and whether any code appears in the question itself. A question that fails is rejected and rewritten.
- **Adapt.** After a wrong answer, the agent can rephrase the question, probe the underlying misconception, or change the question format.
- **Retry.** A failed grading call is retried, and the failure and retry are both logged.
- **Dispute.** A student who disagrees with a grade explains why. The answer is re-graded using the student’s reason and then flagged for human review.

Table 1 is an excerpt from the audit log of a recorded run (December 15). Two questions failed validation, and the third attempt passed every check, with its code run in the sandbox and matched. The last row shows the fallback when the agent cannot judge an answer: it scores the answer zero, states that the answer is unclear and flags it for a human instead of guessing.

| Time | Result | Decision | Confidence |
| --- | --- | --- | --- |
| 1:29 | Logged | Student confirmed 4 objectives | none |
| 1:39 | **Failed** | Answer leak; code not in question | 0.3 |
| 1:39 | **Failed** | Source not verbatim; answer leak; code not verbatim | 0.3 |
| 1:40 | **Fixed** | Passed every check; code run in sandbox and matched | 0.9 |
| 1:41 | Flagged | Unclear answer: score 0, flagged for human review | 0.3 |

*Table 1. Audit log excerpt showing failed validation, recovery and a human-review flag.*

### 3.2 The three human checkpoints

1. **Approve the text.** After extraction, the student reviews the text the agent will rely on. Warnings flag images and mathematics that plain-text extraction can miss, so the student can see where the source is incomplete.
2. **Confirm the objectives.** The student edits, skips or adds their own learning objectives before any question is written. Nothing is assessed that the student has not agreed to.
3. **Dispute a grade.** On the results page, the student can contest any grade and give a reason. The result is re-graded and marked for human review rather than silently overwritten.

These checkpoints matter for two reasons. They let a student correct extraction errors that would otherwise cause unfair questions, and they make the agent’s limits visible: where it is unsure, the result says that a human needs to confirm it.

## 4. Usage Walkthrough

This section follows a student from the home page to a results report. The live application is at https://learn-gap-check.base44.app. A public, recorded run that uses no AI is at https://learn-gap-check.base44.app/sample-replay. The demo course used in the figures is MIT OpenCourseWare 6.100L, Lecture 1 (Introduction to Computer Science and Programming Using Python).

**Administrator-only elements.** Four parts of the interface appear only for administrators and are not part of the student experience: the **Admin** tab (including the Tool Tester), the **Save this course as the demo course** button on the course setup page, the **Set as demo course** buttons on My courses, and the **Save as sample run** button on the results page. Each is marked where it appears in the figures below.

### Step 1. Choose a way in

The home page offers three paths: **Start a new course** (upload your own files), **Try the demo course** (a saved course with objectives already extracted, so no extraction is needed), and **See a sample run** (a recorded session with no AI use). A note under the buttons states that results describe individual answers and are not course grades. The top navigation reaches My courses, New course, Sample replay, Audit log, and About and privacy.

![Home page](screenshots/01-home.png)

*Figure 2. Home page with the three ways in.*

### Step 2. Upload course files

Choosing **Start a new course** opens the course setup page, where the student enters a course title and selects Create course, then adds files such as lecture slides or notes in PDF form. The agent extracts the text and splits it into pages.

![Course setup page](screenshots/02-course-setup.png)

*Figure 3. Course setup page. The Save this course as the demo course button and the Admin tab in the top navigation are visible to administrators only. Try the demo course copies the sample into the student’s own list as “Sample: ...”.*

### Step 3. Approve the extracted text (checkpoint 1)

The setup page shows the text extracted from each page. Warnings flag pages with images or mathematics, which plain-text extraction can miss. The student reviews the text and approves the pages the agent may use. Only approved pages are used to write questions.

![Setup page](screenshots/03-extracted-text.png)

*Figure 4. Extracted text for approval, with warnings.*

### Step 4. Confirm the learning objectives (checkpoint 2)

The agent proposes learning objectives, each linked to the source pages it came from. The student can edit an objective, remove it, skip it for this session, or add their own. Questions are written only for confirmed objectives. In the demo course, six objectives are proposed, with source pages shown for each.

![Objectives](screenshots/04-objectives.png)

*Figure 5. Learning objectives to confirm, edit or skip.*

### Step 5. Choose a question format

When the student starts the assessment, a dialog asks for the question format. It also states that the action uses AI credits and asks the student to confirm. Multiple choice is the recommended format for a first run because it is graded from a stored answer key with no AI call.

![Question format dialog](screenshots/05-question-format.png)

*Figure 6. Question format dialog with the credits notice.*

### Step 6. Answer the questions

The assessment page presents one question at a time. A side panel shows the current objective, the agent’s running view of the student’s knowledge, and any misconceptions it has noticed. A session is capped at four questions. After an answer, the agent evaluates it, updates its knowledge estimate and chooses the next question, or stops when it has enough evidence.

![Assessment page](screenshots/06-assessment.png)

*Figure 7. Assessment page: question 1, with the assessment state panel and the four-question demo limit.*

### Step 7. Dispute a grade (checkpoint 3)

If the student believes a grade is wrong, the dispute option lets them explain why. The agent re-grades the answer using that explanation and marks the item for human review. The student’s reason is stored with the original answer.

![Dispute](screenshots/07-dispute.png)

*Figure 8. Disputing a grade.*

### Step 8. Read the results

The results report groups findings into **Gaps** (objectives where understanding is weak, each citing the study page to review), **Strengths**, **Needs a human to confirm** (low-confidence or disputed items) and **Not assessed**. The student can **Reassess** to track progress or **Copy summary for my tutor**, which produces a short text a tutor can use to open a session with the specific gap rather than a general diagnosis.

![Results](screenshots/08-results.png)

*Figure 9. Results report. The Save as sample run button is visible to administrators only.*

### Step 9. Return to saved courses

My courses lists the student’s courses with buttons to open files, objectives and results, or to start a new assessment. Administrators also see buttons to save a course as the public sample run and to set a course as the demo course.

![My courses](screenshots/09-my-courses.png)

*Figure 10. My courses. The Set as demo course buttons are visible to administrators only. The “Sample” course is the saved demo copy.*

### Step 10. Inspect the sample replay

The sample replay is a public page that shows a real recorded run: the plan, then each tool call in order, with its inputs, outputs and the agent’s reasoning. It uses no AI when viewed, so anyone can review how the agent behaves without spending credits or signing in.

![Sample replay](screenshots/10-sample-replay.png)

*Figure 11. Sample replay with the agent trace.*

### Step 11. Review the audit log

The audit log has three tabs, Decisions, Questions and Responses, with a course selector and an **Export CSV** button. Decisions lists every agent decision with its reason, confidence, tool and outcome. Questions and Responses list each generated question and each student answer with its grade. The log is private to the signed-in student.

![Audit log](screenshots/11-audit-log.png)

*Figure 12. Audit log, decisions tab.*

### Step 12. Delete your data

On the About and privacy page, the **Delete my course and all its data** control removes a course and everything stored for it, including files, objectives, questions, responses and logs. Deletion is permanent.

![About and privacy, delete control](screenshots/12-delete-data.png)

*Figure 13. Delete control on the About and privacy page.*

## 5. Security, Privacy and Testing

### 5.1 Privacy by design

Student data is private to each signed-in user. The Course, Response, Question, QuestionKey and AssessmentSession records are not readable by other users, and answer keys are stored on the server side and never sent to the browser before grading. The only public record is the recorded sample run, which contains no student data and is written only by an administrator. Students can delete a course and all of its data at any time (Step 12).

### 5.2 Testing

Testing combined a built-in administrator tool and independent scans, always on the team’s own application with test accounts.

- **Tool Tester.** An admin-only page runs each of the agent’s tools on its own, so a failing tool can be isolated from the orchestrator. A run of 52 automated tool checks was used before submission.
- **Base44 security scan.** The platform’s scan was run and its findings reviewed before any suggested fix was applied.
- **ArgosX Pro verification.** An independent scan with two signed-in test users scored the application 96 out of 100 and found no cross-user data exposure. Free scans of the public pages scored 95 (sample replay) and 98 (About).

AI calls were switched off in the application during scanning so that tests could not consume AI credits, and switched back on afterward for recording.

![Tool Tester](screenshots/13-tool-tester.png)

*Figure 14. Admin Tool Tester (administrator only).*

### 5.3 Scan findings in context

The ArgosX report lists four items. None is a data exposure, and each has a clear cause.

| Finding | Category | Severity | Context |
| --- | --- | --- | --- |
| Public sample replay list | By design | Medium | The sample run is a recorded session with no AI use. Writes are admin-only. |
| Permissions-Policy and CSP headers | Host limit | Low | Base44 does not let apps set these headers. |
| No social-preview image for shared links | Cosmetic | Low | Affects link previews only. |
| Uploads and deletes not exercised | Scope | N/A | The scan was read-only; these paths were tested separately. |

*Table 2. ArgosX Pro findings and their context.*

![ArgosX](screenshots/14-argosx-report.png)

*Figure 15. ArgosX Pro verification report.*

## 6. Limitations, Next Steps and Conclusion

### 6.1 Current limitations

- **Strict extraction.** The agent skips some supported objectives rather than risk proposing one the material does not support.
- **Short sessions.** Sessions are capped at four questions to fit the AI credit budget, so coverage of a large course takes several sessions.
- **Text-based sources.** Images and mathematics are flagged for the student but not interpreted.
- **Impact not yet measured.** The research that motivates the design is correlational, and this application has not yet been tested with students to show an effect on learning.

### 6.2 Next steps and who it can serve

Planned improvements are reading code files such as .py and .R, looser objective extraction that the student confirms, an opt-in instructor view, LMS integration such as Canvas, and a pilot with a tutoring center. With those in place the application could serve tutoring and learning centers (gap summaries that open a session), instructors (class-wide gaps before an exam), universities (student support with a privacy-first design) and training teams (certification preparation from internal documents).

### 6.3 Conclusion

The Learning Assessment Agent shows that an AI agent can be useful and accountable at the same time. It turns a student’s own materials into targeted practice, checks its own questions, records every decision, and gives the student control at the points where errors would matter most. The recorded sample run and audit log let reviewers verify this behavior without relying on the claims in this guide.

## References and Attribution

Walck-Shannon, E. M., Rowell, S. F., & Frey, R. F. (2021). To what extent do study habits relate to performance? *CBE Life Sciences Education, 20*(1), ar6. https://doi.org/10.1187/cbe.20-05-0091

Demo course material: 6.100L Introduction to Computer Science and Programming Using Python, Lecture 1 (Ana Bell, Fall 2022), MIT OpenCourseWare, https://ocw.mit.edu. © 2001-2026 Massachusetts Institute of Technology. Licensed under CC BY-NC-SA 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/). Changes: the PDF’s text was extracted and split into pages, and the application generates questions and study suggestions from it.

Application: https://learn-gap-check.base44.app. Security verification: ArgosX Pro report for the Learning Assessment Agent, December 2026.
