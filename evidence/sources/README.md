# Sources

> _One file per source consulted. The filename is a short slug for
> the source — e.g. `martin-fowler-2018-microservices.md`._

---

## File convention

```
evidence/sources/
├── README.md                    ← you are here
├── <author>-<year>-<slug>.md   ← one file per source
└── ...
```

Each source file uses this template:

```markdown
# <Title>

**URL:** <url>
**Author / Publisher:** <name>
**Date:** <YYYY-MM-DD or year>
**Type:** article | book | video | talk | doc | thread | paper

## Summary

> One-paragraph summary in the researcher's own words.

## Why it was consulted

> What question was this source meant to answer?

## Key claims extracted

- Claim 1 — paraphrased, with a direct quote if useful
- Claim 2
- Claim 3

## Quality notes

> How reliable is this source? Any bias to flag? Any conflicts with
> other sources?

## Used in

> Which findings or sections of the digest cite this source.
```

---

## Why per-source files

- **Traceability.** A claim in `findings/` can link to a specific
  source file by name.
- **Re-use.** When the next digest overlaps with this one, the source
  notes can be referenced instead of re-read.
- **Audit.** A reader can verify any claim in the digest by reading
  the source note plus the source itself.
