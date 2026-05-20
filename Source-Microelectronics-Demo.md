---
type: source-summary
up: "[[Home_llm-wiki-tutor-template]]"
source: "https://github.com/chrissweet/microelectronics-tutor-demo"
related: "[[Three-Layer-Architecture]]"
tags: [worked-example, source, demo]
---

# Source — Microelectronics Demo

The worked example this template was derived from: `chrissweet/microelectronics-tutor-demo`, a course-tutor demo built against the Purdue SCALE *Introduction to Engineering with Microelectronics* curriculum. Every design decision in this template is a generalization from something that worked (or didn't) in that repo.

## What's in the demo

- A populated wiki at `wiki/microelectronics-tutor-demo.wiki/` with ~25 concept pages across three clusters: Components (Arduino UNO, LED, RGB LED, resistor, pushbutton, etc.), Concepts (forward voltage, PWM, common anode/cathode, pinMode, etc.), and Code Patterns (sketch structure, blink pattern, analogWrite for PWM, etc.). Built by ingesting four SCALE curriculum PDFs via `/wiki-source`.
- Three rendered demo videos in `docs/demo/scenarios/`: a 50-second "shortcut" video (Video 1, generic AI), and two "tutor" videos (Video 2 scripted at 3:40, Video 2 real at 2:53 — the human-in-the-loop session).
- A captured dialog file from a live human-in-the-loop tutor session, with the tutor (Claude) and student (a human operator) producing 10 turns of Socratic walkthrough through Lab 1.
- The full `bin/lib/tutor-prompt.md`, `bin/tutor.sh`, capture scripts, and `play-dialog.sh` that became layer 2 of this template's [Three Layer Architecture](Three-Layer-Architecture).
- A conference outreach email at `docs/demo/outreach-email.md` introducing the pattern to course-program collaborators.

## Why it became the upstream model

The demo iterated through several design dead-ends before arriving at the patterns this template encodes:

- A purely scripted Video 2 with pre-written tutor dialog. Worked visually but wasn't a real model talking.
- A single-agent capture (`bin/capture-real-tutor.sh`) — driving live Claude through scripted student turns. Captured real model output, but the conversation broke when the live tutor's questions didn't match what the scripted student turns answered.
- A two-agent capture with both sides live. Worked for the first 9 turns, then both agents broke character into meta-commentary about the demo itself once the natural conversation arc resolved.
- A human-in-the-loop session — me as Claude tutor, the operator as student. Produced the cleanest run, including a real `pinMode(13, INPUT)` typo the tutor caught via wiki citation. This run became the canonical Video 2.
- The two-agent capture refined with [Mistake Planting](Mistake-Planting) to reproduce the human-in-the-loop quality without a human.

The lessons compounded into the design decisions documented across [Course Tutor Pattern](Course-Tutor-Pattern), [OSC 8 Hyperlinks](OSC-8-Hyperlinks), [Auto-Discovery](Auto-Discovery), and [Mistake Planting](Mistake-Planting).

## What this template took, and what was left behind

Took (became layer 2 of [Three Layer Architecture](Three-Layer-Architecture)):

- `bin/tutor.sh`
- `bin/lib/tutor-prompt.md` (generalized — course identity, page list, and facts that were hardcoded in the microelectronics version are now wiki-discovered)
- `bin/capture-real-tutor.sh`, `bin/capture-two-agent-tutor.sh` (with microelectronics-specific student turn arrays preserved as worked examples to be replaced)
- `docs/demo/scenarios/lib/play-dialog.sh` (auto-discovers wiki location, hyperlinks page names inline)
- VHS tape boilerplate
- The "Course tutor mode" CLAUDE.md.template section

Left behind (course-specific, stays in the microelectronics repo):

- The 25-page wiki content itself
- The four SCALE curriculum source PDFs in `docs/curriculum/`
- The rendered MP4s
- The outreach email
- The microelectronics-specific examples in the prompt (red LED V_f ≈ 2 V, PWM pins, etc.) — now expected to come from the wiki at run time rather than from the prompt

## Status of the worked example

Public on GitHub, MP4s rendered, six commits ahead of origin/main at the time this template was forked. Worth studying for any course author building their own tutor — particularly the wiki structure under `wiki/microelectronics-tutor-demo.wiki/` (the typed-edge graph the demo's Scenario 2 walks through is a useful pattern), and the capture scripts' student-turn arrays (showing what kinds of prompts produce good captures).

See also: [Course Tutor Pattern](Course-Tutor-Pattern), [Three Layer Architecture](Three-Layer-Architecture), [Capture Pipeline](Capture-Pipeline), [Mistake Planting](Mistake-Planting).
