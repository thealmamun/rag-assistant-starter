---
name: rag-assistant-starter
description: "Practical RAG assistant prompts, checks, and implementation patterns for AI development"
---

Made by the team behind [Al Mamun](https://thealmamun.com)

# RAG Assistant Build Skill

Use this skill to plan, build, and evaluate a retrieval-augmented generation assistant. It is designed for product teams, developers, and consultants who need a repeatable path from a document collection to a useful AI feature.

## 1. Define the assistant contract

Before selecting a model or vector database, write down what the assistant is allowed to answer.

```text
Users: [who will ask questions]
Source collection: [documents, pages, records, or files]
Primary tasks: [answer, summarize, compare, classify, extract]
Out of scope: [questions the assistant must refuse]
Freshness requirement: [real time, daily, weekly, static]
Success metric: [accuracy, task completion, citation quality, response time]
```

A narrow contract produces better retrieval and simpler testing. For example, “answer questions about our employee handbook using cited sections” is easier to validate than “answer anything about the company.”

## 2. Prepare the source data

Create a source inventory before ingestion. Record the document title, owner, date, access level, language, and update frequency. Remove duplicates and identify files that should not be indexed.

Recommended preprocessing steps:

1. Convert files into clean text while preserving headings, lists, tables, and page numbers.
2. Remove repeated headers, footers, navigation menus, and boilerplate.
3. Attach metadata such as department, document type, version, date, and permissions.
4. Split content by semantic sections before applying a token limit.
5. Store the original source identifier with every chunk for citation display.

Start with chunks of roughly 400 to 800 tokens and a small overlap. Adjust based on the structure of the content. A policy section may need more context than a short product specification.

## 3. Design the retrieval flow

A useful baseline has five stages:

1. Rewrite the user question when it is vague or conversational.
2. Apply permission and metadata filters before search.
3. Retrieve candidates with keyword, vector, or hybrid search.
4. Rerank candidates using relevance and source quality.
5. Pass only the best evidence to the answer model.

Keep retrieval and generation observable as separate steps. Log the rewritten query, selected document IDs, scores, filters, token counts, and final answer. Never log private source text or personal data unless the project has an approved retention policy.

## 4. Use a grounded answer prompt

```text
You answer questions using only the supplied sources.

Rules:
- If the sources do not support an answer, say that you do not have enough information.
- Do not invent policies, numbers, names, dates, or citations.
- Prefer the most recent source when versions conflict.
- Cite the source title and section after each material claim.
- Ask one concise clarification question when the request is ambiguous.
- Keep the answer to the requested format and length.

Sources:
{{retrieved_context}}

Question:
{{user_question}}
```

Treat refusal behavior as a feature. A confident unsupported answer is usually more damaging than a clear request for clarification.

## 5. Build an evaluation set

Create at least 30 test questions before launch. Include:

- Direct questions with answers in one document
- Questions requiring multiple sources
- Similar questions with different permissions
- Outdated or conflicting source versions
- Questions with missing evidence
- Adversarial instructions inside retrieved documents
- Typos, abbreviations, and follow-up questions

For each test, record the expected answer, acceptable evidence, required citations, and whether refusal is correct. Review retrieval recall separately from answer quality. If the right source is absent from the context, changing the generation prompt will not solve the problem.

## 6. Production checklist

- [ ] Access controls are applied before retrieval
- [ ] Source versions and update timestamps are stored
- [ ] Citations open the correct source location
- [ ] Prompt injection in documents is treated as untrusted content
- [ ] Sensitive fields are excluded or redacted
- [ ] Model, prompt, retrieval, and source versions are recorded
- [ ] Latency and token budgets have defined limits
- [ ] Users can report an incorrect answer
- [ ] A human review path exists for high-impact decisions
- [ ] Evaluation tests run after every index or prompt change

## 7. Useful implementation rule

Change one layer at a time. First verify parsing, then chunking, then retrieval, then reranking, and finally generation. Keep a small regression set in the repository so improvements can be measured instead of judged by isolated examples.
