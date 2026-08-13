# Implementation

How the Cleveland Clinic Patient Support AI Agent was configured in Tars for this internship assessment proof-of-concept.

> Implemented on the Tars platform. This repository documents architecture, evaluation, and evidence—it does not contain a reimplementation of Tars internals.

## Conversational workflow

The agent runs as a conversational loop rather than a rigid multi-page form.

1. Greet the user and offer help with clinic questions and appointments.
2. Classify intent: knowledge question, appointment request, existing-patient support, or safety-sensitive prompt.
3. For knowledge questions, use Knowledge Retrieval and answer from retrieved context.
4. For appointment intent, determine specialty/reason and patient type.
5. Collect missing contact/appointment fields conversationally when needed.
6. Execute Salesforce actions only for appropriate new/prospective appointment requests.
7. Close the turn with clear language: request captured for follow-up, not appointment booked.

Patients may provide several details in one message (for example name, email, specialty, and location). The agent is allowed to accept that information in natural language instead of forcing a fixed field-by-field form.

## Knowledge Retrieval

- Knowledge source: Cleveland Clinic knowledge base
- Access pattern: Tars Knowledge Retrieval tool connected to the AI Agent
- Purpose: ground answers to common patient questions about clinic services and guidance present in the knowledge base

Retrieval configurations were experimented with (chunking, embeddings, search modes, reranking, query strategies / step-back querying, results retrieved / retained). The best **demonstrated retrieval benchmark** configuration was Vector search; see [../evaluation/retrieval-evaluation.md](../evaluation/retrieval-evaluation.md).

**Implemented:** retrieval-backed Q&A for supported clinic questions.  
**Not claimed:** perfect retrieval precision or end-to-end medical accuracy.

## Salesforce Lead and Task flow

### Create Lead
For new/prospective appointment requests, the agent creates a Salesforce Lead with collected contact and company/context fields used in testing (synthetic examples such as `john.smith@example.com`).

### Create Task
After Lead creation, the agent creates a Salesforce Task associated with that Lead.

Demonstrated Task defaults in this configuration:

- **Status:** Not Started
- **Priority:** Normal

The Task stores appointment context for follow-up. This documentation does **not** claim that a full raw chat transcript is always persisted unless that behavior is separately verified on the platform.

### Lead Rating
When supported, Salesforce **Lead Rating** is used for lead quality (hot / warm / cold).

Lead Rating ≠ Task Priority. Task Priority remained Normal in the demonstrated configuration and is not used as the lead-temperature field.

### Visual evidence

![Salesforce integration in Tars](../assets/salesforce-integration.png)

*Create lead and Create task enabled on the Tars Salesforce connection.*

![Salesforce Leads report](../assets/salesforce-lead.png)

*Synthetic Leads created during functional testing.*

![Salesforce Lead Rating](../assets/salesforce-lead-rating.png)

*Synthetic Lead detail (Emily Carter) with Lead Rating set to Hot.*

## New vs existing patient handling

| Patient type | Behavior |
|---|---|
| **New / prospective** | Collect details → Create Lead → set Lead Rating when appropriate → Create Task with appointment context → confirm request submitted for follow-up |
| **Existing** | Provide appointment-related support; do **not** unnecessarily create a new Lead |

## What is implemented vs optional / future

### Implemented in this proof-of-concept
- Tars AI Agent with Knowledge Retrieval
- Conversational appointment intake
- New vs existing patient branching
- Salesforce Create Lead
- Salesforce Create Task linked to Lead
- Lead Rating for quality when appropriate
- Manual functional test coverage of core paths
- Retrieval evaluation on a 69-question set

### Optional / future (not claimed as shipped)
- Production Cleveland Clinic deployment
- Direct appointment booking / calendar integration
- Guaranteed full transcript storage on every Task
- Advanced duplicate-lead detection
- Hybrid/reranked retrieval as a finalized production default
- Production monitoring and analytics

## Related docs

- [architecture.md](architecture.md)
- [safety-and-design.md](safety-and-design.md)
- [../evaluation/functional-testing.md](../evaluation/functional-testing.md)
- [../evaluation/retrieval-evaluation.md](../evaluation/retrieval-evaluation.md)
