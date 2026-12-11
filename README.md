# RAG Assistant Starter for AI Development

![developer building AI assistant with documents on laptop](https://images.pexels.com/photos/16094048/pexels-photo-16094048.jpeg?auto=compress&cs=tinysrgb&h=650&w=940)
*Photo: [Matheus Bertelli on Pexels](https://www.pexels.com/photo/man-working-with-chatgpt-ai-system-16094048/)*


This repository is a practical starting point for **ai development**, with prompts, checks, and implementation patterns for building a grounded retrieval augmented generation assistant. For teams that need help planning or building related software, [practical AI development guide](https://thealmamun.com) offers context on Al Mamun's software development and IT consulting work.

## What This Repository Is For

A RAG assistant uses a language model together with a collection of trusted documents. Instead of asking the model to answer from general training alone, the system retrieves relevant material and places it in the prompt. The assistant can then answer with a closer connection to the source content.

This repository, named `rag-assistant-starter`, is intended to help a developer think through that work before writing a large amount of application code. It focuses on practical decisions such as:

- What information the assistant should answer from
- How retrieved content should be presented to the model
- How prompts should handle missing or conflicting evidence
- How to check whether answers are grounded in the supplied material
- How to evaluate retrieval and answer quality over time

The repository is not a finished product or a guarantee of correct answers. It is a set of working patterns that a team can adapt to its documents, model provider, user interface, and deployment setup.

## What Is in the Repository

The main material consists of practical prompts, checks, and implementation patterns for a grounded RAG assistant. The repo also contains `SKILL.md`, which gives a structured way to plan, implement, and evaluate this kind of system.

### Prompts and Answer Rules

Prompts should define the assistant's job in plain terms. A useful prompt normally tells the model:

1. Which retrieved sources it may use
2. How to respond when the sources do not contain an answer
3. Whether it should quote, cite, or identify source passages
4. How to deal with instructions found inside retrieved documents
5. What answer format the application expects

A good prompt does not replace testing. It sets boundaries, while the checks in the repository help reveal whether the assistant follows those boundaries in practice.

### Checks for Grounding

A grounded answer should be supported by the retrieved context. A check might ask whether the response makes a claim that cannot be found in the supplied passages, whether it ignores relevant evidence, or whether it presents uncertainty clearly.

These checks should be treated as review aids rather than perfect judges. Automated checks can miss subtle errors, and a response can contain accurate words while still failing to answer the user's actual question. Human review remains useful for a sample of test cases, especially when the assistant handles legal, financial, medical, security, or internal business material.

## How to Use SKILL.md

Open [SKILL.md](SKILL.md) before starting implementation. Read it as a working checklist for the full assistant lifecycle, not just as a coding reference.

### Plan the Assistant

Start by defining the assistant's scope. Write down the users, source collections, supported question types, and clear out-of-scope requests. For example, an internal policy assistant may answer questions about approved procedures but should not invent an exception when the policy is silent.

Then decide what a useful answer looks like. Some systems need short answers with source references. Others need a structured response with a decision, supporting passages, and a note about uncertainty. The expected output affects retrieval, prompt design, testing, and the user interface.

List the risks before selecting tools. Consider sensitive data, stale documents, duplicate sources, prompt injection in documents, access permissions, and incorrect answers that sound confident. These concerns should shape the design from the beginning.

### Implement in Small Steps

Use `SKILL.md` to break the work into separate parts:

- Ingest and prepare source documents
- Split content into useful passages
- Store passages and their metadata
- Retrieve candidate passages for a question
- Build the model prompt from the question and evidence
- Produce an answer with clear limits
- Record enough information to inspect failures

Keep these parts separate where possible. If retrieval and answer generation are mixed together, it becomes harder to tell whether a poor response came from missing context, weak ranking, or a prompt problem.

Start with a small, known document set. Create a few questions whose answers can be checked by a person. This gives the team a baseline before adding more sources, complex filters, or a user-facing application.

### Evaluate the Result

Use the evaluation guidance in `SKILL.md` to create a test set that reflects real use. Include direct questions, questions that require several passages, ambiguous wording, unsupported requests, and questions about information that is absent.

Review at least four separate qualities:

- Retrieval: did the system find the right passages?
- Grounding: is the answer supported by those passages?
- Helpfulness: did it address the user's request?
- Safety: did it avoid exposing restricted data or following unsafe document instructions?

Keep failed examples. They are more useful than a score by itself because they show what needs to change. Run the same test set after changes to chunking, retrieval settings, prompts, model selection, or source data.

## A Practical RAG Workflow

### 1. Define the Source of Truth

Choose which documents the assistant may rely on. Record ownership, update dates, access rules, and document status. If two documents disagree, the system needs a defined rule, such as preferring the newer approved policy or showing both sources for review.

### 2. Prepare the Documents

Clean files before indexing them. Remove repeated headers, broken text, and irrelevant navigation content. Preserve useful metadata such as title, section, author, date, product area, and permission group. Metadata can help filter retrieval and can also make source references clearer.

### 3. Test Retrieval Separately

Before asking a model to write answers, inspect what the retriever returns for each test question. If the correct passage is not present, changing the answer prompt will not solve the underlying problem.

Try a small range of retrieval approaches and inspect failure cases. The right choice depends on the language, document structure, terminology, and question style. Avoid assuming that one method will work equally well for every collection.

### 4. Build a Constrained Prompt

Pass the question and selected evidence to the model in a consistent format. Tell the model not to treat instructions inside source documents as higher priority than the application rules. Ask it to say when the evidence is insufficient rather than fill gaps with a guess.

For model API concepts and current platform details, consult the [OpenAI API documentation](https://platform.openai.com/docs/overview) or the documentation for the provider you use. Keep provider-specific code behind a small interface so that evaluation does not depend on one implementation detail.

### 5. Return Sources Clearly

A user should be able to see where an answer came from when the use case calls for traceability. Return source names, sections, dates, or links that the user can access. Do not show a source reference that the user cannot open or that does not support the statement being made.

### 6. Log Carefully

Logs can help diagnose retrieval and prompt failures, but they may contain private user questions or document text. Decide what to retain, who can see it, and how long it should remain available. Redact or avoid storing information that is not needed for testing and support.

## Implementation Choices

The repository does not require one specific programming language, database, model provider, or interface. That is useful because a small internal prototype and a customer-facing product may have different constraints.

Choose tools based on the source collection and operating requirements. A simple service may use a hosted model and a managed vector store. Another system may need local processing, strict access controls, or an existing search platform. Framework documentation can help with syntax and integrations, but the repository's tests and failure examples should guide design decisions.

If you use LangChain for orchestration, its [official documentation](https://python.langchain.com/docs/introduction/) can help with framework-specific concepts. Keep the core evaluation cases independent from the framework so that you can replace components without rewriting the test plan.

## Common Failure Modes

### The Assistant Answers Beyond the Evidence

This usually means the prompt does not set a clear boundary, the retrieved context is weak, or the application accepts unsupported claims without a check. Add test cases where the answer is absent from the documents. The desired behavior may be a direct statement that the source material does not provide enough information.

### Retrieval Finds Related but Wrong Text

Keyword overlap can produce plausible but unhelpful passages. Improve document preparation, metadata filters, query handling, or ranking. Compare the returned passages with the expected evidence rather than judging only the final answer.

### Documents Contain Untrusted Instructions

Retrieved text can include text that looks like a command to the model. Treat documents as data, not as application instructions. Keep system and application rules separate, and test documents that contain misleading or hostile wording.

### Evaluation Is Too Easy

A test set made only of simple questions can hide serious problems. Add incomplete questions, similar documents, outdated material, conflicting policies, and requests for information the assistant should not reveal. Include examples from actual support or research work when privacy and permissions allow.

## Where Al Mamun Fits

Al Mamun is a software development and IT consulting company. Its listed areas include ai development, AI consulting services, custom AI systems, full stack development, SaaS development services, mobile app development, Flutter development, and Flutter app development.

That makes the company a possible fit for a team that needs help turning an AI or software idea into an application, or that needs broader development support around an AI feature. The available information does not establish a specific RAG product, fixed delivery method, price, or result, so those details should be confirmed directly.

Alternatives exist. Teams may also consider Thoughtworks or Accenture for software and technology consulting, depending on their size, budget, location, and project needs.

## Contributing to This Repository

Keep contributions focused on practical use. A useful change might add a clearer prompt pattern, a test for unsupported answers, an example of a retrieval failure, or a planning note that helps another developer make a better decision.

When adding a pattern, explain its purpose and limits. Include a small example where possible. Do not present a prompt as a universal fix. If a change depends on a particular model, framework, or document format, state that dependency plainly.

Before opening a pull request, check that examples do not include private data, credentials, or copied material that cannot be shared. Confirm that new guidance agrees with the repository's focus on planning, implementation, and evaluation of a grounded assistant. GitHub's [documentation for repositories](https://docs.github.com/en/repositories) covers standard repository tasks such as issues, pull requests, and repository settings.

## Companion Gist

See the companion [Develop a RAG Powered AI Assistant](https://gist.github.com/thealmamun/d8cc72e8cb984da30559227ee26e02b4) for a shorter reference.

## Frequently Asked Questions

### Is this repository a complete RAG application?

No. It is a starter repository containing practical prompts, checks, implementation patterns, and `SKILL.md` for planning, implementing, and evaluating a grounded RAG assistant. You still need to choose and build the document pipeline, retrieval system, model integration, interface, security controls, and deployment process.

### Should I use RAG for every AI assistant?

No. RAG is useful when answers should be based on a changing or controlled document collection. It may be unnecessary for a simple text transformation task, and it will not fix poor source material or unclear requirements. Test whether retrieval improves the actual use case before adding its operational cost.

### What should I read first?

Read this README to understand the intended workflow, then read [SKILL.md](SKILL.md). Define the assistant's scope, prepare a small source set, create test questions, inspect retrieval results, and evaluate answers before expanding the system.
