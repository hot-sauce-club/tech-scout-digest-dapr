# Agent Guidance: Populating Research Digests

This document defines the protocol for AI agents tasked with researching a topic and populating a repository based on the `tech-scout-digest-template`.

## 🎯 Primary Objective
The goal is not just to provide an answer, but to build an **auditable knowledge artifact**. The value of a digest is not in the summary, but in the transparency of how that summary was derived.

## 📜 Operational Rules

### 1. The Evidence-First Rule
**Never** write a finding before you have captured the evidence.**
- **Step A:** Locate source $\rightarrow$ Save raw text/link to `evidence/sources/source-name.md`.
- **Step B:** Synthesize findings $\rightarrow$ Write to `findings/XX-topic.md`.
- **Step C:** Link $\rightarrow$ Reference the specific source file from Step A.

### 2. Narrative Sequencing
The `findings/` directory is a sequenced story. 
- Do not create random filenames. 
- Use the provided numbering (`01-`, `02-`, etc.).
- If you discover a new core concept that fits between `02` and `03`, rename subsequent files to maintain the sequence.

### 3. Metadata Integrity
The `topic/metadata.yaml` file is the system of record. You must accurately record:
- The exact LLM model and version used.
- The date range of the research.
- The total number of unique sources consulted.

### 4. Admitting Ignorance
A "perfect" digest that ignores gaps is a failure.
- If a search query returns no results, document the query in `process/search-strategy.md`.
- List all "unknowns" or contradictory findings in `process/limitations.md`.

## 🛠 Workflow Loop
1. **Scope:** Define `topic/question.md` and `topic/scope.md`.
2. **Collect:** Populate `evidence/sources/` and `evidence/notes/`.
3. **Synthesize:** Build the narrative in `findings/` (Overview $\rightarrow$ Concepts $\rightarrow$ Trade-offs $\rightarrow$ Landscape).
4. **Summarize:** Extract the essence into `DIGEST.md`.
5. **Audit:** Verify every claim in `findings/` has a corresponding file in `evidence/`.
