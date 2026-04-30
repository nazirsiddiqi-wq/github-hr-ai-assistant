# Demo script – GitHub HR AI Assistant

## Audience

- Engineering manager
- Product manager
- Recruiter or HR partner
- Hiring committee member

## Goal

Show how the HR AI assistant saves time and produces consistent, structured output for hiring decisions.

## Flow

### 1. Set the scene (1–2 min)

"Imagine you're hiring for a Senior Backend Engineer. You have 60 candidates, 10 in process, and limited time. Each candidate has a resume, interview notes, and feedback from three interviewers. Today, you're spending 10–15 minutes per candidate just consolidating that information.

What if the assistant could do that in seconds?"

### 2. Show input (1 min)

Paste a candidate's resume and interview notes into the UI or CLI:

**Input:**
```
Candidate: Alice Chen
Resume snippet: 5 years as backend engineer at Stripe, led payment infrastructure team...
Interview notes from Round 1: "Strong systems thinking. Struggled a bit with distributed tracing questions."
Interview notes from Round 2: "Excellent communication. Familiar with Go and Rust. Asked good questions about our tech stack."
Feedback from Round 3 (hiring manager): "Very impressed. Only concern: hasn't done on-call support at scale."
```

### 3. Trigger the assistant (30 sec)

Click a button or run:
```bash
curl -X POST http://orchestrator/summarize \
  -d '{"candidate": "alice_chen", "task": "summarize", "context": "senior_backend_engineer"}'
```

**Assistant processes the input through:**
1. Context router (role = senior backend engineer)
2. LLM prompt (tailored for this role and stage)
3. Output parser (validates JSON structure)
4. Audit logger (logs the interaction)

### 4. Walk through the output (2–3 min)

**Output:**
```json
{
  "candidate": "Alice Chen",
  "summary": {
    "strengths": [
      "5+ years backend experience at high-scale company (Stripe)",
      "Demonstrated systems thinking and infrastructure expertise",
      "Strong communication skills across interviews",
      "Proficient in Go and Rust"
    ],
    "gaps": [
      "Limited experience with distributed tracing at scale",
      "No on-call support experience at high scale"
    ],
    "role_fit": "8/10 – Strong fit for senior engineer role; recommend pairing with experienced on-call mentor for ramp",
    "risk_factors": [
      "On-call: Could be mitigated with structured onboarding"
    ]
  },
  "suggested_follow_ups": [
    "Tell me about your experience with incident response at Stripe.",
    "How would you approach on-call rotation in a microservices environment?",
    "What's your experience with chaos engineering or resilience testing?"
  ],
  "hiring_blurb": "Alice is a strong backend engineer with proven experience at scale. She has excellent systems thinking and communication. We recommend moving forward to final round, with a note to discuss on-call expectations in the offer conversation."
}
```

**Highlight:**
- Structured summary (strengths, gaps, role fit).
- Suggested follow-up questions for next round.
- A short blurb for the hiring committee.

### 5. Connect to architecture (1 min)

Point to the architecture diagram from `docs/02-Architecture.md`:

"This is what just happened behind the scenes:
1. You submitted candidate data to the API Gateway.
2. The Orchestration Service routed to a 'summarization' prompt template.
3. The LLM processed and structured the output.
4. We logged everything for compliance and audit.
5. You got back structured JSON in seconds."

### 6. Show scale impact (30 sec)

"If this saves 10–15 minutes per candidate across 100 candidates, that's **16–25 hours per year** back for your team. Plus, you get consistent, auditable decisions."

### 7. Close (30 sec)

"This is v1. The roadmap includes:
- Automated question generation for screening rounds.
- Integration with ATS systems for seamless workflows.
- Feedback aggregation across multiple interviewers.
- Role-specific templates and bias detection.

Questions?"

---

## Demo variations

- **For recruiters:** Focus on time savings and consistency.
- **For hiring managers:** Focus on decision quality and risk assessment.
- **For product/engineering:** Focus on architecture, scalability, and future features.
- **For legal/compliance:** Focus on audit trails, data handling, and transparency.

## Props & materials

- Sample candidate data (anonymized or fictional).
- Live or pre-recorded demo of the API request and response.
- Architecture diagram (Mermaid visualization from `02-Architecture.md`).
- Screenshot of the output displayed in a dashboard.
