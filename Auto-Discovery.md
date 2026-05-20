---
type: synthesis
up: "[[Home_llm-wiki-tutor-template]]"
related: "[[Three-Layer-Architecture]]"
tags: [template, configuration, zero-config]
---

# Auto-Discovery

How the template adapts to a new course without per-course configuration files or template-substitution placeholders. The wiki location, the wiki URL, the course identity, and the concept page list are all discovered at run time from the repo's git structure and the wiki's own content.

## What gets discovered automatically

| Thing | How |
|---|---|
| Wiki sub-repo directory | `git rev-parse --show-toplevel` → `wiki/*.wiki/` glob, first match wins. |
| Wiki GitHub URL | `git -C wiki/*.wiki remote get-url origin`, strip trailing `.git`. |
| Concept page list | List `*.md` in the wiki dir, exclude `Home*`, `index_*`, `log_*`, `SCHEMA_*`. |
| Course identity | The tutor prompt instructs Claude to read the wiki's Home and Index pages at session start to orient itself. |
| Specific facts (forward voltages, formulas, etc.) | The tutor reads the relevant wiki page via the Read tool at the moment of citation, quotes a section in prose. |

Where each lives in the template:

- Wiki dir + URL: `auto_wiki_dir()` and `auto_wiki_url()` in `docs/demo/scenarios/lib/play-dialog.sh`. Both are env-overridable via `WIKI_DIR` / `WIKI_URL_BASE` if auto-detection picks the wrong thing.
- Concept page list: `discover_wiki_pages()` in the same file.
- Course identity: `bin/lib/tutor-prompt.md` opening lines.

## What's NOT auto-discoverable

Three layers of input that the course author must still provide:

1. **The wiki content itself.** The whole pattern is wiki-grounded, so the course author has to populate the wiki with concept pages, source summaries, and troubleshooting / common-mistakes content. There is no automation for this — see `/wiki-source` for ingesting source PDFs.
2. **Demo scenarios.** Which labs or problems to feature in the recorded videos. The capture scripts' student-turn arrays still encode microelectronics-specific prompts and need editing per-course.
3. **Student persona.** Used by `bin/capture-two-agent-tutor.sh` to drive the "student" side of the two-agent capture. Currently describes an intro microelectronics undergrad; needs to be re-written for whatever student a different course actually targets.

These three are layer-3 inputs in the [Three Layer Architecture](Three-Layer-Architecture).

## Why this matters

Earlier drafts of the template parameterized with `{{COURSE_NAME}}`, `{{WIKI_URL_BASE}}`, etc., relying on `scripts/instantiate.sh` to substitute placeholders at clone time. Two problems with that approach:

- Every new course-specific concept that emerged became a new placeholder, growing the configuration surface.
- The wiki *already* has the authoritative answers — the prompt was duplicating information the wiki was the source of truth for.

The auto-discovery move dropped placeholders for *anything the wiki already documents*. The remaining course-author burden is the wiki-build step they'd have to do anyway.

## Override paths

Auto-discovery is a default, not a constraint:

- `WIKI_DIR=/some/other/path` — point at a non-conventional wiki location.
- `WIKI_URL_BASE=https://gitlab.example.com/.../wiki` — non-GitHub host or private mirror.

`play-dialog.sh` checks env vars first, falls back to auto-discovery.

See also: [Three Layer Architecture](Three-Layer-Architecture), [OSC 8 Hyperlinks](OSC-8-Hyperlinks), [Capture Pipeline](Capture-Pipeline).
