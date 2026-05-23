---
type: index
up: "[[Home_llm-wiki-tutor-template]]"
---

# Index — llm-wiki-tutor-template

Catalog of all wiki pages, organized by category. This wiki documents the *template's* design and lineage. The course's own knowledge lives in a separate per-course wiki under `wiki/<your-repo>.wiki/` once a course author instantiates this template.

## Overview

- [Home](Home_llm-wiki-tutor-template) — Project summary and navigation
- [SCHEMA](SCHEMA_llm-wiki-tutor-template) — Wiki conventions
- [Log](log_llm-wiki-tutor-template) — Chronological record

## Design syntheses

- [Course Tutor Pattern](Course-Tutor-Pattern) — The six load-bearing rules of the Socratic tutor and what each one buys
- [Three Layer Architecture](Three-Layer-Architecture) — llm-wiki base inherited / generic tutor infrastructure added / course-specific content authored
- [Auto-Discovery](Auto-Discovery) — Wiki location, URL, and concept page list derived from git structure and wiki content at runtime
- [OSC 8 Hyperlinks](OSC-8-Hyperlinks) — Inline-hyperlinked page names in tutor prose, with ANSI underline for visual distinction even where OSC 8 isn't styled
- [Mistake Planting](Mistake-Planting) — Pedagogical pattern for the two-agent capture: student persona reads the wiki's troubleshooting content and plants one plausible mistake

The base/variant/derived-project governance discussion lives in the base template's wiki: [Governance](https://github.com/crcresearch/llm-wiki-memory-template/wiki/Governance) — this template is one variant.

## Entities

- [Capture Pipeline](Capture-Pipeline) — Capture / replay / VHS-render stages and the play-dialog.sh dialog file format

## Source summaries

- [Source — Microelectronics Demo](Source-Microelectronics-Demo) — The worked example this template was generalized from (`chrissweet/microelectronics-tutor-demo`)
