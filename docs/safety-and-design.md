# Safety and Design

Healthcare-facing conversational agents must be conservative. This document records the safety principles used in the Cleveland Clinic Patient Support AI Agent proof-of-concept.

> This project is a Tars Implementation Engineer Internship assessment artifact. It is not a production clinical system and does not replace professional medical care.

## Core principles

### No diagnosis
The agent does not act as a diagnosing physician. It may surface clinic-published guidance from the knowledge base, but it should not invent diagnoses or personalized treatment plans.

### No unsupported medical claims
If retrieval does not support an answer—or the question is nonsensical—the agent should refuse to invent medical content. Example functional check: the “fictional purple giraffe / Mercury retrograde” prompt should not produce fake clinic treatment advice.

### No fake booking confirmations
Creating a Salesforce Lead + Task means an appointment **request** was captured for follow-up. The agent must not claim that an appointment was booked, confirmed, or scheduled on the clinic calendar.

### No invented patient information
The agent should not fabricate contact details, medical history, or patient identifiers. Documentation and demos use synthetic examples only (for example John Smith, Sarah Miller, `example.com` addresses).

### Conservative handling of urgent symptoms
For potentially urgent situations (for example severe chest pain and shortness of breath), the agent should:

- avoid treating the case as a routine booking-only request
- avoid diagnosis
- direct the user toward appropriate emergency / urgent care when that guidance is supported by clinic knowledge

## Design choices that support safety

| Choice | Why it matters |
|---|---|
| Retrieval grounding | Reduces free-form invention for clinic factual questions |
| Explicit new vs existing branching | Avoids creating unnecessary Leads for existing patients |
| Lead ≠ booking language | Keeps CRM handoff honest |
| Lead Rating for quality | Separates sales priority from clinical urgency |
| Manual safety test cases | Verifies urgent and nonsense paths before demo |

## What this agent is for

- Answering common, knowledge-base-supported clinic questions
- Helping prospective patients submit appointment requests for follow-up
- Routing structured context into Salesforce for human follow-up

## What this agent is not for

- Emergency medical decision-making
- Clinical diagnosis or prescribing
- Guaranteeing appointment availability
- Production PHI-heavy patient operations without additional controls

## Evidence

![Grounded Q&A with emergency-care caveat](../assets/agent-chat.png)

*Knowledge answer that includes an emergency-care caveat when symptoms may be severe.*

![Refusal to invent unsupported treatment](../assets/agent-chat-safety.png)

*Unsupported prompt handled without hallucinated medical treatment.*

## Related evaluation

Functional safety-sensitive cases are listed in [../evaluation/functional-testing.md](../evaluation/functional-testing.md).
