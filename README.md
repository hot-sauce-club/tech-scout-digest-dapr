# tech-scout-digest-template

A template for **research-digest repositories**.

When you (or an agent) research a technology topic — say, "vertical slice architecture" — you create a new repo from this template and fill it in. The result is a self-contained knowledge artifact that explains the topic from first principles, shows what was actually consulted, and can be re-run or extended later.

This repo is the **template**. It defines the structure, not the content. Each child repo is a single topic.

---

## 🚀 Quick Start

1. **Initialize:** Click **"Use this template"** on GitHub to create your new topic repo.
2. **Identify:** Replace this `README.md` with a concise, one-line description of the topic.
3. **Summarize:** Populate `DIGEST.md` first — this is the executive summary and "North Star" for the research.
4. **Expand:** Work outward from the center: `topic/` $\rightarrow$ `findings/` $\rightarrow$ `evidence/` $\rightarrow$ `process/`.
5. **Cleanup:** Delete `TEMPLATE_README.md` once the digest is complete.

---

## 📖 How to read a digest repo

Read in this order. Each step is optional but builds on the previous.

1. **`DIGEST.md`** — The headline summary. If you read nothing else, read this.
2. **`topic/question.md`** — The original prompt. Tells you *why* the research happened and how the question was interpreted.
3. **`findings/01-overview.md` $\rightarrow$ `99-references.md`** — The polished narrative. Numbered so reading order is forced.
4. **`evidence/`** — Raw sources, notes, and audit trail. Read this to verify any specific claim.
5. **`process/methodology.md`** — How the research was conducted. Useful for re-running or extending the work.

---

## 🛠 Directory Layout

```text
.
├── README.md                          # ← replace with topic description
├── DIGEST.md                          # ← executive summary (start here)
│
├── topic/                             # "What was this research about?"
│   ├── question.md                    # The original prompt
│   ├── scope.md                       # What's in / out of scope
│   ├── glossary.md                    # Terms a reader needs
│   └── metadata.yaml                  # Author, date, model, sources
│
├── findings/                          # "What did we learn?" (read in order)
│   ├── 01-overview.md                 # High-level mental model
│   ├── 02-core-concepts.md            # The main ideas
│   ├── 03-trade-offs.md               # Pros / cons, when to use, when not to
│   ├── 04-landscape.md                # Alternatives and competing approaches
│   ├── 05-practical-considerations.md # Real-world gotchas
│   └── 99-references.md               # Sources, links, bibliography
│
├── evidence/                          # "Where did this come from?" (audit trail)
│   ├── sources/                       # One file per source consulted
│   └── notes/                         # Raw research notes, scratch work
│
├── examples/                          # "What does it look like?"
│
├── process/                           # "How was this produced?"
│   ├── methodology.md                 # How the research was conducted
│   ├── search-strategy.md             # Queries, sources prioritized
│   └── limitations.md                 # Known gaps, things to verify
│
└── .github/
    └── ISSUE_TEMPLATE/
        └── new-topic.md               # Template for opening a "research X" issue
```

---

## 🤖 Agent Guidance
If you are an AI agent populating this template, you **must** adhere to the [Agent Protocol (`AGENT_GUIDE.md`)](AGENT_GUIDE.md). Specifically:
- **No Unbacked Claims:** Every assertion in `findings/` must be traceable to a source in `evidence/sources/`.
- **Strict Sequencing:** Maintain the numbered prefixing in the `findings/` directory to ensure a logical narrative flow.

---

## ✅ Definition of Done
A research digest is considered complete when:
- [ ] `README.md` is replaced with a clear topic description.
- [ ] `DIGEST.md` provides a high-signal executive summary.
- [ ] `topic/metadata.yaml` is fully populated (author, date, tools used).
- [ ] `findings/` narrative is complete and flows from `01` to `99`.
- [ ] Every key claim in `findings/` is linked to a file in `evidence/sources/`.
- [ ] `process/limitations.md` explicitly lists what was *not* found or remains unverified.
- [ ] `TEMPLATE_README.md` has been deleted.

---

## 📐 Design Notes

This layout was chosen to make digests:

- **Auditable.** Every claim in `findings/` should be traceable to a file in `evidence/`.
- **Skimmable.** `DIGEST.md` is the 30-second version; `findings/` is the 10-minute version; `evidence/` is the deep dive.
- **Re-runnable.** `process/methodology.md` and `process/limitations.md` let a future agent extend or challenge the work without re-deriving the approach.
- **Stable over time.** Files are siblings, not deeply nested. Numbered prefixes force a reading order without depending on GitHub's alphabetical sort.

---

## License

MIT — research digests should be forkable. See `LICENSE`.
