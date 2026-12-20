# Frequently Asked Questions

Technical and design questions about the Learning Assessment Agent, with answers grounded in the project's audit logs and test evidence. For the step-by-step walkthrough, see the [user guide](USER_GUIDE.md); for design detail, see [ARCHITECTURE.md](ARCHITECTURE.md).

## Contents

**Agent behavior**
- [How does the agent decide what to do next?](#how-does-the-agent-decide-what-to-do-next)
- [Why is this an agent rather than a chatbot or a fixed quiz?](#why-is-this-an-agent-rather-than-a-chatbot-or-a-fixed-quiz)
- [Where does the agent act alone, and where do humans decide?](#where-does-the-agent-act-alone-and-where-do-humans-decide)
- [How does it differ from asking a general chatbot to quiz me?](#how-does-it-differ-from-asking-a-general-chatbot-to-quiz-me)

**Reliability and testing**
- [What happens when a tool fails or returns nothing?](#what-happens-when-a-tool-fails-or-returns-nothing)
- [How is accuracy tested?](#how-is-accuracy-tested)
- [How are hallucinations prevented?](#how-are-hallucinations-prevented)
- [What does the confidence value mean?](#what-does-the-confidence-value-mean)

**Scope, safety and privacy**
- [What will the agent not do?](#what-will-the-agent-not-do)
- [How is student data protected?](#how-is-student-data-protected)
- [What does the external code sandbox do?](#what-does-the-external-code-sandbox-do)
- [What if a student disputes a grade that was correct?](#what-if-a-student-disputes-a-grade-that-was-correct)

**Use and impact**
- [Who is the intended first user?](#who-is-the-intended-first-user)
- [How much time does it save?](#how-much-time-does-it-save)
- [Why are sessions limited to four questions?](#why-are-sessions-limited-to-four-questions)

**Limitations and next steps**
- [What are the known limitations?](#what-are-the-known-limitations)
- [What are the next steps?](#what-are-the-next-steps)

---

## Agent behavior

### How does the agent decide what to do next?

After each graded answer, the orchestrator chooses among a new question, a probe of a specific misconception, a rephrased question, the next objective, or stopping. The choice rests on the evidence gathered so far, the remaining question budget, and the confidence of the last grade.

A logged example (audit log, December 15, 7:46 to 7:50 PM): an answer to a question about dividing two integers was graded "lacks concept" at 0.75 confidence with one misconception recorded. The agent chose to probe that misconception rather than rephrase, because the evidence was strong and a question slot remained. The probe passed all validation checks and was answered correctly, so the agent moved to the next objective while keeping the earlier miss on record.

### Why is this an agent rather than a chatbot or a fixed quiz?

A fixed quiz asks the same questions in the same order regardless of the answers. This agent plans a session, calls tools in an order that depends on the student's responses, validates its own output, and decides when it has enough evidence to stop and analyze gaps.

### Where does the agent act alone, and where do humans decide?

The agent acts alone on planning, question generation and validation, grading, choosing the next step, and gap analysis. Humans decide three things: which extracted text is approved, which learning objectives are confirmed, and whether a grade stands (dispute). The human checkpoints sit where an error would cost the student most.

### How does it differ from asking a general chatbot to quiz me?

Questions are grounded in the student's own approved files and are rejected unless their source passage is quoted verbatim. Multiple-choice answers are graded by code from a stored key. Every decision is logged and exportable, and the student controls three checkpoints. A general chatbot provides none of these checks or records.

## Reliability and testing

### What happens when a tool fails or returns nothing?

Three cases appear in the audit log:

1. **A tool fails validation.** On December 15 at 3:39 AM, the question generator failed twice on a code-trace question. The failed checks included answer leak, code not verbatim, code not in question and source passage not verbatim. Both attempts were logged as failed at 0.3 confidence, and neither reached a student. At 3:40 a question passed every check, and its code ran in the sandbox and matched.
2. **The grading service fails.** At 7:46 PM the log records that earlier grading attempts failed at the service level with no result saved. No grade was invented; the retry, requested by the student, succeeded.
3. **Evidence is thin.** When a session lacked evidence, gap analysis returned 0 gaps and 1 unconfirmed topic, and recommendations returned 0 items at 0.02 confidence. The agent reports thin evidence as unconfirmed rather than creating a gap.

Every failure ends in one of three states: fixed and logged, shown to a human as unconfirmed, or stopped by the session cap.

### How is accuracy tested?

No formal accuracy study has been run, so no accuracy percentage is claimed. Testing used three layers:

- **Tool checks.** 52 automated checks exercise each tool on its own through the admin-only Tool Tester.
- **Question checks.** Each generated question passes six or seven automated checks before use: source passage verbatim, well-formed question text, valid options and correct index, no answer leak, not a repeat, and for code questions, code verbatim and run in the sandbox.
- **Deterministic grading.** Multiple-choice answers are graded by code against a stored key.

In the exported December 15 logs, 53 decisions were recorded (51 ok, 2 failed), 10 questions were recorded (2 failed a check and were rejected), and 8 responses were graded. These are logs of test sessions, not an accuracy benchmark.

The parts decided by a model, namely free-response grading, objective extraction and recommendation wording, are the intended targets of a larger evaluation: a labeled set of questions and answers rated by humans for correctness, answer leaks and source support. The ArgosX score of 96/100 is a security result and does not measure accuracy.

### How are hallucinations prevented?

Questions are rejected unless the source passage is quoted verbatim from approved pages. Multiple-choice grading is code against a stored key. Recommendations must cite a page and phrase found in the approved files; unverifiable ones are replaced or removed, and the log records this check.

### What does the confidence value mean?

It is the agent's own estimate for that step. It routes low-confidence items to a human: for example, an unclear answer is scored 0 at 0.3 confidence and flagged for review. It is a routing signal, not a calibrated probability.

## Scope, safety and privacy

### What will the agent not do?

The agent can call only its eleven tools. It writes questions only from pages the student approved, uses no outside material, and does not assess objectives the source cannot support; those are marked as thin support or not assessed. Because multiple-choice grading is performed by code from a stored key, text in a student's answer cannot change that grade.

No formal adversarial test (for example, instructions hidden in an uploaded file) has been run. The part decided by a model is free-response grading, which is why those results carry a confidence value and can be disputed and sent for human review. Adversarial uploads and answers are planned for the pilot evaluation.

### How is student data protected?

Course, response, question, answer-key and session records are private to each signed-in user. No secrets are kept in frontend code, and no model or outside API calls are made from the frontend. A student can delete a course and all its data. An independent ArgosX Pro scan with two signed-in test users found no cross-user data exposure; see [SECURITY.md](../SECURITY.md). The design is privacy-first, but no regulatory compliance claim (such as FERPA) is made; a school deployment would require its own review.

### What does the external code sandbox do?

It runs student code answers so the agent can verify the real output of the code instead of asking a model to predict it.

### What if a student disputes a grade that was correct?

The answer is re-graded using the student's stated reason and flagged for human review. The original answer and the reason are both kept. In a logged dispute, the disputed answer remained recorded as the confirmed gap and was marked as disputed rather than silently overwritten.

## Use and impact

### Who is the intended first user?

Tutoring and learning centers working with introductory programming and data science students. Tutors often spend the start of a session working out what a student does not know; a gap summary that cites the student's own study pages gives them a specific starting point. Individual students can use the tool directly on their own files.

### How much time does it save?

Time saved has not been measured, and no figure is claimed. The expected saving comes from sessions that begin with a specific gap instead of a general diagnosis, and from practice questions generated from the student's own files. A pilot would measure the time from the start of a session to the first targeted practice question, alongside a pre and post survey on experience and perceived learning impact. The audit log already timestamps each step, which supports that measurement.

### Why are sessions limited to four questions?

The limit reflects the AI credit budget of the hosting platform and is not a design preference. Four questions allow one question per confirmed objective plus one follow-up probe or rephrase. The application states that more questions can be added with more credits.

## Limitations and next steps

### What are the known limitations?

- No measured accuracy, time savings or learning impact; the motivating research (Walck-Shannon, Rowell and Frey, 2021) is correlational.
- Strict objective extraction skips some supported objectives.
- Sessions are capped at four questions.
- Images and mathematics are flagged for the student but not interpreted.
- Free-response grading and recommendation wording depend on a model and have not been formally evaluated.
- The live application depends on a limited number of AI credits. The [sample replay](https://learn-gap-check.base44.app/sample-replay) shows a full recorded run with no AI use.

### What are the next steps?

A pilot at a tutoring center with a labeled evaluation set, support for code files (.py, .R), looser objective extraction confirmed by the student, an opt-in instructor view, and LMS integration such as Canvas.
