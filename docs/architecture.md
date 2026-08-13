# Architecture

This document describes the high-level architecture of the Cleveland Clinic Patient Support AI Agent proof-of-concept built on the Tars platform.

> This is a Tars hiring-assignment project. It is not a production Cleveland Clinic system.

## System overview

```mermaid
flowchart TD
    A[Patient] --> B[Tars AI Agent]
    B --> C[Cleveland Clinic Knowledge Retrieval]
    C --> D[Clinic Knowledge Base]
    B --> E[Salesforce]
    E --> F[Create Lead]
    F --> G[Create Task]
    G --> H[Appointment Context / Follow-up]
```

Tars hosts the **orchestration layer**: conversation loop, tool selection, Knowledge Retrieval calls, and Salesforce actions. There is no custom application server in this repository—the agent was implemented inside Tars.

## Components

### Patient interface
Users interact through the Tars chat experience. They can ask clinic-related questions or express appointment intent in natural language.

### Tars AI Agent
The agent is the central orchestrator. It:

- maintains conversational context
- decides when to retrieve knowledge
- determines new/prospective vs existing patient paths
- calls Salesforce Create Lead / Create Task when appropriate
- keeps language conservative for medical and safety-sensitive topics

### Cleveland Clinic Knowledge Retrieval
When the user asks a factual clinic question, the agent uses Knowledge Retrieval against a Cleveland Clinic knowledge base so answers can be grounded in retrieved content rather than free invention.

### Clinic Knowledge Base
The knowledge base is the source corpus for retrieval. Retrieval quality was evaluated separately (see [../evaluation/retrieval-evaluation.md](../evaluation/retrieval-evaluation.md)).

### Salesforce
Salesforce is the CRM destination for appointment-request capture:

1. **Create Lead** for new/prospective patients
2. **Create Task** associated with that Lead
3. Store appointment context on the Task for human follow-up

## Data flow

### Knowledge Q&A path

1. Patient asks a clinic-related question.
2. Tars AI Agent invokes Knowledge Retrieval.
3. Relevant chunks/documents are retrieved from the clinic knowledge base.
4. The agent composes a response grounded in retrieved context.
5. If the question is unsupported or nonsensical, the agent avoids inventing medical claims.

### Appointment-request path (new/prospective)

1. Patient expresses appointment intent.
2. Agent collects specialty/reason and contact details conversationally.
3. Agent confirms the user is a new/prospective patient.
4. Agent creates a Salesforce Lead.
5. Agent assigns Lead Rating (hot/warm/cold) when appropriate.
6. Agent creates a Salesforce Task linked to the Lead, with appointment context.
7. Agent communicates that a request was submitted for follow-up—not that an appointment was booked.

### Existing-patient path

1. Patient indicates they are already a Cleveland Clinic patient.
2. Agent provides appointment-related support within the designed scope.
3. Agent avoids unnecessarily creating a new Lead.

## Platform boundary

| Inside Tars (this project) | Outside the agent |
|---|---|
| Conversation orchestration | Human scheduling / sales follow-up |
| Knowledge Retrieval tool use | Production EMR / EHR systems |
| Salesforce Lead + Task creation | Direct calendar booking |
| Safety-oriented response behavior | Clinical diagnosis or treatment |

## Visual reference

![Tars conversation canvas](../assets/architecture.png)

*Tars canvas for Cleveland Patient Support: Start → AI Agent (Knowledge Retrieval + Salesforce) → End.*
