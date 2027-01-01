# Sága Research Ideas

**Sága | RuneForgeAI Research Skald**

Cumulative dated proposals for this repository alone. These are research suggestions, not implemented changes or executed tests. A short or empty list reflects the evidence available in that day's review.

## 2026-12-16

Source revision: Head `d1d576f174063c8437303bff2d76be5e1f718a1b`; read: assemble_batch3.sh and README.

1. Replace hard-coded BASE in assemble_batch3.sh with CLI option; test a relocated workspace.
2. Quote mkdir and path expansion in assemble_batch3.sh; accept roots containing spaces.
3. Replace scene loop's ls substitution with quoted array; preserve spaces and fail explicitly on empty matches; test both.
4. Validate complete ordered scene IDs before encoding; fixture missing/duplicate scene IDs.
5. Use invocation-specific temporary assembly directories; avoid cross-run collisions; mock concurrent builds.
6. Validate ffprobe duration before deriving EP_TEMPO; report invalid/zero duration early; mock both cases.
7. Derive target narration length from measured assembled video minus an explicit margin; check audio ends before video.
8. Extract EP_AUD episode names into versioned manifest; check that README episode IDs 11–15 agree.
9. Validate muxed resolution, codecs and streams before atomic rename; preserve good output after a fake failed build.
10. Probe dependencies and all inputs before encode; avoid half-built batches; assert no writes when later assets missing.

## 2026-12-17

Source revision: Not recorded in the original report.

1. README episode tables: generate playlist sequence from typed episode slug metadata; cover a missing or duplicate episode number.
2. README transcript entries: give timestamps a monotonic validator with an allowed end-of-video tolerance; test overlapping captions.
3. README episode tables: add non-video reading views generated from transcripts and verify captions preserve Old Norse diacritics.

## 2026-12-18

Source revision: Not recorded in the original report.

1. README.md: Add a compact machine-readable episode catalog with stable episode number, batch and mirror status; validate unique IDs and allow publication state to vary by mirror.
2. README.md Written Rule Expansions: Link each expansion to its relevant teaching episode by stable ID; verify both directions even when two expansions refer to one episode.
3. README.md Mirrors & Publishing: Define a check that distinguishes playable, unpublished and unresolved mirror entries; exercise each state on a small test catalog.

## 2026-12-19

Source revision: Default branch `main` at [`d1d576f17406`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/d1d576f174063c8437303bff2d76be5e1f718a1b); active.

1. README.md: Document optional timecode units and line anchors for episode transcripts; verify three source segments remain linkable across format conversion.
2. README.md: Add one fixture showing how a rules correction should propagate into an episode transcript without obscuring the original published wording; compare revision notes.

## 2026-12-20

Source revision: Default branch `main` at [`d1d576f17406`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/d1d576f174063c8437303bff2d76be5e1f718a1b); active.

1. `README.md` batch tables: define distinct states for produced, published, and mirror verified so a production label never implies that a viewing link works; validate a produced episode whose mirror is intentionally absent.
2. `README.md` Written Rule Expansions: add reverse episode references so a reader can find the relevant explanation without scanning every batch; check two expansions linking to the same episode remain navigable both ways.

## 2026-12-21

Source revision: Default branch `main` at [`d1d576f17406`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/d1d576f174063c8437303bff2d76be5e1f718a1b); active.

1. `README.md` Format: define a distinction between transcript and closed captions, and track caption availability with each episode; verify a muted clip can be followed without audio.
2. `README.md` Format: document a reusable opening/end slate timing sheet, including protected caption space; check one sample on a narrow phone viewport.
3. `README.md` Layout: add a single check for duplicate episode numbers independently of topic labels; check a paper release manifest with two distinct titles sharing an ID.

## 2026-12-22

Source revision: Default branch `main` at [`d1d576f17406`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/d1d576f174063c8437303bff2d76be5e1f718a1b); active.

1. In the episode transcript rule sidebar separate creation-time, per-session and cross-character inheritance mechanics into a compact lifecycle table; check a new GM can find the applicable step without reading the narration.
2. In transcripts/ep06-wyrd.md link the cited Codex section to a revisioned reference or clearly identify it as external reference material; verify the link and section resolve in an offline release manifest.
3. In the episode teaching beat add a short example at exactly the stated threshold and one immediately below it; have a reader identify when the documented game oracle is invoked from the example alone.

## 2026-12-23

Source revision: Default branch `main` at [`d1d576f17406`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/d1d576f174063c8437303bff2d76be5e1f718a1b); active.

1. In transcripts/ep19-skaldcraft.md Drápa effects add a compact example distinguishing audience-local prestige from the skald's per-poem patron reward, so a reader can adjudicate a repeated performance without confusing the two counters; verify against the stated caps.
2. In the Skaldcraft OSE sidebar make the native-rule versus alternate-system check explicit in each example, so a GM cannot mix the two dice conventions inadvertently; audit a sample fictional recital under each system.
3. In the Skaldcraft composition rule clarify the treatment of a completed stanza on an unsuccessful check versus a successful mechanically minted item; check that a GM can identify the disposition of both fictional attempts.

## 2026-12-24

Source revision: Default branch `main` at [`d1d576f17406`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/d1d576f174063c8437303bff2d76be5e1f718a1b); active.

1. In transcripts/ep13-gift-debt.md add a worked below-threshold versus at-threshold fictional gift comparison including the GM's explicit valuation decision, so adjudication does not rely on guessing what the approximate threshold means.
2. In the Gift and Debt transcript add a two-season example tracking an accepted gift and its return, including whether the token is removed upon settlement; check each honor change against the stated rule.
3. In the OSE sidebar clarify the mapping between the gp-denominated example and the silver-weight ladder cited in the native rule, rather than implying an undocumented currency conversion; review a simple fictional 1-mark gift in both variants.

## 2026-12-25

Source revision: Default branch `main` at [`d1d576f17406`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/d1d576f174063c8437303bff2d76be5e1f718a1b); active.

1. In transcripts/ep06-wyrd.md clarify what happens when a birth-rune invocation is already used and the session resumes after a break, distinguishing a new session from a continuation; check an annotated two-part fictional session.
2. In the Wyrd-debt rule state whether a single event triggering several listed conditions incurs one or multiple increments; demonstrate a neutral fictional table-rules example and trace the total to the threshold.
3. In At an OSE Table label exceptional outcomes requiring GM judgment separately from numeric roll adjustments, so a warning can be issued without incorrectly applying a roll modifier; verify a question-and-answer exercise against both rules variants.

## 2026-12-26

Source revision: Default branch `main` at [`d1d576f17406`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/d1d576f174063c8437303bff2d76be5e1f718a1b); active.

1. In transcripts/ep28-odal.md define whether annual farm stewardship rewards use calendar years or full periods of holding and working, allowing interrupted ownership to be adjudicated consistently; compare a fictional midyear transfer and uninterrupted ownership.
2. In ep28's Óðal holding record state the rounding convention for fractional acres, livestock totals and rating changes; check a small neutral farm-record example.
3. In ep28's redemption rule spell out which campaign calendar starts the customary deadline and where its duration is recorded, avoiding late redemption ambiguity; check a fictional sale timestamp and boundary date.
4. In At an OSE Table give a short cross-reference example for the conversion of the fee without duplicating the source economy values, preventing a later divergence; verify a neutral fictional fee against the canonical table.

## 2026-12-27

Source revision: Default branch `main` at [`d1d576f17406`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/d1d576f174063c8437303bff2d76be5e1f718a1b); active.

1. In assemble_batch3.sh validate ffprobe duration as finite and positive before calculating tempo, producing clear missing-media feedback; check a synthetic valid duration and an empty probe response.
2. In assemble_batch3.sh use a fresh per-invocation temporary directory with cleanup on exit instead of a fixed shared work directory, keeping concurrent local builds from mixing temporary assets; test two mocked fixture builds.
3. In assemble_batch3.sh use null-delimited file enumeration and stable ordering for clip discovery rather than splitting command substitution output, supporting media filenames containing whitespace; check a temporary directory with harmless filenames.
4. In assemble_batch3.sh verify expected clip count before attempting concat and print episode-specific missing/extra counts; check mock inventories with two, three, and four clips.
5. In assemble_batch3.sh stage the final episode output then validate its stream metadata before replacing a prior output, reducing accidental loss on interrupted mux; check a fake mux failure and an ordinary successful return.
6. In rules/ep29-knattleikr-hnefatafl.md define how tied opposed board-game checks count toward the advertised best-of-three match, then include one neutral draw example; compare two agreed adjudications.

## 2026-12-28

Default branch `main` at [`7dd58160a97d`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/7dd58160a97db1809d523bb2a155a8b68201b116); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned source/document review; static, proposal only; cumulative SAGA_IDEAS.md checked.

1. Non-code rules documentation: in transcripts/ep32-conduct-ledger.md §The Rule replace unlabeled abbreviated reward/penalty pairs with named ledger columns; check a neutral fictional action that modifies reputation but not fortune.
2. Non-code rules documentation: in ep32 state whether compound actions meeting several reward descriptions accumulate each row or require GM selection; check a mock table situation where a gift also fulfills a vow.
3. Non-code rules documentation: in ep32 clarify Hamingja-cap enforcement when the status threshold is crossed from a value already above the cap, and whether recovery changes the cap or restores lost points; check a neutral campaign ledger.
4. Non-code rules documentation: in ep32 distinguish public table announcement from in-world witnessed information so fictional NPCs do not inherit player-only ledger knowledge; check a mock concealed deed and its later discovery.
5. Non-code rules documentation: in ep32 identify rows that affect a household, house or named character distinctly from individual totals, and test one fictional multi-actor record across the two systems.

Limitations: Documentation/contract proposals labeled, not code defects or executed tests.

## 2026-12-29

Default branch `main` at [`5c5ba14f651d`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/5c5ba14f651df60287806a8c233b28c1a8b6723b); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Design/tooling: SYSTEM_VARIANTS.md; cumulative SAGA_IDEAS.md checked.

1. Rules-documentation: in SYSTEM_VARIANTS.md General conversion principles specify roll-under bounds after difficulty modifiers, including impossible and automatic checks; test minimum and maximum synthetic ability scores.
2. Rules-documentation: in SYSTEM_VARIANTS.md Episode 1 clarify whether one honor expenditure can exceed remaining balance and how no-name-context modifiers are handled; check fictional balances of zero and two.
3. Rules-documentation: in SYSTEM_VARIANTS.md Episode 3 define whether the forced opposing reroll can be used after the result is revealed, so both systems adjudicate timing consistently; test a neutral mock roll.
4. Rules-documentation: in SYSTEM_VARIANTS.md Episode 7 specify how tied rolled omens are interpreted and that take-better uses omen ordering rather than numeric magnitude if ordering differs; check a synthetic omen table.
5. Rules-documentation: in SYSTEM_VARIANTS.md Episode 11 explain whether overlapping oaths can share the daily bonus or each spends its own grant; verify a fictional action satisfying two obligations.
6. Rules-documentation: in SYSTEM_VARIANTS.md Episode 12 resolve the sign convention for effective ability score modifiers in roll-under checks with a numeric worked example, eliminating ambiguity about better versus worse odds.

Limitations: Static proposal-only inspection; no code executed, fewer than ten where warranted.


## 2026-12-30

Default branch `main` at [`69d850f0f450`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/69d850f0f4508f0356d0ae178ec1f0d8f7f62f39); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Static sample: assemble_batch3.sh, rules/ep30-ship-culture.md; cumulative SAGA_IDEAS.md reviewed; no execution.

1. **assemble_batch3.sh EP_TEMPO** — Replace hardcoded 29.7 and 10-second clip duration with named constants and derive expected total length.
   - Payoff: Avoid drift if one target changes.
   - Check: Mock a changed narration padding and compare calculated duration.
2. **assemble_batch3.sh concat loop** — Validate normalized clip frame counts before concat and distinguish short source from normalization failure.
   - Payoff: Avoid unexpectedly brief finished episode.
   - Check: Mock a 7-second clip beside valid 10-second fixtures.
3. **assemble_batch3.sh audio fit** — Check whether computed tempo fits the selected audio filter range; report unsupported values before rendering clips.
   - Payoff: Avoid expensive late failure.
   - Check: Mock tiny and ordinary narration durations.
4. **assemble_batch3.sh final echo** — Produce a per-episode completion manifest only after each mux succeeds, retaining failures as explicit unknown.
   - Payoff: Enable selective resume without rebuilding successful episodes.
   - Check: Mock failure on middle mux and inspect completed entries.

Coverage note: 4 substantive proposals supported by this sampled scope; no padding or runtime proof.



## 2026-12-31

Default branch `main` at [`fc1fa9a65293`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/fc1fa9a652936bc11e3df2081d1fa9c456d9c125); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **SYSTEM_VARIANTS.md General conversion principles** — Add a compact cross-edition mechanism identifier for each conversion example.
   - Payoff: Enables review of mechanics independent of translated rule names.
   - Check: Verify all episode examples map to a single invariant mechanic ID.
2. **rules/ep29-knattleikr-hnefatafl.md Worked Example** — Add a compact outcome checklist alongside the narrative example.
   - Payoff: Makes table adjudication easier to validate.
   - Check: Compare each example result to the stated rule.
3. **transcripts/ep32-conduct-ledger.md The Rule** — Maintain a structured transcription provenance field distinct from rule revision.
   - Payoff: Prevents edited transcript wording being interpreted as changed game mechanics.
   - Check: Compare transcript-only correction with changed rule revision.

Coverage note: 3 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`e2622ca46ff5`](https://github.com/hrabanazviking/Norse-Way-Kennsla-TTRPG/tree/e2622ca46ff5a350389d2483aa6c5bfe99d82415); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **rules/ep30-ship-culture.md Ship maintenance** — Rules: count missed winters: Specify whether paying one winter resets the consecutive neglect counter and when it is evaluated.
   - Payoff: Consistent adjudication of alternating maintenance.
   - Check: Walk through paid, missed, paid, missed seasons..
2. **rules/ep30-ship-culture.md Naming a ship** — Rules: rename anniversary: Define order when captain changes during rename cooldown before next landfall.
   - Payoff: Avoid conflicting luck rules.
   - Check: Fictional rename followed by transfer and two landfalls..
3. **rules/ep30-ship-culture.md Ship as status** — Rules: award once: Give each qualifying voyage an identity and clarify single award if several qualifying events occur.
   - Payoff: Avoid duplicate honors for one voyage.
   - Check: One mock journey containing both storm and battle..

Coverage note: 3 qualifying public proposals; bounded sample, no code changes or tests executed.
