# Retrieval Evaluation

This document records the retrieval benchmark used for the Cleveland Clinic knowledge base in the Tars Implementation Engineer Internship assessment.

> These metrics measure **retrieval quality**, not end-to-end agent accuracy. Do not interpret the composite score as chat “accuracy.”

## Dataset

- **Test questions:** 69
- **Source context:** Cleveland Clinic knowledge base used by the agent’s Knowledge Retrieval setup
- **Purpose:** Compare retrieval configurations on a fixed question set

## Score weighting

The experiment UI used:

- **70% recall**
- **30% precision**

Composite score = weighted combination of recall and precision under that 70/30 setting.

## Best demonstrated result

**Configuration:** Vector search

| Metric | Value |
|---|---|
| Score (70% recall + 30% precision) | 53.5% |
| Recall | 76.2% |
| Precision | 0.6% |
| MRR | 56.2% |
| Hit Rate | 76.8% |

## How to read these numbers

- **Recall / Hit Rate** were relatively stronger: relevant content was often retrieved somewhere in the candidate set.
- **Precision** was very low (0.6%): the retriever also returned substantial noisy/irrelevant context.
- The **53.5% score** is a weighted retrieval score under the 70/30 setting—not agent answer accuracy.
- In chat, the agent could still answer some questions correctly using retrieved context even when the retriever benchmark showed noisy precision.

## Experimentation scope

Multiple retrieval configurations were experimented with, including:

- chunking
- embeddings
- search modes
- reranking
- query strategies / step-back querying
- results retrieved / retained

This repository documents the **best demonstrated Vector search result** above. Exact settings for every alternate run are included only when already recorded here; undocumented numbers are not invented.

## Screenshot

![Vector search retrieval evaluation](../assets/retrieval-evaluation.png)

*Tars retrieval experiment view: Vector search, 69 questions, 70% recall / 30% precision weighting.*

## Takeaway

Retrieval evaluation was used because chat demos alone can hide noisy context. The benchmark showed usable recall with weak precision, which motivated careful answer behavior and honest limitations in the project write-up.
