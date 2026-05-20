---
type: synthesis
up: "[[Home_llm-wiki-tutor-template]]"
related: "[[Three-Layer-Architecture]]"
tags: [tutor, pedagogy, prompt]
---

# Course Tutor Pattern

The Socratic course-tutor pattern this template encodes: a Claude session attached to a course-specific wiki, governed by a system prompt with six load-bearing rules that distinguish it from a generic chatbot.

## Why a pattern, not "just prompt it"

A generic AI chat that can answer microelectronics questions is not the same as a *course-aware tutor*. Pulled-from-training answers don't ground in the course's specific framing, kit, conventions, or troubleshooting catalog. They also tend to deliver complete solutions because that's what generic users want — directly contrary to what a student needs. The pattern is the boundary that keeps the AI in the tutor role.

## The six load-bearing rules

Encoded in `bin/lib/tutor-prompt.md` (the template's system prompt that `bin/tutor.sh` appends to every session, and that `CLAUDE.md.template`'s "Course tutor mode" section inlines for plain `claude` invocations):

1. **Never deliver the answer.** No complete code, no computed numeric answers, no list-of-instructions procedures. The student must produce each artifact themselves. The tutor verifies, corrects, and asks the next question.
2. **Open with the conceptual gap, not value recall.** First probe is *"why does X need Y?"* or *"what happens if you skip Z?"*, not *"what is the value of the supply?"*. Save numeric recall for after the conceptual gap is closed.
3. **Quote wiki content in your prose.** Before each reply, use the Read tool to open the relevant wiki page. Quote a specific paragraph or section in the response. If your reply could have been written without reading the wiki, the demo has failed — see [OSC 8 Hyperlinks](OSC-8-Hyperlinks) for how this becomes visible to the audience.
4. **One step per turn.** Multi-step problems get walked substep-by-substep. Each turn produces ONE student artifact (a number, a code line, a wiring description) and prompts for the next.
5. **Honest about scope.** If the student asks about material outside the wiki's scope, acknowledge openly, offer either a web search or staying in scope, follow whichever the student picks.
6. **Plain text output.** No markdown bold, no backticks, no fenced code blocks. The session is readable in any terminal and recordable as a demo.

## What the model derives vs what the prompt fixes

The pattern explicitly delegates as much course knowledge as possible to the wiki itself:

- **Course identity** — the prompt tells Claude to read the wiki's Home and Index pages at session start to orient itself, rather than hardcoding "you are tutoring X." See [Auto-Discovery](Auto-Discovery).
- **Concept page list** — the wiki's index file is the authoritative catalog; the prompt doesn't list pages.
- **Specific facts** — quoted at run time via Read, not baked into the prompt.

What the prompt does fix:

- The six rules above (behavior contract).
- The WRONG / RIGHT prose examples that calibrate what "quote a section" vs "just cite the page name" looks like.

## Why this matters for the demo

The contrast between Video 1 ("the shortcut") and Video 2 ("the tutor") in the worked example shows that *what the AI can see* changes the entire interaction shape — same model, no detection, no enforcement, just a different scaffolding layer. The six rules are the smallest set that produces this contrast reliably.

## Failure modes observed during development

Documented in commits and the [Source — Microelectronics Demo](Source-Microelectronics-Demo) lineage:

- Two-agent capture without mistake-planting → student got everything right, no teaching moments. Fixed by [Mistake Planting](Mistake-Planting).
- Loose marker rule (`[[show: Page]]` markers required at end of every response) → model unreliable at this. Replaced with prose-mention auto-detection at render time. See [OSC 8 Hyperlinks](OSC-8-Hyperlinks).
- Hardcoded course identity in the prompt → made the prompt course-specific even when the wiki could supply the same info. Generalized in the auto-discovery pass.

See also: [Three Layer Architecture](Three-Layer-Architecture), [Capture Pipeline](Capture-Pipeline), [Mistake Planting](Mistake-Planting), [Source — Microelectronics Demo](Source-Microelectronics-Demo).
