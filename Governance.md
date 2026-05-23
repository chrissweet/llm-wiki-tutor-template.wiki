---
type: synthesis
up: "[[Home_llm-wiki-tutor-template]]"
related: "[[Three-Layer-Architecture]]"
tags: [governance, template, variants, maintenance]
---

# Governance

How to decide what belongs in the base `llm-wiki-memory-template`, in this tutor variant, in a sibling variant (e.g. codebase onboarding, grant authoring), or in a single instantiated project — and how variants stay in sync as the base evolves.

## Why this matters

As the wiki-llm pattern proliferates beyond the original course-tutor use case (codebase onboarding, grant authoring with Word handlers, SIMBA work, multiple SCALE courses), each new use surfaces features that *feel* general but only apply to one variant. Without a governance rule, two failure modes appear quickly:

- **Feature creep in the base.** Tutor-specific or grant-specific behavior leaks into `llm-wiki-memory-template`, bloating it for users who don't need it.
- **Drift across variants.** Two variants reimplement the same generic feature in incompatible ways because neither thought to push it upstream.

The decision rule below preempts both.

## Where a feature belongs — the layer rule

A new feature gets placed by answering one question first:

> Would a project that has nothing to do with the variant's specific behavior *still* benefit from this?

| Answer | Layer | Examples |
|---|---|---|
| Yes — useful for any wiki-llm project | **Base** (`llm-wiki-memory-template`) | Wiki schema, `init-wiki.sh`, `/wiki-source` slash command, settings.json security model, agent overlays, instantiation script |
| No — only relevant to *this variant's* behavior contract | **Variant** (e.g. this tutor template, an onboarding template) | Socratic system prompt, two-agent capture, mistake-planting pattern, OSC 8 inline hyperlinks, `bin/tutor.sh` launcher |
| No — only relevant to *one specific instance* | **Per-project** (the instantiated repo) | Course concept pages, curriculum source PDFs, captured demo dialogs, course-specific student persona text |

The phrase to internalize is "behavior contract" — what does this layer *do* that distinguishes it from the layer above? Anything that defines the contract belongs in that layer. Anything below the contract belongs to instances of it.

## When to add a variant vs. when to add a feature flag

If a new use case can be served by an existing variant *with a small switch* (env var, CLI flag, optional file), add the flag. If it needs a different behavior contract, fork a new variant.

Concrete criteria for a new variant rather than a feature flag:

- The system prompt's load-bearing rules would conflict with an existing variant's. (Example: a grant-authoring variant wants Claude to *write the document for the user* — directly contrary to this tutor template's "never deliver the answer.")
- The CLAUDE.md "mode" section would mislead a reader about which audience the repo serves.
- The capture/render or other infrastructure differs in shape, not just content. (Example: codebase onboarding may not need recorded MP4s at all — terminal sessions, yes; rendered videos, probably not.)

Concrete criteria for a feature flag rather than a new variant:

- Same prompt, same launcher, same CLAUDE.md mode, but one knob differs (e.g. `--no-mistake-plant` for a course author who wants a clean confirmation-only demo).
- The "differs" lives in `bin/lib/tutor-prompt.md` or `bin/capture-*.sh` as a parameter, not a fork.

When in doubt: prefer the variant fork over the flag. Flags accumulate; variants stay small.

## Rebase discipline (keeping variants synced to the base)

Variants like this template inherit from `crcresearch/llm-wiki-memory-template`. The base evolves (new agent overlays, schema additions, security improvements). Variants should pull those improvements periodically.

The procedure:

1. **Periodically run** the base template's `scripts/update-from-template.sh` (or its equivalent) against this variant's checkout. Generic content (wiki infrastructure, slash commands, etc.) is replaced; variant-specific content (the Socratic prompt, capture scripts, tutor-mode CLAUDE.md section) is preserved by virtue of not being in the upstream's content set.
2. **Resolve conflicts toward the variant's distinguishing layer.** If an upstream improvement would erase a variant-specific addition, the variant's addition wins; the upstream improvement gets re-applied around it.
3. **Document each rebase in the variant's log.** `## [YYYY-MM-DD] rebase | from base @<sha>` with a bullet for each non-trivial conflict.

Variants should *not* maintain forked copies of files that the base owns. If a base file needs a variant-specific change, that's a signal: either the change belongs upstream (push it back), or the variant needs a new file alongside the base file rather than replacing it.

## When a feature "graduates" from variant to base

A feature that started as variant-specific can become general enough to upstream. The trigger:

- Two or more variants implement essentially the same thing.
- Or a base-level user (someone not using any variant) asks for it.

When that happens, push the feature upstream to `llm-wiki-memory-template`, then delete it from the variants on the next rebase. The variant's repo log entries become the historical record of where the feature originated.

## Ownership and drift detection

Each variant should have a named maintainer responsible for the rebase cadence and the "graduate to base" decisions. Without an owner, drift happens silently — variants reinvent each other's wheels and never feed improvements upstream.

A lightweight drift detection: each variant runs `scripts/check-template-version.sh` (or equivalent) periodically and reports the result. If three variants are all 50 commits behind base, that's a signal the base has been changing fast and a coordinated catch-up rebase is overdue.

## Open questions

- **How are variants discovered?** A registry in the base template's README, or a tag convention on GitHub, or just word-of-mouth? Today: word-of-mouth.
- **Versioning.** Do variants pin to a base SHA / tag, or always rebase to base's HEAD? Today: HEAD on update, no formal versioning.
- **Cross-variant features.** What if a feature is useful to two variants but not all? E.g., the demo capture pipeline is potentially useful to a codebase-onboarding variant but not to a grant-authoring variant. Today: keep in the variant where it originated; the second variant copies if needed and we revisit if a third variant wants it.

These are worth resolving as the variant population grows beyond two or three.

See also: [Three Layer Architecture](Three-Layer-Architecture), [Course Tutor Pattern](Course-Tutor-Pattern), [Source — Microelectronics Demo](Source-Microelectronics-Demo).
