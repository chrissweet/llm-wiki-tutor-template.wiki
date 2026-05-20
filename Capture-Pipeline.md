---
type: entity
up: "[[Home_llm-wiki-tutor-template]]"
related: "[[OSC-8-Hyperlinks]]"
tags: [capture, render, vhs, demo]
---

# Capture Pipeline

The set of scripts and conventions that turn a Claude tutor session into a terminal-recorded MP4 ready for embedding in slides or sharing as a demo video. Three stages: *capture* (drive Claude to produce a transcript), *replay* (turn the transcript into a streamed terminal session), *render* (VHS captures the streamed session as MP4).

## Stage 1 — Capture

Two capture modes ship in `bin/`:

- **`capture-real-tutor.sh`** — single-agent. Drives a `claude -p` session through a hardcoded array of student turns (the `TURNS=(...)` bash array). Tutor responses are live, student turns are scripted. Best for "I know exactly what the conversation should be" demos where the student side doesn't need to adapt.
- **`capture-two-agent-tutor.sh`** — two-agent. Both sides are live `claude -p` sessions. The student session has its own persona prompt (in the script, kept in a heredoc to a temp file because Bash 3.2 mis-parses heredoc-in-command-substitution). Stage hints at specific turn numbers pivot the student between scenarios (e.g., from Lab 1 to a Lesson 2 topic). The student persona plants a mistake from the wiki's troubleshooting content — see [Mistake Planting](Mistake-Planting).

Both scripts output a dialog file in the [play-dialog.sh format](#stage-2-replay).

## Stage 2 — Replay

`docs/demo/scenarios/lib/play-dialog.sh` reads a dialog file and streams its content to a terminal with per-speaker color and char-by-char typing animation. Dialog directives:

| Directive | Effect |
|---|---|
| `>system\|text` | Magenta system text (setup overlays, scene labels) |
| `>student\|text` | Cyan, char-by-char |
| `>assistant\|text` | Green (generic non-tutor AI, for the "shortcut" video) |
| `>tutor\|text` | Yellow, char-by-char; page names auto-hyperlinked (see [OSC 8 Hyperlinks](OSC-8-Hyperlinks)) |
| `>instructor\|text` | Bold red |
| `>caption\|text` | Boxed centered caption |
| `>code\|line` | Monospaced code line, no streaming |
| `>pause\|N` | Sleep N seconds (decimals allowed) |
| `>clear` | Clear screen |
| `>wiki\|Page` | Currently a no-op (kept for backward-compat with older dialog files; hyperlinking happens inline in tutor prose now) |
| `;comment` | Ignored |

Per-speaker delay is configurable via env vars (`STUDENT_DELAY`, `TUTOR_DELAY`, etc.).

## Stage 3 — Render

VHS (the Charm tool, installed via `brew install vhs`) wraps a tape file that describes a terminal session and captures it to MP4. The tape files in `docs/demo/scenarios/*.tape`:

- Set font, theme, resolution, padding.
- Issue `Hide` / `Show` blocks to seed the terminal silently before recording begins.
- Type the `play-dialog.sh dialogfile` command.
- `Sleep N` for at least as long as the dialog's natural runtime.

VHS uses `ttyd` (a headless terminal) + `xterm.js` (the terminal emulator that handles ANSI/OSC) + `ffmpeg` (encoding). The resulting MP4 is suitable for slide decks at 1920×1080.

## Common adjustments

- **Font size for slide embedding.** Bump `Set FontSize` (default 18) to 28+ when the video will be displayed at 50-60% of slide area. Pad smaller to compensate.
- **Sleep buffer.** The tape's `Sleep N` value must exceed the dialog's natural runtime. Time the dialog with `time ./play-dialog.sh dialogfile > /dev/null`, then set Sleep to that + a few seconds buffer. Trim the trailing dead air with `ffmpeg -i in.mp4 -t TARGET -c copy out.mp4`.
- **WIKI_DIR auto-discovery.** `play-dialog.sh` finds the wiki sub-repo automatically — see [Auto-Discovery](Auto-Discovery).

## What this enables

Once captured, a dialog file is fully replayable. Re-rendering with different font sizes, themes, or output formats is a one-command operation. The dialog file is also a faithful, line-by-line record of what the session said — usable as documentation independent of the video.

See also: [OSC 8 Hyperlinks](OSC-8-Hyperlinks), [Mistake Planting](Mistake-Planting), [Auto-Discovery](Auto-Discovery), [Source — Microelectronics Demo](Source-Microelectronics-Demo).
