---
type: index
up: "[[Home_llm-wiki-tutor-template]]"
---

# Log — llm-wiki-tutor-template

Chronological record of wiki activity.

## [2026-05-20] create | Wiki initialized
- by: Chris Sweet
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-05-20] ingest | Design decisions and lineage from microelectronics demo
- by: Chris Sweet via claude-code
- Filed seven content pages capturing the design decisions made while generalizing the [microelectronics-tutor-demo](Source-Microelectronics-Demo) into a reusable template
- Three-Layer-Architecture documents the llm-wiki / generic tutor / course content split that determined this is a separate template rather than an upstream PR to llm-wiki-memory-template
- Course-Tutor-Pattern records the six load-bearing rules of the Socratic tutor prompt
- OSC-8-Hyperlinks records the rendering-decision lineage (failed [[show:]] markers, failed References: blocks, current OSC-8 inline approach), important for any future session considering a redesign
- Auto-Discovery records what is wiki-derived at runtime (location, URL, page list, course identity) vs what a course author must still author (wiki content, capture-script student turns, persona)
- Mistake-Planting records the two-agent capture pattern where the student persona reads the wiki's troubleshooting content and plants one plausible mistake — the pedagogical insight that gave the demo its standout teaching moments
- Capture-Pipeline catalogs the capture / replay / VHS-render stages and the play-dialog.sh dialog directive format
- Source-Microelectronics-Demo points at the worked example with its iterative dead-ends documented for future reference
