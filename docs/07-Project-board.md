# Project board – GitHub HR AI Assistant

## Milestones

- **M1 – Discovery & PRD** (Week 1)
  - Validate problem statement with users.
  - Finalize product requirements and success metrics.

- **M2 – Architecture & RFC** (Week 2)
  - Design high-level architecture.
  - Write RFC and ADRs for key decisions.
  - Get technical and product sign-off.

- **M3 – Prototype & Demo** (Week 3–4)
  - Build a working prototype (orchestration service + basic UI).
  - Create demo script and sample candidate data.
  - Record or perform live demo.

- **M4 – Pilot & Feedback** (Week 5–6)
  - Deploy to 3–5 pilot teams.
  - Collect feedback on quality, usability, and time savings.
  - Iterate on prompts and UX.

---

## Epics & example issues

### Epic: Problem & scope

Define the problem deeply and validate scope with users.

- **Issue:** Define user personas and top 3 use cases
  - Write detailed personas for recruiter, hiring manager, candidate.
  - Document their current workflows and pain points.
  - Acceptance criteria: Personas approved by stakeholders.

- **Issue:** Draft PRD and review with stakeholders
  - Write problem statement, goals, success metrics.
  - Get feedback from recruiting, engineering, product.
  - Acceptance criteria: PRD approved and finalized.

---

### Epic: Architecture & platform

Design the system end-to-end.

- **Issue:** Design high-level architecture diagram
  - Draw system components (API, orchestrator, LLM, storage, audit).
  - Create Mermaid sequence diagram showing data flow.
  - Acceptance criteria: Diagram reviewed and approved.

- **Issue:** Define data model for candidate artifacts and summaries
  - Design schema for candidate data (resume, notes, feedback).
  - Design schema for outputs (summaries, questions, risk assessment).
  - Acceptance criteria: Data models documented and validated.

- **Issue:** Write ADR-001 for orchestration service
  - Document why centralized orchestration is preferred.
  - Evaluate alternatives (client-side, rule-based, direct API).
  - Acceptance criteria: ADR written, reviewed, and accepted.

- **Issue:** Define API contracts
  - Spec REST endpoints: `/summarize`, `/generate-questions`, `/aggregate-feedback`.
  - Document request/response payloads.
  - Acceptance criteria: API spec complete and reviewable.

---

### Epic: LLM orchestration

Define how the assistant will use AI.

- **Issue:** Define prompt templates for summarization
  - Write base prompt for summarizing candidate Q&A.
  - Include variations for different role levels (intern, mid, senior).
  - Test with sample data and iterate.
  - Acceptance criteria: Prompts produce high-quality output on test data.

- **Issue:** Define prompt templates for question generation
  - Write base prompt for generating screening questions.
  - Include context about role requirements and candidate background.
  - Test and refine.
  - Acceptance criteria: Questions are relevant, role-specific, and free of bias.

- **Issue:** Design output parsing and validation
  - Define JSON schemas for each output type (summary, questions, feedback).
  - Write parser to validate LLM output against schemas.
  - Add error handling for malformed responses.
  - Acceptance criteria: Parser correctly validates 100% of test cases.

- **Issue:** Logging and observability requirements
  - Design audit log schema (request, response, user, timestamp, model version).
  - Plan metrics to track (latency, error rate, output quality).
  - Define retention policies for compliance.
  - Acceptance criteria: Audit logging spec complete.

---

### Epic: Demo experience

Prepare to show the system to stakeholders.

- **Issue:** Create demo script and sample candidate data
  - Write script (see `docs/05-Demo-script.md`).
  - Prepare 3–5 realistic candidate profiles (anonymized or fictional).
  - Acceptance criteria: Script is clear and compelling; data is ready.

- **Issue:** Build simple UI or CLI for demo
  - Create a minimal web UI or CLI for submitting candidate data and viewing results.
  - Should highlight the structured output clearly.
  - Acceptance criteria: UI works, demo runs smoothly without manual copy-paste.

- **Issue:** Capture screenshots or recording for portfolio
  - Take screenshots of the UI with sample output.
  - Optionally create a short screen recording walking through the demo.
  - Acceptance criteria: High-quality visuals ready for portfolio or presentation.

---

### Epic: Testing & quality

Ensure outputs are reliable and safe.

- **Issue:** Test prompt quality across different roles and candidate profiles
  - Generate outputs for 10+ different scenarios (different roles, experience levels).
  - Manually review quality; compare to human summaries.
  - Identify patterns where the prompt needs refinement.
  - Acceptance criteria: Quality assessment document; improvement areas identified.

- **Issue:** Write unit tests for orchestration service
  - Test task routing, context building, output parsing.
  - Mock LLM provider to ensure deterministic behavior.
  - Acceptance criteria: 80%+ code coverage; all tests passing.

- **Issue:** Manual testing with real candidate data (if available)
  - If pilot partners provide anonymized data, test the system end-to-end.
  - Collect feedback on output quality and usefulness.
  - Acceptance criteria: Feedback documented; no critical issues.

---

### Epic: Pilot & scaling

Deploy and iterate.

- **Issue:** Recruit 3–5 pilot teams
  - Identify volunteer teams or friendly recruiters.
  - Get permission and set expectations.
  - Acceptance criteria: Teams onboarded; access provisioned.

- **Issue:** Monitor pilot usage and collect feedback
  - Track how often the assistant is used.
  - Survey users on quality, usefulness, time savings.
  - Log errors or edge cases.
  - Acceptance criteria: Feedback collected; themes identified.

- **Issue:** Iterate on prompts and UX based on feedback
  - Refine prompt templates based on quality feedback.
  - Improve UI/CLI based on usability feedback.
  - Acceptance criteria: 2+ iterations complete; pilot users see improvement.

- **Issue:** Prepare for broader rollout
  - Write runbook for onboarding new teams.
  - Plan integration with ATS or other tools.
  - Acceptance criteria: Rollout plan documented.

---

## How to use this board

1. **Create GitHub Issues** for each task.
2. **Link issues to milestones** (M1, M2, M3, M4).
3. **Use labels:** `epic`, `high-priority`, `design`, `engineering`, `ux`.
4. **Assign owners** and set target dates.
5. **Use project board view** to track progress (To Do, In Progress, Done).
6. **Update regularly** – this is a living document.

Example GitHub Issue:
```markdown
Title: Define user personas and top 3 use cases
Milestone: M1 – Discovery & PRD
Epic: Problem & scope
Labels: high-priority, design
Assigned to: @you
Due date: [date]

Description:
Write detailed personas for recruiter, hiring manager, candidate.
Document their current workflows and pain points.

Acceptance criteria:
- [ ] Recruiter persona (goals, pain points, context)
- [ ] Hiring manager persona (goals, pain points, context)
- [ ] Candidate persona (goals, pain points, context)
- [ ] Top 3 use cases per persona
- [ ] Approved by recruiting and product team
```
