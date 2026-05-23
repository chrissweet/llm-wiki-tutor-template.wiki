---
type: synthesis
up: "[[Home_llm-wiki-tutor-template]]"
related: "[[Course-Tutor-Pattern]]"
tags: [architecture, template, layers]
---

# Three Layer Architecture

The course-tutor demo cleanly separates into three layers, and the separation drove the decision to make this its own template repository rather than baking everything into a single course's repo or pushing the whole thing upstream into `llm-wiki-memory-template`.

## The layers

**Layer 1 — llm-wiki infrastructure (inherited from `crcresearch/llm-wiki-memory-template`).** The wiki sub-repo pattern, the SCHEMA, the `init-wiki.sh` bootstrap, `/wiki-source` / `/wiki-experiment` / `/wiki-lint` slash commands, the agent overlay system, the security model in `.claude/settings.json`. Course-agnostic. Reusable for any LLM-memory project, not just tutoring.

**Layer 2 — generic tutor infrastructure (this template adds).** The Socratic system prompt, the one-command tutor launcher, the demo-capture pipeline, the terminal-recording renderer, the VHS tape boilerplate, the inline-hyperlink decoration. None of this is course-specific. Any course could use any of it unchanged.

**Layer 3 — course-specific content (the course author writes).** The wiki's actual concept pages, the curriculum source PDFs, the captured demo dialog files, the rendered MP4s, the specific student-turn arrays in the capture scripts. The course author's domain knowledge poured into layer-2's containers.

## Why the layers matter

Three corresponding decisions:

- **Layer 1 stays upstream.** When `llm-wiki-memory-template` evolves, this template rebases. We don't fork-and-diverge from the wiki infrastructure itself.
- **Layer 2 lives in this template.** It's the value-add: any course author who clones this gets the tutor infrastructure for free.
- **Layer 3 is what a new course author actually writes.** The template's job is to make layer 3 the *only* thing they have to write.

## What makes layer 2 "generic"

The key insight after several iterations: most of what looked course-specific in layer 2 was actually course-*indexable* — the wiki has it, the prompt doesn't need to. See [Auto-Discovery](Auto-Discovery) for how the wiki location, URL, and concept page list became derivable rather than hardcoded.

The only layer-3 inputs that genuinely cannot be derived from the wiki:

1. **Wiki content itself.** The course author has to write the concept pages, ingest the curriculum PDFs, etc.
2. **Demo scenarios.** Which labs / problems / topics to feature in the demo. The capture scripts' student-turn arrays still need editing per-course.
3. **Student persona.** "Intro microelectronics undergrad" vs "graduate quantum mechanics student" — the two-agent capture's student persona prompt has to fit.

Everything else flows from the wiki at run time.

## Earlier architectural alternatives considered

- **One repo, no template.** Just keep building on the microelectronics repo. Rejected: prevents reuse for other courses.
- **Push everything into llm-wiki-memory-template.** Rejected: capture/render are useful beyond tutoring, but the Socratic prompt and CLAUDE.md tutor-mode section are tutor-specific.
- **Two templates, applied sequentially.** Rejected: friction for course authors, drift risk.
- **Fork-and-add (this approach).** Adopted. Manual rebase from upstream `llm-wiki-memory-template` when it changes is tractable; one-click "Use this template" matches GitHub UX.

See also: [Course Tutor Pattern](Course-Tutor-Pattern), [Auto-Discovery](Auto-Discovery), [Capture Pipeline](Capture-Pipeline), [Source — Microelectronics Demo](Source-Microelectronics-Demo). The full base/variant/derived-project governance discussion is canonical in the base template's wiki: [Governance](https://github.com/crcresearch/llm-wiki-memory-template/wiki/Governance).
