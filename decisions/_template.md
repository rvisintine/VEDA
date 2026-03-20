---
type: decision
id: "DEC-YYYY-MM-DD-{{slug}}"
title: "{{Decision title — be specific}}"
date: YYYY-MM-DD
status: "decided"
domain: "{{architecture | infrastructure | staffing | vendor | process | financial | other}}"
deciders: []
stakeholders: []
supersedes: ""
superseded_by: ""
source_meeting: ""
source_project: ""
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [decision, {{domain}}]
---

# {{Decision Title}}

## Decision
**We decided to {{do X}}.**

*One crisp sentence. No hedging. Future you needs to find this in 10 seconds.*

---

## Context
<!-- What situation forced this decision? What was the pressure, trigger, or deadline? -->

---

## Options Considered

### Option A: {{name}}
- **What**:
- **Pros**:
- **Cons**:
- **Why rejected**:

### Option B: {{name}} ← **CHOSEN**
- **What**:
- **Pros**:
- **Cons**:
- **Why chosen**:

### Option C: {{name}} *(if applicable)*
- **What**:
- **Pros**:
- **Cons**:
- **Why rejected**:

---

## Rationale
<!-- The real reasoning. What would you tell your future self at 11pm before a crisis? -->

---

## Assumptions and Risks

| Item | Type | Mitigation |
|------|------|------------|
| {{what must be true}} | Assumption | |
| {{what could go wrong}} | Risk | {{how we'd handle it}} |

---

## Constraints
<!-- Budget, timeline, technical debt, political, contractual, resource -->
-

---

## Consequences
<!-- What this decision closes off. What it enables. Downstream effects. -->
- ✅ Enables:
- ❌ Closes off:
- ⚠️ Creates debt/risk:

---

## Follow-up Required

| ID | Item | Owner | Due |
|----|------|-------|-----|
| ACT-YYYY-MM-DD-N | {{action}} | [[{{person-slug}}]] | YYYY-MM-DD |

---

## Related

- **Meeting where decided**: [[{{meeting-slug}}]]
- **Project context**: [[{{project-slug}}]]
- **Prior decision**: [[{{prior-decision-slug}}]]
- **Supersedes**: {{none}}
