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

## [2026-05-23] ingest | Governance for proliferating variants
- by: Chris Sweet via claude-code
- Filed [Governance](Governance) synthesis page in response to the wiki-llm pattern spreading beyond the initial course-tutor use case (SIMBA grant authoring with Word handlers, codebase onboarding via Caleb's suggestion, multiple SCALE courses post-symposium)
- Documents the layer rule for placing new features (base / variant / per-project), criteria for forking a new variant vs adding a feature flag, rebase discipline for keeping variants in sync with the base, the trigger for graduating a feature from variant to base, and ownership / drift-detection practices
- Open questions section flags three not-yet-decided items (variant discovery, versioning, cross-variant features) worth resolving as the variant population grows

## [2026-05-23] update | Move Governance to base wiki, leave cross-reference
- by: Chris Sweet via claude-code
- The Governance page filed earlier today belonged in the base template's wiki (crcresearch/llm-wiki-memory-template/wiki/), not in this variant's wiki — governance is a meta-pattern coordinating multiple variants and the base wiki is the right home for coordinator content
- Deleted Governance.md from this wiki (canonical version now lives at https://github.com/crcresearch/llm-wiki-memory-template/wiki/Governance)
- Replaced the Home and Index entries with a one-line pointer to the base wiki's Governance so cross-references still resolve
- Added the same pointer to Three-Layer-Architecture's "See also" since that is the closest topical page
- This is itself a clean illustration of the variant-to-base graduation rule Governance describes: content useful to base-level readers moved upstream
