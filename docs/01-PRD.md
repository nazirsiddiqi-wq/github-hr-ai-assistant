# Product Requirements Document – GitHub HR AI Assistant

## 1. Problem

Recruiters and hiring managers spend significant time:
- Triaging inbound candidates
- Asking repetitive screening questions
- Coordinating feedback and next steps

This leads to slow cycles, inconsistent candidate experience, and fragmented decision-making.

## 2. Users

- **Recruiters:** Need faster, consistent candidate triage and communication.
- **Hiring managers:** Need summarized, structured signals to make decisions.
- **Candidates:** Indirect users who benefit from clarity and responsiveness.

## 3. Goals & non-goals

**Goals:**
- Reduce manual recruiter time on repetitive tasks.
- Standardize screening and feedback collection.
- Improve visibility into candidate pipeline and decisions.

**Non-goals (v1):**
- Full ATS replacement.
- Automated final hiring decisions.

## 4. Core use cases

1. **Candidate Q&A summarization** – Convert interview notes and responses into structured summaries highlighting strengths, gaps, and role fit.
2. **Structured screening questionnaire generation** – Auto-generate targeted screening questions based on role requirements and candidate profile.
3. **Interview feedback summarization** – Collect feedback from multiple interviewers and produce a consolidated, bias-aware summary.
4. **Pipeline overview for a role** – Aggregate candidate summaries and signals to help hiring managers make decisions faster.

## 5. Success metrics

- **Time saved per candidate** (self-reported or measured).
- **Adoption** – number of roles using the assistant.
- **Consistency** – % of candidates with structured feedback.
- **Satisfaction** – recruiter and hiring manager NPS.

## 6. Constraints & assumptions

- Integrates with existing tools via APIs or exports.
- Must respect privacy and data handling policies.
- Designed to be explainable and auditable.
- Outputs are advisory; final decisions remain human-owned.
