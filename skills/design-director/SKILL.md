---
name: design-director
description: >-
  Run a design process — Discover, Define, Deliver — for a surface a person
  will look at: app screen, landing page, dashboard, internal tool, report,
  published artifact, component. Three tiers: a spot check after any UI
  touch, a Review when a screen has slipped, a Redesign for new surfaces.
  Trigger when the user asks for design work by name: "make this look
  better", "less generic", "less AI-looking", "design critic", "critique /
  score this design", "spot check this screen", "has this dropped", "explore
  design directions", "give me options", "polish this", "simplify this", "add
  some personality", "retry the rejected directions", or when a task creates
  a new user-facing screen from scratch. The skill asks the user to confirm
  scope before spending anything beyond a spot check. Do not trigger for
  backend, library, data, or infra work, or for questions that can be
  answered in chat.
---

# Design director

## The three tiers

Every use of this skill is one of three jobs. Decide which before doing
anything else.

| Tier | When | What runs | Model | Stops when | Measured time |
|---|---|---|---|---|---|
| **Spot check** | Any task touched a screen; runs at the end, before "done" | Pairwise against the last shot, rules check against the brief, at most two nudges. No score. | `sonnet` | At most one call; none when the detector finds the page unchanged | ~10 s |
| **Review** | A surface's baseline slipped: spot check escalated, or the user says "make this better" / "this looks off" | The critic loop below on the existing direction, three critic repeats per round, median score | `opus` critic, session model implements | Median ≥ baseline + 1, or two rounds without a full point | ~2 min per round |
| **Redesign** | New surface, or the user wants the highest score the direction can reach | Reference brief, then Discover diverge (three seeded directions, each scored), then the critic loop to plateau | `fable` brief, `opus` critic, session model implements | Plateau: three rounds without a point, or 9/10 | not measured |

Spot check needs no permission; it is the price of touching a screen. Review
and Redesign go through the gate.

## Runtime: Claude Code, Cowork or bb

This skill runs in Claude Code, where it asks with AskUserQuestion and runs
critics as subagents; in Claude Cowork, which runs the Claude Code path as
written; and in the bb agent orchestrator, where it runs on whatever
provider the thread is on — Claude Code, Codex, Pi, or an ACP agent.

**Detect it first:** `BB_THREAD_ID` is set in every bb thread. Set means bb;
unset means Claude Code or Cowork, and everything below applies as written.

In bb, read `references/runtime-bb.md` **before spawning anything and before
asking the gate question**. It is the only reference allowed before the gate,
because the gate itself needs it: it maps every question, spawn and model
alias onto bb's CLI, and it says which provider the critics run on.

**Cowork** is Claude Code with three differences. The shell is the workspace
shell tool, not Bash, and it runs in a Linux sandbox, not on the Mac: run the
scripts through it, and expect `google-chrome` on `PATH` rather than Chrome
in `/Applications` (checked 2026-11-03; `scripts/shot.sh` found it). If
`shot.sh` exits 2 anyway, say so in one line and stop before the critic
rather than critiquing in conversation, because a critic that shares the
builder's context is the thing this skill exists to avoid. And log `cowork`
beside the configuration of every score in the record, as bb logs its
provider: Cowork subagents are Claude models, so the scale is the Claude one,
but the runtime is still named.

## Gate: confirm before spending anything beyond a spot check

Even at Review this process costs real tokens. **Do not read any reference
file, run any script, build any direction, or spawn any subagent until the
user has answered this question.** Ask it with the runtime's question
mechanism — AskUserQuestion in Claude Code, a numbered list in plain chat on
a bb provider without native questions, per `runtime-bb.md` — as the very
first action after the skill loads, even when the user typed the skill name
themselves. The exception is a spot check, which runs without asking.

- Question: "Which tier of the design-director process do you want on this
  task?"
- Options, in this order:
  1. **Review** — keep the current direction, raise it back above its
     baseline. Up to two Opus critic rounds, viewport screenshots, states
     pass scoped to the task. (Formerly "Standard".)
  2. **Redesign** — brief from inspiration, three directions in Discover
     with the seed ceremony, critic rounds to plateau, every state and
     variant screenshotted. For new surfaces, shipped product surfaces and
     marketing pages. (Formerly "Full".)
  3. **Skip** — do the task without this skill. Still look at the rendered
     page before reporting done, show the user a screenshot, and run the
     spot check at the end.

Record the answer in the design record if one is created. If the run is
autonomous and nobody can answer, default to **Skip** and say so in the final
message; never default to Redesign.

Only after the answer, continue with the brief check below.

## Brief check: ask only when the brief is missing

The critic, the spot check and the implementer all work best from a
reference brief (`references/reference-brief.md`). Every run checks whether
the surface has one. When it does, nothing is asked. Only a missing brief
triggers the question below.

**Look first.** Before asking the gate question, check whether this surface
already has a brief: `docs/design/briefs/<slug>.md` (or
`design/briefs/<slug>.md`), or a `Brief:` line in its design record. This is
a file check, not a reference read, so it is allowed before the gate. If a
brief exists, use it and say which one in one line. If the record says the
user declined a brief for this surface, don't ask again.

**Ask when there is none.** Add a second question to the same question as the
gate — one AskUserQuestion call in Claude Code, both lists in one chat
message on bb — so the user answers both at once:

- Question: "This surface has no inspiration brief. How should I make one?"
- Options, in this order, dropping the two that use the current page when
  nothing renders yet (a brand-new surface):
  1. **Use the current page** — screenshot the surface as it stands and
     write the brief from it. Keeps the identity the page already has; best
     for Review. One `fable` call.
  2. **Current page plus my images** — the screenshot plus one to four
     inspiration images the user supplies. Pulls the existing page toward a
     reference; good for either tier.
  3. **I'll provide inspiration** — one to four images of any kind, as
     paths, URLs or pasted files. Best for Redesign, where the current page
     is what is being replaced. Suggest including one product surface.
  4. **No brief** — the critic runs on the aesthetic sentence alone and the
     rules tally is skipped. Recorded, so this surface is not asked again.

If the user chose an option with images but did not supply them in the
answer, ask for them in chat and wait; do not start the tier without them.
Then write the brief as `references/reference-brief.md` describes, before
Discover or the first critic round. The answer holds under every tier,
including Skip: a brief made now is what the spot check reads later.

**Ask about the palette under Redesign.** When the tier is Redesign and
the product defines its colors in code, add a third question to the same
call, whether or not a brief exists:

- Question: "The code defines a palette. Is it decided, or should the
  directions vary it?"
- Options: **Keep it** (the brief uses the code values, and every
  direction shares them) or **Open it** (each direction carries its own
  palette; the code values go to the brief as the current state only).

Record the answer in the design record's axes table. Without an answer,
the palette is open; a palette nobody chose is not a constraint.

**Ask about the register under Redesign.** When the tier is Redesign and
`trends/latest.md` exists in this skill's directory, add a fourth question
to the same call (`references/trends.md`, The register question):

- Question: "A trends digest for [YYYY-MM] exists. What register should
  the directions take?"
- Options, in this order: **Follow it** (build inside the month's default),
  **Counter it** (build against it), **Ignore it** (run as if there were no
  digest), or **Directions differ** (one direction follows, one counters).

Any answer but Ignore pins that digest in the design record. Without an
answer, the directions differ. When `trends/latest.md` does not exist, ask
nothing and say nothing; the scan is optional. Checking for the file is a
file check, allowed before the gate like the brief check.

The spot check, which runs without the gate, does the same look-first check
and asks the brief question on its own the first time it meets a surface
with no brief and no recorded decline.

On an autonomous run with nobody to answer, don't ask: continue without a
brief and say in the final message that the surface has none.

Then continue with the stage router below.

## Why this skill exists

Anshu Chimala's "How to turn your AI into a world-class designer" (Lenny's
Newsletter, Sep 2026) explains most bad AI UI: a model picks the most
probable token at every step, so left alone it produces design-by-committee —
the purple gradient, text left, graphic right, three feature cards. Four
things follow:

1. **Variety has to come from outside the model.** A real random seed does
   what asking for "unique" cannot.
2. **The agent cannot judge its own work.** A separate critic looking only at
   a screenshot can.
3. **AI adds and never subtracts.** Restraint has to be pushed for explicitly.
   Pushed alone, it overshoots: the owner observed on 2026-10-29 that the
   skill's output defaulted to hairline rules, tabular type and whitespace
   whatever the surface, so material has to be pushed for as explicitly as
   restraint.
4. **Taste is the user's contribution.** The user's reactions make it theirs.

A fifth, measured on 2026-09-11 on a bench of eleven real sites, three
critic repeats each: **the critic needs an anchor it cannot
re-derive.** Handed a photograph it dismissed it; asked to translate it, two
models read it differently; given one cached brief written by a stronger
model, both read it the same way every time. And **a score is not a
checklist**: folding rule compliance into the score turned every real site
into a 1. The tiers, the brief, and the split score all come from that day.

The skill also keeps a per-design record so a design can be revisited,
re-scored, or have its rejected directions retried on a newer model.

## Stage router

Decide where to start before doing anything. Starting at Define on a surface
that never had a direction polishes slop; starting at Discover on a design
that already has an identity throws away work.

| Signal | Tier | Start at |
|---|---|---|
| A task changed a screen and is about to report done | Spot check | `references/spot-check.md`, no gate |
| Spot check escalated, or "make this better" on an existing design | Review | **Define**, with a baseline round first if the record has none |
| New surface, no stated aesthetic or reference | Redesign | **The reference brief** from the images the brief check collected, then **Discover** |
| A direction or brief exists, but the render looks like every AI page | Review | **Define** |
| The design has a clear identity; the ask is to ship it | Review | **Deliver** |
| "Retry the rejected prompts", "re-score this", "what did we try" | — | **The design record** (below) |
| "Lighthouse this", "audit accessibility", "is this page accessible" | — | **The Lighthouse pass** in Deliver, standalone, no gate question needed |
| "Scan trends", "what's on trend", "run the trends scan", "is this dated" | — | `references/trends.md`, standalone, no gate question |
| A chart or dashboard is involved | any | Load `dataviz` first, then continue here |
| The output is a published artifact | any | Load `artifact-design` first, then continue here |

Read only the reference the current stage needs, when you reach that stage.

Small audience does not lower the bar. "Internal", "one user", and "pilot"
describe the infrastructure budget, not the interface.

## The reference brief

Read `references/reference-brief.md` when the brief check calls for a brief
(inspiration images, the current page, or both), or when the user hands over
inspiration mid-task.

One `fable` pass over the inspiration set (in bb,
`scripts/bb-critics.sh --role brief`) writes the reference read, a
translation into UI terms, and three to five checkable rules. When the
product defines its colors in code, collect those tokens first and pass
them in; the brief uses the code values instead of estimating colors from a
screenshot. That text is
saved to `docs/design/briefs/<slug>.md` with its hash, and **it is what the
critic and the spot check receive from then on. They never see the images.**
Any image is valid inspiration: a photograph, a painting, a poster, a product
surface. Mix in at least one product surface when you can; rules written
from a photograph alone are not satisfiable by real pages.

A new brief starts a new baseline. Regenerate only when the inspiration set
changes, never to get a better number.

## The aesthetic sentence

One sentence, about feeling and identity, that the critic and the spot check
receive every round. It must name a material or finish: paper, ink, brushed
metal, lacquer, felt, glass, linen, concrete, phosphor, a saturated field, a
photograph. It is the one positive input the critic always has, with or
without a brief. A sentence with no material in it ("clean, precise,
editorial") is the hairline ledger by another name; rewrite it before the
first critic round. With no brief (the No brief answer, Skip, an autonomous
run), this sentence is the whole counterweight. The design record keeps it
under "Aesthetic statement".

## Discover — pick a direction (Redesign only)

Read `references/discover.md` when running this stage.

Write the brief first if there is inspiration, and split its five axes into
fixed and open (`discover.md`, "What the seed is allowed to move"). Then the
ideation ladder and at least three seeded directions, each its own file,
each built and screenshotted, each moving at least two open axes, presented
side by side with a one-line aesthetic statement each. Include one that
seemed too risky. At least one direction carries a filled or textured
material as its finish, not paper and rules; if all three read as the same
white ledger at thumbnail size, the divergence check fails on finish. Run the
divergence check before any critic: if two directions share layout,
components and palette, rebuild before scoring.

**Score every direction before asking.** Each direction gets one Review
critic round: three `opus` repeats, median logged. Show the user the three
shots with their medians and rules tallies, and ask which to pursue. The
score informs; the user chooses. If nobody can answer, take the highest
median, and where two are within a point take the one that least resembles
a default page, and mark the record "chosen by agent". The critic leans
editorial when it scores (see `critic-prompt.md`); a ruled direction that
wins by less than a point has not really won.

Don't "imagine" a seed string; run `scripts/seed.sh`. The point is that the
entropy is not the model's. Never show or hint at the string in the design.

Record the chosen direction, its seed, every discarded one with its score,
and the brief hash in the design record before moving on.

Under Review there is no Discover: the direction is the one the surface has.

## Define — give the design an identity

Even seeded designs lean on stale scaffolding: nav bar up top, hero text left
with a button under it, graphic right. This stage is where the design stops
being "an AI page with a nice palette" and becomes its own thing.

### The critic loop

The implementing agent cannot grade its own work: it sees its code and its
rationale and grades on effort. A separate critic sees only what a user sees.

Each round:

1. **Screenshot to disk** with `scripts/shot.sh <url-or-file> <out.png>`.
   For pages behind a login use `scripts/shoot-auth.mjs <outDir> <baseUrl>
   <route...>` with `SHOT_EMAIL` / `SHOT_PASSWORD` (seed credentials from
   the repo, never the user's own): one Chrome per run, many routes, killed
   on every exit path. `SHOT_WIDTH=390` for mobile, `SHOT_DARK=1` for dark.
   Viewport-sized (1280×1200 for web is the script default), not full page;
   a full-page PNG costs several times the tokens and rarely changes the
   critique. Shoot a second viewport only when the top gap is below the fold.
   For a simulator, use its screenshot action and save the PNG.
2. **Look at the screenshot yourself first.** Overflow, clipped labels,
   overlapping elements, and unloaded fonts are bugs, not design gaps. Fix and
   re-shoot before spending the critic.
3. **Spawn the critic three times**, fresh context each, in parallel;
   critics are cheap. In Claude Code, as `opus` subagents (fall back to a
   second `opus` attempt, not `sonnet`; Sonnet's scores are unstable). In bb,
   `scripts/bb-critics.sh --role critic --repeats 3 --image <png>
   --prompt-file <prompt> --out-dir <dir>`. Each critic gets: the preamble
   (Read-only in Claude Code, "the screenshot is attached" in bb), the
   screenshot, the aesthetic statement, the **brief text** if one exists, and
   the pinned trends digest's register tells if the record pins one.
   No inspiration images, code, implementation notes, previous critiques,
   round number, or effort.
4. **Use the fixed prompt** in `references/critic-prompt.md`, unchanged from
   round to round, or the scores stop being comparable. Take the median
   score; take the gaps from the median critique; log the spread and the
   rules tally.
5. **Apply the top three gaps, subtraction first** — three, not the list
   (the volume cap below). Treat each gap as a diagnosis,
   not a prescription: when the critic says "add a section", ask whether
   removing or restructuring something solves the same gap. An added section
   is the next round's AI tell. The reverse holds too: when three rounds of
   gaps have all been removals, or the screen has no fill, weight or finish
   left, the loop is converging on a hairline ledger. The next instruction
   names what to add from the brief's vocabulary or the aesthetic sentence's
   material before any further cut (`critic-prompt.md`, Reading the output).
   A rule that fails is a to-do for the tally, not a reason the score is
   low; fix it when it is also a gap.
6. **Repeat**, within the cap.

Stopping rules, fixed before round one:

- **Review:** stop when the median is at least one point above the surface's
  baseline, or after two rounds that did not gain a full point. Report the
  score history, the rules tally, and remaining gaps to the user and stop.
  More rounds only when the user asks.
- **Redesign:** stop at 9/10, or when three consecutive rounds fail to raise
  the median by a point. Update the baseline row with the final median.
- **Read the top gap's altitude.** If the highest-ranked gap is about
  composition or structure, a polish round will not move the score; change
  the layout or go back to Discover.
- **Never tell the critic the target score or the baseline.**
- **Scores compare only within one configuration**: same prompt, same
  critic model, same brief hash, the same pinned trends digest hash when
  there is one, and in bb the same provider. Changing any
  of them starts a new baseline row; say so in the record. In bb, log the
  configuration string `bb-critics.sh` prints next to every score.

When four or more professional examples of the same surface exist, the
ranking variant in the critic prompt is a better baseline round than the
absolute one.

Log every round in the design record: round, date, tier, model, median score
and spread, rules passed, top three gaps.

### Generated media

Read `references/media-generation.md` only when the critic flags flat or
fake-rich visuals, or when the direction obviously wants imagery. Look for
`.env.agents` in the repo root; if there is no key, say so in one line and
use the fallbacks in that reference. Do not stall or ask the user to paste a
key into chat.

## Deliver — polish into something people will use

Read `references/deliver.md` when running this stage.

**Subtract first.** For every element ask: *what breaks if this is gone?* If
"nothing", it goes. Glows, gradient backdrops, labels that repeat an image,
containers around single items, decorative dividers, a subhead under every
headline.

**Prefer native components.** On iOS, iOS controls. On the web, the design
system if there is one.

**Remove the AI tells** using the two lists in the reference, overdone and
under-made; both are checked. Subtraction has a floor, the brief's
translation or the material the aesthetic sentence names, and stops there.
When the brief calls for filled cards, soft radii, or a saturated field,
those are not tells on this surface, and a page stripped of them is.

**Design the states that the task touches.** Empty, loading, error, partial,
and "nothing to do here" are designed screens. Under Review, build and
screenshot the states the task actually introduces or changes, and list the
others as unstyled in the final message rather than reporting the surface
complete. Under Redesign, every state gets built and screenshotted, plus
long-text, narrow-viewport, and dark-mode variants.

### Lighthouse pass

Runs once per web surface after the critic loop and the subtraction pass,
before anything goes to the user. It is mechanical, not aesthetic: the critic
judges taste, Lighthouse catches the things taste misses — contrast ratios,
missing labels and alt text, tap-target size, heading order, layout shift,
and a page made slow by generated media. Skip it with one line for
non-web surfaces (simulator, native).

1. Run `scripts/lighthouse.sh <url-or-file> <out-dir>` against the default
   state. Local files are served automatically; pages that need the app
   running get the dev server URL. Output is a scores table, the failing
   accessibility / best-practices / SEO audits, and the core performance
   metrics; the full JSON and HTML reports land in `<out-dir>`.
2. **Accessibility is a gate at 90.** Fix every failing accessibility audit
   in the design's own vocabulary (the accent that fails contrast gets a
   darker step of the same hue, not gray), re-run once, and stop. This is
   mechanical work; a `sonnet` subagent may do it. Do not spend a critic
   round on it, and do not let the fixes reintroduce a tell.
3. **The other three are reported, not gated.** Performance below 80 on a
   page that gained generated media or motion means the media is too heavy;
   compress, lazy-load, or add a poster frame before sign-off. Best-practices
   and SEO failures get fixed when the fix is a one-liner and listed
   otherwise.
4. Log the scores in the design record's Lighthouse table and include the
   table in the final message with the screenshots.

The script emulates desktop by default to match the 1280px screenshots.
Under Redesign, or when the surface is mobile-first, run it a second time
with `mobile` as the fourth argument and log both rows.

**Show the user before any PR.** Screenshot every touched surface and get
their judgement. Never track design status on the PR itself.

**End with a spot check.** Every tier, every task that touched a screen: the
spot check's row is the last thing added to the record before "done".

In a repo that keeps decision records, design decisions go in `docs/design/`.

## The spot check

Read `references/spot-check.md`. It starts with the brief check above:
use the surface's brief, or ask once if it has none and no recorded decline.
Next, `scripts/detect.mjs` takes the shot and measures the page in one
Chrome launch, with no model call; on a page unchanged since the last shot
with nothing to flag, it makes the Sonnet call unnecessary. Its findings go
to the builder and the record and never reach a critic.
Then one `sonnet` call at the end of any task that changed a screen, whether
or not the skill was otherwise invoked (in bb,
`scripts/bb-critics.sh --role spot --repeats 1`):
pairwise against the last screenshot of that surface, the brief's rules
tally, and at most two nudges. No score. Apply the top nudge if it is a
one-line change. Escalate to a Review when the pairwise verdict is clearly
"worse", a rule regressed, the same nudge has been logged three times, or
the screen has no fill, weight or finish left that the aesthetic sentence
or brief names.

## Trends

A monthly scan of new sites from public design galleries, read by one
`opus` pass into a digest (`references/trends.md`). The digest lives in
`trends/` in this skill's directory: `trends/YYYY-MM.md` per month,
`trends/latest.md` as a copy of the newest. A digest is a fashion read, not
taste: what most pages share this month is the default that reads as
"AI-made" six months later, so it is as much a list to avoid as a list to
follow, and the user decides the register. The brief writer and Discover
get the digest; the critic gets only its register tells and reports a
`Register:` line that never feeds the score; no critic ever sees the sites
or the screenshots, and the spot check gets nothing. A design record pins
the digest it started with, by path and hash, until the loop ends. A cloud
routine runs the scan on the first of each month and opens a pull request;
merging it is how the owner accepts a digest.

## The design record

Every design gets a record, created at Discover (or at the first Review) and
updated through Deliver. Copy `assets/design-brief.md` to:

- `docs/design/<slug>.md` when the repo has a `docs/` directory
- `design/<slug>.md` when it doesn't
- the scratchpad for a one-off artifact, mentioned in the final message

It tracks the aesthetic statement, the inspiration set and brief hash, the
seed and direction, directions explored with screenshots and scores, the
**baseline** per surface, the critic history with median, spread and rules
tally, the spot log, what was cut in Deliver, and a **rejected prompts**
table with the model and date each was tried. Models improve every few
months; a direction that failed on today's model may work on the next one.

When the user says "retry the rejected directions", "re-score this", or "what
did we try on this page": read the record first, then act. Re-scoring is one
Review critic round (three repeats) against a fresh screenshot, appended to
the history and compared to the baseline row with the same brief hash.
Retrying is running the rejected prompts through the current model and
updating the table.

## Model roles

| Role | Model | Why (measured 2026-09-11) |
|---|---|---|
| Reference brief | `fable`, else `opus` | Written once, read hundreds of times; the two-image brief resolved a dark photograph against a light page into one coherent direction with attainable rules |
| Trends digest | `opus`, else `fable`, one call a month | One vision pass over about thirty screenshots; a read, not a score, so repeats are not needed |
| Spot check, pairwise | `sonnet` | 10 s; 20/20 on known regressions, no order bias, 91% rule agreement with the Opus critic |
| Scoring critic (Review, Redesign) | `opus`, three repeats, median | Widest useful range (3–8) and 8 of 11 samples within a point across repeats; Sonnet compressed to 3–6 and bounced 1–7 on one sample |
| Critic synthesis pass | none | A Fable pass over Sonnet plus Opus critiques sharpened the gap text but left the score where it was, at six times the cost |
| Ideation (Discover) | the session model | Needs the user's context and taste |
| Implementer | the session model, or `sonnet` for mechanical rounds | Must execute a direction well |
| Implementer | never `haiku` | Too small to hold a direction across a page |

### Models

`fable`, `opus`, and `sonnet` are Claude Code subagent model aliases, passed
when spawning a subagent. Where `fable` is unavailable, use `opus` for the
reference brief. Never substitute `sonnet` for a scoring critic, and never
use `haiku` as an implementer.

The aliases follow the newest release: as of 2026-12-23 `opus` is Opus 5.6,
`sonnet` is Sonnet 5.6 and `fable` is Fable 5.2. The table above was measured before those models
and has not been re-run on them. Log the version the critic ran on
(`opus-5-6`), not the bare alias, and treat a new version as a new critic
model: re-score the surface for a new baseline row before comparing.

In bb the aliases resolve per `references/runtime-bb.md`: on the `claude-code`
provider they map to the catalog ids, and on any other provider to that
catalog's equivalent. A non-Claude provider is an **uncalibrated
configuration** — the table above was measured on Claude models, so its
scores stand on their own and are never compared with Claude ones.

## Resource budget (a laptop is the build machine)

A design pass once made a Mac unusable: seven implementers ran in parallel,
each with its own multi-process headless Chrome, each running `tsc`,
`eslint` and the full test suite at once against a single dev server that
recompiled on every edit, and one Chrome was never killed. These limits are
not advisory:

- **At most two implementers at a time.** Fan screen groups out in batches
  of two (`pipeline` over a list of pairs, or a `parallel` of two thunks per
  round). Critics are cheap and may run wider (three repeats in parallel is
  the norm); implementers may not.
- **One Chrome per screenshot run, never per agent.** Use the scripts here;
  they cap renderers, cap the heap, and kill Chrome in `finally` and on
  signals. Never launch Chrome by hand from an agent prompt.
- **Checks scale with ownership.** An implementer runs `tsc --noEmit` and
  `eslint` on its own files. Exactly one agent — the last one, or the
  Deliver pass — runs the full test suite and the build.
- **Sweep before you report.** End every workflow with `pgrep -f
  remote-debugging-port` and kill anything the run started. An orphaned
  headless Chrome from a dead agent was found six days later.
- If the run needs more than four implementers to finish in reasonable
  time, that is a sign to serialize by screen, not to widen.

## Volume cap (owner's rule, 2026-10-21)

A review that returns a wall of findings reopens the build instead of
closing it: on 2026-10-21 three critic and review passes returned 24
findings at once, every one was dispatched, and the close-out became a
second build. So:

- The implementer gets the **top three gaps** from a critic round, never the
  whole list; the rest stay in the record as the next round's candidates.
- A critic round and a code review (the `finish` skill's three lenses) never
  run at the same time; one finishes and is triaged before the other starts.
- When a round or a review yields more than about five actionable items,
  **show the user the triaged short list and the deferred remainder before
  dispatching any of it**, and before starting another round.

## What not to do

- Don't skip the gate, and don't run Redesign because it seems warranted;
  the user chooses. The spot check is the only thing that runs unasked.
- Don't hand an implementer more than three gaps at once, and don't start a
  new round or a review while another's findings are still being fixed.
- Don't skip the brief check, and don't ask when a brief already exists. A
  surface with no brief gets asked once, and the answer, including "no
  brief", goes in the record.
- Don't run more than two implementers at once or launch a Chrome per agent;
  see Resource budget.
- Don't hand the critic code, diffs, previous critiques, the inspiration
  images, detector findings, or a trends digest's sites and screenshots. It
  gets the screenshot, the aesthetic sentence, the brief, and the pinned
  digest's register tells.
- Don't let a brief guess colors the code already defines. Collect the
  palette tokens and pass them to the brief writer.
- Don't reuse a critic context across rounds or across repeats.
- Don't edit the critic prompt or regenerate the brief mid-loop to get a
  better score.
- Don't fold the rules tally into the score, or read a score as a tally.
- Don't use `sonnet` for a score, and don't put a score in a spot check.
- Don't compare scores across different prompts, critic models, or briefs.
- Don't compare scores across providers. A Codex critic and an Opus critic
  are two configurations, not one scale; log the provider next to the score.
- Don't fake richness with glows, gradient orbs, or blurred blobs.
- Don't "imagine" a seed string. Run the script.
- Don't build three directions as one page with a switch, a theme toggle,
  or CSS variants. Each direction is its own file. Three skins of one
  layout is one direction, and the critic will score it three times.
- Don't treat a palette as fixed because it is in code. Fixed means
  decided: a brand, a kept element, or the user's answer to the palette
  question. Under Redesign an undecided palette varies per direction.
- Don't let a pinned palette close the other axes. Composition, hierarchy,
  density and material stay open for Discover unless the brief says
  otherwise; if every axis is fixed, the tier is Review, not Redesign.
- Don't report a screen as done because tests pass. Done is when the user has
  seen the screenshot, the spot check has run, and the user has said so.
- Don't let "internal" or "pilot" talk you into browser defaults.

<!-- Maintainers: Claude Code replaces `$` followed by a digit in this file
with the skill's arguments, so write money as "N USD", never with a
leading dollar sign. The reference files are read with the Read tool and are
not affected. -->
