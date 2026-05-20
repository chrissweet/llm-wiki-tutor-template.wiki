---
type: synthesis
up: "[[Home_llm-wiki-tutor-template]]"
related: "[[Course-Tutor-Pattern]]"
tags: [pedagogy, capture, student-persona]
---

# Mistake Planting

A pedagogical pattern for the two-agent capture (`bin/capture-two-agent-tutor.sh`): the student persona reads the course wiki's troubleshooting / common-mistakes content before responding, catalogs 3-5 plausible mistakes that fit its knowledge level, and plants one of them naturally during the session. The tutor then catches and walks back the mistake via wiki citation — which is the most pedagogically interesting moment a demo can show.

## Why this exists

The very first two-agent capture (without mistake-planting) was structurally correct but pedagogically flat: the student got everything right, so the tutor just confirmed and moved on. No "catch a bug" moment, no demonstration of the wiki being used to surface a known student pitfall.

When a real human played the student role in a separate capture session, they made *real* mistakes (e.g., typing `pinMode(13, INPUT)` when they meant `OUTPUT`) and the tutor caught them via wiki citation. That moment was the demo's standout beat. The two-agent capture needed to reproduce it without a human in the loop.

## How the pattern works

The student persona prompt (in `bin/capture-two-agent-tutor.sh`) includes:

> Before answering the tutor's first deep question, search the wiki for content about common student mistakes — pages or sections with names like Troubleshooting, Common-Mistakes, FAQ, or sub-sections within concept pages titled "Common mistakes" or "Common gotchas" or "The bug from the troubleshooting Q&A". Catalog 3-5 plausible mistakes that fit your knowledge level. During the session, plant ONE of these mistakes naturally — make the mistake when you produce the relevant artifact, and let the tutor's Socratic questioning surface and correct it.

Key properties:

- **Course-specific without code change.** The mistakes come from the wiki, not from the script. New courses don't have to edit the persona — they just populate their wiki with troubleshooting content (which good courses do anyway).
- **Plausible mistakes, not egregious ones.** The persona is instructed to plant *one believable error* — the kind a real student would make on a first try — not to derail the session with confusion.
- **Acknowledge naturally.** When the tutor catches the mistake, the student says something like *"oh right, let me fix"* and produces the corrected version. One mistake per session, not more.

## Demonstrated outcomes

When this pattern was added to `bin/capture-two-agent-tutor.sh`, captured sessions started reliably producing two real teaching moments per recording. Examples from the microelectronics demo:

- Student writes `R = 5 / 0.020 = 250 ohms` (forgot to subtract V_f). Tutor: *"you have all three numbers right, but check your algebra again."* Student corrects.
- Student writes `const int bluePin = 12;` (non-PWM pin). Tutor reads the `analogWrite-for-PWM` page, quotes the PWM-pin list, points out that D12 isn't in it. Student moves blue to D11.

Both mistakes are direct entries from the curriculum's troubleshooting Q&A — the wiki already documented them as "things students get wrong"; the persona just made the student *do* one.

## Course-author requirement

For mistake-planting to work in a new course built on this template, the wiki must contain troubleshooting or common-mistakes content the student persona can find. Two conventions that work:

- A dedicated page named `Troubleshooting`, `Common-Mistakes`, or `FAQ`.
- Sub-sections within concept pages titled `Common mistakes`, `Common gotchas`, `The bug from the troubleshooting Q&A`, or similar.

The persona's heuristic search picks up both. If the wiki has no such content, the persona falls back to making generically plausible mistakes — usable, but the demo is sharper when the mistakes match the curriculum's actual known pitfalls.

See also: [Course Tutor Pattern](Course-Tutor-Pattern), [Capture Pipeline](Capture-Pipeline), [Source — Microelectronics Demo](Source-Microelectronics-Demo).
