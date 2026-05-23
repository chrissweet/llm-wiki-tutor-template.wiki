---
type: index
up: "[[WIKI-INDEX]]"
---

# llm-wiki-tutor-template

Knowledge base for the **course-aware AI tutor** template — design decisions, patterns, and lineage. This template is itself derived from `crcresearch/llm-wiki-memory-template`; the worked example that drove its design is `chrissweet/microelectronics-tutor-demo`.

## What's here

- [Course Tutor Pattern](Course-Tutor-Pattern) — the six load-bearing rules and what they buy
- [Three Layer Architecture](Three-Layer-Architecture) — llm-wiki base / generic tutor infra / course content split
- [Auto-Discovery](Auto-Discovery) — wiki location, URL, and concept page list discovered at runtime; no per-course config
- [OSC 8 Hyperlinks](OSC-8-Hyperlinks) — page names render as inline hyperlinks in tutor prose, same in real use and in recordings
- [Mistake Planting](Mistake-Planting) — the two-agent capture pattern where the student persona reads the wiki to plant plausible mistakes
- [Capture Pipeline](Capture-Pipeline) — capture / replay / VHS-render stages, dialog file format
- [Source — Microelectronics Demo](Source-Microelectronics-Demo) — the worked example this template generalized from

The full governance discussion for the base / variant / derived-project relationship lives in the base template's wiki: [Governance](https://github.com/crcresearch/llm-wiki-memory-template/wiki/Governance). This template is one variant of the wiki-llm-memory base.

## Navigation

- **[Index](index_llm-wiki-tutor-template)** — Full catalog of all wiki pages
- **[Log](log_llm-wiki-tutor-template)** — Chronological record of wiki updates
- **[SCHEMA](SCHEMA_llm-wiki-tutor-template)** — Wiki conventions

## How to use this template

After clicking *Use this template* and cloning your new repo, see the top-level `README.md` for the full quick-start. The wiki here is for *understanding the template's design* — for understanding *the course you are tutoring*, build that course's own wiki under `wiki/<your-repo>.wiki/`.
