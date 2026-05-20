---
type: synthesis
up: "[[Home_llm-wiki-tutor-template]]"
related: "[[Capture-Pipeline]]"
tags: [rendering, design-decision, ux]
---

# OSC 8 Hyperlinks

How wiki page references appear in tutor responses, both in real terminal sessions and in recorded demo MP4s. The design point: the recording and the real session look the same — references are inline-styled hyperlinks on page names, not separate URL lines below the reply.

## What gets rendered

When a tutor response mentions a wiki page name in prose (e.g., *"the LED-Basics page in your wiki says..."*), `docs/demo/scenarios/lib/play-dialog.sh` wraps the page name with two layered ANSI escape sequences as it streams:

1. **OSC 8 hyperlink** — `\033]8;;URL\033\\` … `\033]8;;\033\\` around the page name. URL is constructed from the auto-discovered wiki URL base. Modern terminals (iTerm2, modern Terminal.app, Kitty, Alacritty, WezTerm, VS Code's terminal) render this as clickable.
2. **ANSI underline** — `\033[4m` … `\033[24m` around the page name. This is what makes the link *visually distinct* even when the terminal doesn't style OSC 8 hyperlinks by default. xterm.js (used by VHS via ttyd) renders the underline reliably; OSC 8 styling varies.

The page-name characters themselves stream at the normal typing speed; the surrounding escape sequences emit instantly (no per-character sleep) so the page name appears already-styled as it types in.

## What this replaced

An earlier version of `play-dialog.sh` used `>wiki|Page-Name` directives in the dialog file to print a dim URL line beneath each tutor reply. That broke two ways:

1. **Visual jarring.** The screen filled with URL footers after every turn; the conversation flow lost legibility.
2. **Behavior divergence from real use.** Real Claude sessions don't print URL lists. The recording showed something the demo audience would never see in their own session — undermining the "same model, different context" framing of the demo.

The inline-hyperlink approach makes the recording and the real session look identical, which is the load-bearing UX property.

## Why two escape sequences (underline AND OSC 8)

Belt and suspenders:

- Real terminals tend to style OSC 8 their own way (color, dotted underline, etc.). Adding an explicit ANSI underline on top means the style is at least *present* regardless of terminal-specific OSC 8 rendering.
- The OSC 8 sequence is what makes the link actually clickable in real terminals. Without it the page name would be underlined but not navigable.
- In VHS recordings (xterm.js / ttyd), OSC 8 hyperlinks don't render with built-in styling, but the ANSI underline does. The recording shows the visual distinction; clickability is a real-session feature only.

## Auto-detection of wiki page names

The list of known wiki page names that get hyperlinked is built at script startup via `discover_wiki_pages` — it reads `wiki/*.wiki/*.md` (excluding navigation files like `Home_*`, `index_*`, `log_*`, `SCHEMA_*`) and sorts longest-first so longer names beat shorter substrings. See [Auto-Discovery](Auto-Discovery) for how the wiki location itself is discovered.

## Failed approaches before this

Documented for posterity:

- **Mandatory `[[show: Page-Name]]` markers in tutor prose.** The prompt instructed the model to emit a marker at the end of every response. Sonnet was unreliable at this — emitted markers ~1 in 10 turns despite explicit rules. Abandoned.
- **Mandatory `References:` block at end of every response.** Restructured the prompt around a clean trailing section listing referenced pages. Same outcome — model emitted the block ~1 in 10 turns.
- **Post-process the captured prose, scanning for known page names, inject `>wiki|...` directives.** Worked deterministically, but kept the demo-specific URL-line behavior. Replaced when we realized the real-session-mirroring requirement.

The current solution moves the page-name detection from "model has to remember to emit markers" to "render-time string match against the actual wiki page list," which is what model-free determinism looks like.

See also: [Capture Pipeline](Capture-Pipeline), [Auto-Discovery](Auto-Discovery), [Course Tutor Pattern](Course-Tutor-Pattern).
