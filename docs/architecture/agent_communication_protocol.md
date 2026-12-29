
# DeepShield AI - Agent Communication Protocol

## 1. Purpose

Define a standard communication protocol for all five
Claude-powered AI agents to exchange structured evidence,
findings, uncertainty and recommendations.

## 2. Agent Registry

| Agent ID | Agent Name |
|---|---|
| AG-001 | Voice Intelligence Agent |
| AG-002 | Visual Forensics Agent |
| AG-003 | Identity Verification Agent |
| AG-004 | Cyber Fraud Intelligence Agent |
| AG-005 | AI Supervisor Agent |

## 3. Standard Agent Input

```json
{
  "case_id": "CASE-0001",
  "agent_id": "AG-001",
  "task": "analyse_audio",
  "input_references": [],
  "language": "en",
  "consent_confirmed": true
}
```

## 4. Standard Agent Response

```json
{
  "case_id": "CASE-0001",
  "agent_id": "AG-001",
  "status": "completed",
  "findings": [],
  "evidence_references": [],
  "risk_level": "uncertain",
  "confidence": null,
  "limitations": [],
  "recommended_action": "additional_verification",
  "requires_human_review": true
}
```

## 5. Agent Execution Status

- pending
- running
- completed
- insufficient_evidence
- failed
- skipped
- escalated

## 6. Risk Classification

| Risk Level | Description |
|---|---|
| Low | Limited suspicious indicators and sufficient evidence |
| Moderate | Indicators requiring additional verification |
| High | Strong or multiple suspicious indicators |
| Uncertain | Missing, conflicting or insufficient evidence |

Risk levels are advisory and require validation.
Low risk does not establish content authenticity.

## 7. Supervisor Decision Protocol

The AI Supervisor Agent will:

1. Review the available input.
2. Determine which agents are required.
3. Delegate tasks to specialist agents.
4. Collect structured agent responses.
5. Validate evidence references.
6. Identify contradictory or missing findings.
7. Assess risk and uncertainty.
8. Recommend verification or human review.
9. Generate an explainable assessment.
10. Record the decision in the audit trail.

## 8. Evidence Fusion Principles

- Do not treat missing evidence as evidence of authenticity.
- Do not average unrelated detection scores.
- Preserve individual agent findings.
- Distinguish identity risk from media manipulation risk.
- Use calibrated confidence values where available.
- Escalate contradictory or inconclusive findings.

## 9. Agent Communication Rules

- Agents must return structured responses.
- Agents must not fabricate forensic evidence.
- Agents must communicate limitations.
- External tools require restricted permissions.
- Sensitive actions require human authorisation.
- Agent decisions must remain traceable.
- Confidence thresholds require empirical validation.

## 10. Implementation Status

This document defines the proposed communication contract.
It will be implemented using Python, Pydantic, LangGraph
and the Anthropic Claude API.
