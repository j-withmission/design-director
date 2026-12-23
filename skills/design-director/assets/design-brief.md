# Design record: [title]

Slug: `[slug]`
Created: [YYYY-MM-DD]
Status: discover | define | deliver | shipped | parked

## Surfaces

Which screens, pages, or artboards this record covers. One line each, with
the route or file.

-

## Aesthetic statement

One sentence. This is the line the critic receives every round, so make it
about feeling and identity, not features, and name a material or finish:
without one the loop drifts to hairline rules and whitespace. Example: "A
field notebook from a 1970s geological survey, precise and a little
weathered: soft paper, pencil, one red ink stamp."

>

## Seed and derived direction

Seed: `[output of scripts/seed.sh — never shown in the design]`

How the seed was read:

| Seed feature | Read as |
|---|---|
| | |

Brief axes (fixed = decided by the user, a brand, kept elements or the
brief's Resolution; open = where directions differ):

| Axis | Fixed / open | Decided by |
|---|---|---|
| Palette | | |
| Composition | | |
| Hierarchy | | |
| Density | | |
| Light and material | | |

Resulting direction (palette, layout principle, type, motif, motion):

## Inspiration and the reference brief

Inspiration images, any kind, saved under `docs/design/refs/`. The critic
never sees them; it sees the brief written from them
(`references/reference-brief.md` in the design-director skill).

| Image | Kind (photo / painting / product surface / other) | What it is here for |
|---|---|---|
| | | |

Brief: `docs/design/briefs/[slug].md` · source: images | current page | both | declined · palette: code (`[file]`) | images · model: · date: · hash:

Kept elements (confirmed by the owner, passed to the brief writer):

-

Regenerating the brief (new images, palette or kept elements) starts a new baseline; scores across
briefs are not comparable.

## Trends digest

The month's register read (`references/trends.md` in the design-director
skill), pinned when the register question is answered and kept until the
loop ends. A newer digest landing mid-loop does not change this line. Cite
the dated file, never `latest.md`.

Digest: `trends/YYYY-MM.md` · hash: · pinned: [date] · register: follow | counter | ignore | directions differ (decided by: user | default)

## Baseline

One row per surface. The baseline is the median of three critic scores from
the last accepted Review or Redesign round, valid only for the configuration
in the row.

| Surface | Baseline (median) | Rules passed | Brief hash | Configuration | Date | Set by (round) |
|---|---|---|---|---|---|---|
| | | | | | | |

Configuration is the critic model, and outside Claude Code the runtime too:
`opus-5-6` in Claude Code, `cowork/opus-5-6` in Cowork, `claude-code/claude-opus-5-6/high`
or `codex/gpt-5.6-sol/high` in bb. When a trends digest is pinned, its hash
follows: `opus-5-6 · digest 3fa9c2e81b07`. Write the
version, not the bare `opus` alias, which moves to each new Opus. Scores from two configurations are two
scales; never compare them or carry a baseline across them.

## Directions explored

Every direction rendered in Discover, including the ones not chosen. Keep the
screenshots; they are the fastest way to explain the decision later.

| Name | Seed | File | Open axes moved | Register (follows / counters / neither) | One line | Screenshot | Chosen? |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Each direction is its own file. Divergence check (per pair, what differs at
thumbnail size; rebuilt if two shared layout, components and palette):

-

Why the chosen one won, in the user's words if possible:

## Critic history

One row per Review or Redesign round. The critic prompt is
`references/critic-prompt.md` in the design-director skill and is not changed
between rounds. Score is the median of three repeats; spread is min–max.
Rules passed is the brief's tally and never feeds the score. Configuration
carries the digest hash when one is pinned, as in Baseline. Register is the
critic's Register line when a digest is pinned (median critique); it never
feeds the score either.

| Round | Date | Tier | Configuration | Score (median) | Spread | Rules passed | Register | Top 3 gaps |
|---|---|---|---|---|---|---|---|---|
| 0 (baseline) | | | | | | | | |
| 1 | | | | | | | | |

Stopped because: [baseline + 1 reached / two rounds without a point / plateau over three rounds / reached 9]

## Spot log

One row per spot check (`references/spot-check.md`). Pair verdict compares
against the previous row's screenshot.

| Date | Surface | Configuration | Pair verdict (better / same / worse, margin) | Rules passed | Detector | Top nudge | Applied? | Screenshot |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

Detector is `scripts/detect.mjs`, run before the Sonnet call and written as
findings · compiled rules passed/total (`0 · 3/3`); "skipped: unchanged" in
the pair verdict column means the detector found the page unchanged since
the previous shot and nothing to flag, so no model ran.

## Media generated

Images, video, or textures produced for the design, how they were made, and
where they live. Note the provider and model so they can be regenerated.

| Asset | Provider / model | Prompt summary | Path |
|---|---|---|---|
| | | | |

## Cut in Deliver

What was removed, and what would have broken if it stayed (usually nothing).
This list is the evidence that a subtraction pass happened.

-

## States

Each designed state, with a screenshot path. Missing rows mean missing
screens.

| State | Screenshot |
|---|---|
| Default | |
| Empty | |
| Loading | |
| Error | |
| Partial | |

## Lighthouse

One row per web surface, run after the critic loop and the subtraction pass.
Accessibility must be 90 or above before sign-off; the other three are
reported. Report files live next to the screenshots.

| Surface | Date | Perf | A11y | Best practices | SEO | Fixed after run | Report |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## Rejected prompts

Directions that sounded wrong, were tried, and failed on the model of the day.
Keep every one. Retry them when a newer model ships; the ones that fail
hardest are often the ones that work first.

| Prompt (short) | Model tried | Date | Why rejected | Retry when |
|---|---|---|---|---|
| | | | | |

## Open questions

Decisions deferred to the user, or things the critic kept flagging that the
team chose to keep.

-
