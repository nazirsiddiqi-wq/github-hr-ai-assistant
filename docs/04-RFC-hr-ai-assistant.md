# RFC: GitHub HR AI Assistant

## Summary

This RFC proposes an AI-powered assistant to support recruiters and hiring managers by summarizing candidate information, generating structured screening questions, and standardizing interview feedback.

## Motivation

Hiring is high-impact but operationally heavy. We want:
- **Faster cycles** – Reduce time spent on repetitive tasks (triage, screening, feedback coordination).
- **More consistent signals** – Standardize how candidate information is captured and evaluated.
- **Better candidate experience** – Clear, timely communication and feedback loops.

Current state:
- Recruiters manually triage candidates and coordinate feedback.
- Inconsistent feedback formats across interviews.
- Slow decision-making due to information fragmentation.

## Proposal

Build a service that:
- **Ingests** candidate artifacts (resumes, interview notes, feedback forms, emails).
- **Uses LLMs** via a centralized orchestration layer (see ADR-001).
- **Outputs** structured summaries, screening questions, and role-fit assessments.

### Core features (v1)

1. **Candidate summarization** – Ingest interview notes and Q&A; output a structured summary (strengths, gaps, role fit).
2. **Question generation** – Auto-generate role-specific screening questions.
3. **Feedback aggregation** – Collect feedback from multiple interviewers; produce a consolidated view.

### Integration strategy

- **REST/GraphQL API** for direct integrations.
- **Export/import flows** for tools without direct API support (e.g., email attachments, manual uploads).
- **UI dashboard** (web or CLI) for recruiters to interact with the assistant.

## Alternatives considered

- **Manual-only workflows:** Too slow and inconsistent. Current state; not viable long-term.
- **Rule-based templates:** Not flexible enough for varied roles, experience levels, and candidate profiles.
- **Third-party ATS extensions:** Vendor lock-in, limited customization, potential data residency concerns.

## Rollout

1. **Pilot (Week 1–2):** Invite a small set of roles (e.g., 3–5 engineering, recruiting) to test.
2. **Collect feedback (Week 2–3):** Survey and observe recruiter workflows, quality of outputs.
3. **Iterate (Week 3–4):** Refine prompts, UX, and integration points based on feedback.
4. **Scale (Week 5+):** Expand to more roles; integrate with broader tools.

## Open questions

- How deeply should we integrate with ATS systems in v1? (Full sync vs. import/export)
- What is the minimum viable audit trail for compliance and data retention?
- Should we include bias-detection or fairness guardrails in v1?
- How do we handle multi-language candidate profiles?

## Success criteria

- **Adoption:** 5+ roles actively using the assistant within 4 weeks.
- **Time savings:** Recruiters report 10–15 minutes saved per candidate.
- **Quality:** Structured feedback is comparable to or better than manual feedback.
- **User satisfaction:** NPS ≥ 7/10 from recruiter feedback.

## Risks & mitigations

| Risk | Mitigation |
|------|-----------|
| LLM output quality is poor | Start with high-signal tasks (e.g., summarization); iterate on prompts. |
| Privacy/compliance concerns | Implement strict audit logging, data retention policies, encryption. |
| Low adoption | Invest in change management; involve recruiters early in design. |
| Integration complexity | Start with manual import/export; iterate to direct API integrations. |
