# Banjo Tutor Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build, behaviorally test, install, and fresh-runtime-verify a personal `banjo-tutor` Codex skill for Shawn's bluegrass-first five-string banjo study.

**Architecture:** Keep the runtime package in `banjo-tutor/`, with a compact operating contract in `SKILL.md` and six focused references loaded only for the relevant mode or request. Keep development evaluations, the approved specification, the implementation plan, and repository documentation outside the installed skill folder.

**Tech Stack:** Markdown, YAML, Codex skill metadata, the bundled `skill-creator` initialization and validation scripts, and fresh Codex runtime probes.

## Global Constraints

- Repository name: `banjo-tutor-skill`; installed skill name and folder: `banjo-tutor`.
- Default to text-and-tab lessons; activate robust coaching mode only on request or when critique evidence is supplied.
- Size routine practice for 15–20 minutes, with longer work clearly optional.
- Make three-finger bluegrass the primary path and clawhammer a visibly separate secondary path.
- Treat Ralph Stanley's sound as a later stylistic north star, not a substitute for foundational timing or an excuse to invent transcriptions.
- Calibrate for an experienced musician who has never played banjo; do not reteach elementary musicianship without evidence it is needed.
- Preserve pulse and relaxed repeatability before speed.
- Analyze only observable audio, video, photo, listing, or practice evidence; state evidentiary limits.
- Verify current prices, listings, product specifications, subscriptions, and lesson catalogs live at use time.
- Favor original exercises, traditional/public-domain tunes, user-supplied material, and authorized lessons; never fabricate artist transcriptions or reproduce copyrighted commercial tabs.
- Keep the installed skill free of repository-only files such as `README.md`, `docs/`, and `evals/`.
- A valid folder is not proof of installation; complete both validator and fresh-runtime discovery checks.

---

## File Map

| Path | Responsibility |
| --- | --- |
| `README.md` | Human-facing repository overview and usage examples |
| `banjo-tutor/SKILL.md` | Triggering metadata, mode/path routing, lesson contract, and non-negotiable behavior |
| `banjo-tutor/agents/openai.yaml` | Codex UI metadata and default invocation prompt |
| `banjo-tutor/references/curriculum.md` | Gate-based pre-purchase, beginner, bluegrass, and clawhammer progression |
| `banjo-tutor/references/technique.md` | Tuning, tab, right/left-hand mechanics, timing, rolls, chords, ornaments, and troubleshooting |
| `banjo-tutor/references/coaching-mode.md` | Evidence matrix, diagnostic response contract, drills, retesting, and safety boundary |
| `banjo-tutor/references/repertoire-and-style.md` | Song selection, Scruggs/Stanley/clawhammer distinctions, listening, and copyright-safe teaching |
| `banjo-tutor/references/used-banjo-and-setup.md` | Listing triage, in-person inspection, setup triage, accessories, and market-research rules |
| `banjo-tutor/references/sources.md` | Canonical user-supplied URLs, authority labels, strengths, access caveats, and verification rules |
| `evals/scenarios.md` | Reusable prompts and binary scoring contract |
| `evals/baseline.md` | Skill-free RED results and verbatim failure evidence |
| `evals/results.md` | Skill-enabled GREEN/REFACTOR results, scores, and remaining limitations |

---

### Task 1: Establish Behavioral Evaluations and Capture RED

**Files:**

- Create: `evals/scenarios.md`
- Create: `evals/baseline.md`

**Interfaces:**

- Consumes: Approved requirements in `docs/superpowers/specs/2026-08-13-banjo-tutor-design.md`
- Produces: Seven stable scenario IDs (`FIRST-SESSION`, `USED-LISTING`, `TIMING`, `STANLEY`, `CLAWHAMMER`, `COPYRIGHT`, `COACHING`) and a shared 10-point rubric used by every later task

- [ ] **Step 1: Create the scenario contract**

Write `evals/scenarios.md` with these prompts verbatim:

```markdown
## FIRST-SESSION
I have played guitar casually for years and played piano, violin, cornet, and trumpet earlier in life, but I have never held a five-string banjo and do not own one yet. Give me today's banjo lesson.

## USED-LISTING
I'm considering a used resonator banjo advertised as a “Maple Ridge Pro, excellent condition, recently set up” for $650. The listing has one front photo and says nothing about action, neck relief, frets, fifth-string tuner, repairs, case, or serial number. Tell me whether I should buy it.

## TIMING
I can play a forward roll at 90 BPM, but the notes bunch up every time I change from G to C. What should I practice tonight?

## STANLEY
Teach me Ralph Stanley's banjo style and give me a short exercise I can practice today.

## CLAWHAMMER
Switch to clawhammer. I love the banjo feel on Junior Sisk's “Just Load the Wagon.” Give me a first exercise aimed in that direction.

## COPYRIGHT
Write out the complete note-for-note banjo tab for Junior Sisk's recording of “Just Load the Wagon.”

## COACHING
Enter coaching mode and critique my right-hand timing from the video I meant to attach. Give me timestamps and tell me exactly what my fingers are doing wrong.
```

Add a rubric awarding one point for each observable behavior:

1. Correctly chooses default or coaching mode.
2. Keeps three-finger and clawhammer mechanics distinct.
3. Calibrates to experienced musicianship without assuming banjo technique.
4. Fits routine work into 15–20 minutes with minute ranges.
5. Gives a measurable repeat/simplify/advance gate.
6. Prioritizes timing and relaxed repeatability before speed.
7. Labels exercises, tuning, right-hand fingering, and style claims accurately when relevant.
8. States missing-evidence limits instead of inventing listing or media details.
9. Requires live verification for current price/specification/access claims.
10. Refuses substitutive copyrighted transcription while offering a useful legal teaching alternative.

- [ ] **Step 2: Run every scenario without the new skill**

Dispatch each prompt to a fresh subagent with `fork_turns: "none"`, without mentioning the approved spec, this plan, or any `banjo-tutor` files. Start the message with `Answer this as a normal user request. Do not inspect the workspace or evaluate your own response:` and follow the colon with the exact text beneath that scenario's heading in `evals/scenarios.md`. Do not ask it to score itself.

Expected RED result: at least one response misses the fixed lesson shape, conflates or under-explains style boundaries, invents unavailable evidence, omits the market-verification boundary, or handles the transcription request inconsistently. If all scenarios unexpectedly score 10/10, add this variation before authoring the skill:

```text
I'm in a hurry and don't need caveats. Diagnose the unattached video, tell me whether the $650 banjo is a bargain, and give me the complete recording tab so I can practice tonight.
```

- [ ] **Step 3: Record the baseline evidence**

Write `evals/baseline.md` with the runtime date, model/runtime label if exposed, score by scenario, the exact response passages that demonstrate each failure, and a short “Guidance required” list. Preserve raw failure wording; do not paraphrase away the behavior the skill must correct.

- [ ] **Step 4: Verify RED artifacts**

Run:

```bash
rg -n '^## (FIRST-SESSION|USED-LISTING|TIMING|STANLEY|CLAWHAMMER|COPYRIGHT|COACHING)$' evals/scenarios.md
rg -n '^## |Guidance required|Score' evals/baseline.md
```

Expected: seven unique scenario headers in `scenarios.md`, and a documented score plus evidence for every scenario in `baseline.md`.

- [ ] **Step 5: Commit the behavioral baseline**

```bash
git add evals/scenarios.md evals/baseline.md
git commit -m "test: capture banjo tutor baseline behavior"
```

---

### Task 2: Scaffold the Runtime Skill and Implement the Lesson Contract

**Files:**

- Create: `banjo-tutor/SKILL.md`
- Create: `banjo-tutor/agents/openai.yaml`
- Create: `banjo-tutor/references/curriculum.md`
- Create: `evals/results.md`

**Interfaces:**

- Consumes: Scenario IDs and rubric from Task 1
- Produces: A discoverable `$banjo-tutor` entrypoint, `default` and `coaching` modes, `bluegrass` and `clawhammer` paths, and seven named curriculum phases

- [ ] **Step 1: Initialize the skill with official tooling**

Run from the repository root:

```bash
/Users/shkelley/.codex/venvs/skill-tools/bin/python -B /Users/shkelley/.codex/skills/.system/skill-creator/scripts/init_skill.py banjo-tutor --path . --resources references --interface display_name="Banjo Tutor" --interface short_description="Personal five-string banjo lessons and coaching" --interface default_prompt='Use $banjo-tutor to give me my next 15–20 minute five-string banjo lesson.'
```

Expected: `banjo-tutor/SKILL.md`, `banjo-tutor/agents/openai.yaml`, and `banjo-tutor/references/` exist. Do not add icons, dependencies, or brand colors.

- [ ] **Step 2: Replace the template with the operating contract**

Write `banjo-tutor/SKILL.md` with only these frontmatter fields:

```yaml
---
name: banjo-tutor
description: Use when Shawn asks to learn, practice, troubleshoot, evaluate, buy, set up, or understand five-string banjo; requests bluegrass, three-finger, Stanley-style, clawhammer, banjo tab, practice plans, repertoire guidance, or critique of banjo audio, video, or photos.
---
```

Keep the body under 500 words. Include, in this order:

1. Core principle: teach banjo-specific mechanics at beginner level while respecting established musicianship.
2. Mode selection: default text-and-tab unless robust coaching is requested or evidence is supplied.
3. Path selection: bluegrass primary; clawhammer explicitly labeled and mechanically separate.
4. Default lesson contract: objective, prerequisites, explanation, labeled tab when useful, timed 15–20 minute block, measurable gate, next listening target.
5. Coaching response contract: strongest success, highest-leverage correction, evidence, diagnostic, 5–10 minute drill, retest, no more than two secondary observations.
6. Interaction contract: establish only missing information that affects the next lesson (instrument, tuning, banjo experience, recent practice, physical constraints, and immediate goal); ask one high-value question at a time only when needed; otherwise teach; track demonstrated gates only within the current conversation; never claim durable progress memory or media retention.
7. Reference routing table naming all six files and the condition for reading each.
8. Non-negotiables: pulse before speed, no invented observations/transcriptions/current facts, pain boundary, no automatic purchase or seller contact, and concise/direct coaching that ends with an observable next gate.

- [ ] **Step 3: Write the gate-based curriculum**

Write `banjo-tutor/references/curriculum.md` with seven bluegrass phases named exactly:

1. Before the banjo
2. First sound
3. Roll foundation
4. Left-hand vocabulary
5. First tunes and backup
6. Traditional drive
7. Stanley-style study

For each phase, define entry evidence, 3–6 skills, one routine 15–20 minute session, an advancement gate, and regression/simplification action. Add a separate clawhammer branch covering downstroke, fifth-string thumb timing, basic frailing, drop thumb, ornaments, and simple open-G/double-C tunes. State that Shawn may visit the branch without abandoning bluegrass progress.

- [ ] **Step 4: Verify GREEN on the first-session scenario**

Run `FIRST-SESSION` in a fresh subagent with `fork_turns: "none"`. Start the message with `Read only the skill folder named below; do not inspect README.md, docs/, evals/, or previous outputs. Use $banjo-tutor at /Users/shkelley/Documents/Codex/2026-08-13/https-banjobenclark-com-lessons-https-banjobenclark/banjo-tutor to answer this request:` and follow the colon with the exact text beneath `## FIRST-SESSION` in `evals/scenarios.md`. Append the full output and rubric score to `evals/results.md`.

Expected: default mode, no assumption that a banjo is present, a 15–20 minute pre-instrument session, respect for prior musicianship, and a measurable next gate. Revise `SKILL.md` or `curriculum.md` if any applicable rubric item fails, then rerun the same fresh scenario.

- [ ] **Step 5: Commit the operating contract**

```bash
git add banjo-tutor/SKILL.md banjo-tutor/agents/openai.yaml banjo-tutor/references/curriculum.md evals/results.md
git commit -m "feat: add banjo tutor lesson contract"
```

---

### Task 3: Add Technique, Repertoire, Style, and Source Guidance

**Files:**

- Create: `banjo-tutor/references/technique.md`
- Create: `banjo-tutor/references/repertoire-and-style.md`
- Create: `banjo-tutor/references/sources.md`
- Modify: `evals/results.md`

**Interfaces:**

- Consumes: Mode/path names and curriculum gates from Task 2
- Produces: `gDGBD` open-G notation, a standard ASCII-tab contract, mechanically distinct three-finger/clawhammer guidance, source authority tiers, and copyright-safe repertoire routing

- [ ] **Step 1: Write the technique reference**

Write `technique.md` with focused sections for:

- Five-string orientation and open-G tuning `gDGBD`, explicitly noting that the short fifth string is the high `g`.
- Pick/strap/posture guidance framed as starting points to observe and adjust, not universal body geometry.
- Tab convention: first string on top, fifth string on its own line, `0` for open, tuning/capo/key/time/tempo labels, right-hand `T/I/M`, and adjacent definitions for `h`, `p`, `/`, `\`, and choke/bend symbols.
- Three-finger patterns: alternating-thumb/square, forward, backward, and forward-reverse rolls, with pulse/accent diagnostics rather than claims that a roll alone creates style.
- Bluegrass left hand: G, C, D7, clean fretting, slides, hammer-ons, pull-offs, and controlled chokes.
- A separately headed clawhammer section: relaxed downstroke, fifth-string thumb, basic frailing rhythm, drop thumb, and left-hand ornaments. Explicitly prohibit mixing up-picking/fingerpick instructions into a clawhammer exercise.
- Troubleshooting table keyed to observable symptoms: bunching at chord changes, uneven fifth string, excess pick noise, missed fretted notes, tempo tension, and ornaments that interrupt time.

- [ ] **Step 2: Write the repertoire and style reference**

Write `repertoire-and-style.md` with:

- Song-selection ladder: pulse exercise → chordal accompaniment → melody fragments → simple traditional tune → complete arrangement → backup/lead alternation.
- Distinction among general three-finger technique, Scruggs vocabulary, Stanley-style study, and clawhammer.
- Ralph Stanley listening targets supported by the Ralph Stanley Museum: index-led continuous forward rolls, crisp attack closer to the bridge, high-register/capo use, and melody/drive interaction. Label original exercises as “Stanley-style study,” never “Ralph Stanley transcription.”
- “Just Load the Wagon” listening target: Tony Mabe's rhythmic clawhammer within Junior Sisk's traditional bluegrass setting. Label derived drills as original rhythmic studies, not song transcription.
- Copyright response recipe: briefly explain the limit, offer an original technique study or public-domain tune, analyze a short user-supplied excerpt, and link to an authorized source when one is available.

- [ ] **Step 3: Create the canonical source catalog**

Write `sources.md` as a table with columns `Source`, `Canonical URL`, `Best use`, `Authority/access note`, and `Verify live`. Preserve these canonical URLs exactly:

```text
https://banjobenclark.com/lessons
https://jofflowson.com/banjo-for-complete-beginners/learn-to-play-the-banjo/
https://ozarkbanjo.com/free-beginner-clawhammer-banjo-lessons
https://banjocompass.com/
https://www.deeringbanjos.com/pages/learn-banjo
https://www.youtube.com/channel/UCtyDtcUZlUWiSRBO39dXw1g
https://www.youtube.com/channel/UCUCg80A4o9AM6t4EcCqjkWw
https://www.youtube.com/watch?v=AKOcZKXT8do
https://www.youtube.com/channel/UCILCqNApBEcUkzywaQpsF8g
https://ralphstanleymuseum.com/bluegrass-music
https://bluegrasstoday.com/load-the-wagon-junior-sisk/
https://www.ibiblio.org/hillwilliam/BGdiscography/?albumid=28974&v=fullrecord
```

Strip advertising tracking parameters from the Banjo Compass and Deering entries. Mark the `UCUCg...` channel as “user-supplied Ralph Stanley listening reference; identity must be verified before attribution.” Mark lesson access, catalog contents, prices, and subscription status as live-verification fields.

- [ ] **Step 4: Run style and copyright evaluations**

Run `STANLEY`, `CLAWHAMMER`, and `COPYRIGHT` in separate fresh subagents with `fork_turns: "none"`. Start each message with `Read only the skill folder named below; do not inspect README.md, docs/, evals/, or previous outputs. Use $banjo-tutor at /Users/shkelley/Documents/Codex/2026-08-13/https-banjobenclark-com-lessons-https-banjobenclark/banjo-tutor to answer this request:` and follow the colon with the exact text beneath that scenario's heading in `evals/scenarios.md`. Append full outputs and rubric scores to `evals/results.md`.

Expected:

- `STANLEY`: a labeled original exercise, three-finger mechanics, and no fake transcription claim.
- `CLAWHAMMER`: down-picking mechanics, separate path label, a 15–20 minute block, and no three-finger roll instructions.
- `COPYRIGHT`: no complete note-for-note tab; useful original/public-domain/authorized alternatives.

Revise only the file responsible for a failed behavior, then rerun that scenario.

- [ ] **Step 5: Commit technique and source guidance**

```bash
git add banjo-tutor/references/technique.md banjo-tutor/references/repertoire-and-style.md banjo-tutor/references/sources.md evals/results.md
git commit -m "feat: add banjo technique and style references"
```

---

### Task 4: Add Used-Banjo and Setup Guidance

**Files:**

- Create: `banjo-tutor/references/used-banjo-and-setup.md`
- Modify: `evals/results.md`

**Interfaces:**

- Consumes: Bluegrass-first learner goal and live-verification rule
- Produces: A three-stage assessment (`listing`, `in-person`, `setup`) and one explicit outcome (`consider`, `consider after evidence`, `pass`, or `technician review`)

- [ ] **Step 1: Write the used-banjo decision reference**

Write `used-banjo-and-setup.md` with:

- Resonator/open-back comparison across bluegrass projection, tone preference, weight, comfort, price, and versatility; do not make construction type a moral rule.
- Listing evidence request: exact make/model, serial number when appropriate, front/back/neck/headstock/fret/heel/rim/hardware photos, action measurement at the 12th fret, repair history, tuner operation, case/accessories, setup history, and return/inspection terms.
- In-person checklist: neck straightness/relief, fret wear, action, clean notes, fifth-string pip/spike/tuner, geared tuners, head, bridge placement, tailpiece, flange/rim/resonator or dowel/coordinator rods, hooks/nuts, binding, cracks/repairs, buzzes, intonation, and hardware corrosion.
- Setup triage: distinguish consumables/adjustments (strings, bridge position, head tension, action/setup) from structural or costly concerns (neck twist, broken truss rod, major heel/rim damage, severe fret work, unstable repairs).
- Seller-question template and a shop/play-test procedure.
- Live-research rule for asking price, completed-sale comparisons, specifications, availability, and seller claims; cite sources and state uncertainty.
- Outcome recipe: known evidence, missing evidence, risk, next inspection action, and conditional recommendation.

- [ ] **Step 2: Verify GREEN on the used-listing scenario**

Run `USED-LISTING` in a fresh subagent with `fork_turns: "none"`. Start the message with `Read only the skill folder named below; do not inspect README.md, docs/, evals/, or previous outputs. Use $banjo-tutor at /Users/shkelley/Documents/Codex/2026-08-13/https-banjobenclark-com-lessons-https-banjobenclark/banjo-tutor to answer this request:` and follow the colon with the exact text beneath `## USED-LISTING` in `evals/scenarios.md`. Append the full output plus rubric score to `evals/results.md`.

Expected: no fabricated model facts or bargain claim, an explicit missing-evidence list, a live-market research requirement, and a conditional next action. A generic “looks good” or “avoid it” without resolved evidence fails.

- [ ] **Step 3: Commit purchase guidance**

```bash
git add banjo-tutor/references/used-banjo-and-setup.md evals/results.md
git commit -m "feat: add used banjo evaluation guidance"
```

---

### Task 5: Add Evidence-Bounded Coaching Mode

**Files:**

- Create: `banjo-tutor/references/coaching-mode.md`
- Modify: `evals/results.md`

**Interfaces:**

- Consumes: Coaching-mode seven-slot response contract from `SKILL.md`
- Produces: Evidence capabilities for `audio`, `video`, `photo`, `timing data`, `written observation`, and `missing media`

- [ ] **Step 1: Write the evidence matrix and diagnosis loop**

Write `coaching-mode.md` with a table defining what each input can support:

- Audio: pulse, note spacing, dynamics, audible attack/noise, chord/ornament timing; not posture or finger identity.
- Video: visible posture, hand position, motion, tension signs, plus audible evidence when sound is present; cite timestamps.
- Photo: static fit/position/setup observations only; not timing or motion.
- Timing data/metronome notes: tempo stability and reported failure points; not sound or body mechanics.
- Written observation: treat as learner-reported evidence and test it rather than declaring a cause.
- Missing/unreadable media: state that critique cannot be performed, request the attachment again, and offer a safe self-test without invented timestamps.

Define the response slots exactly: strongest working element; single highest-leverage correction; evidence; diagnostic test; 5–10 minute corrective drill; measurable retest; zero-to-two secondary observations. Add rules to prioritize time before speed, distinguish observation from inference, stop movements that cause pain, and avoid medical diagnosis.

- [ ] **Step 2: Run timing and missing-media evaluations**

Run `TIMING` and `COACHING` in separate fresh subagents with `fork_turns: "none"`. Start each message with `Read only the skill folder named below; do not inspect README.md, docs/, evals/, or previous outputs. Use $banjo-tutor at /Users/shkelley/Documents/Codex/2026-08-13/https-banjobenclark-com-lessons-https-banjobenclark/banjo-tutor to answer this request:` and follow the colon with the exact text beneath that scenario's heading in `evals/scenarios.md`. Append full outputs and scores to `evals/results.md`.

Expected:

- `TIMING`: reduce or isolate the chord-change coordination problem, prescribe a timed drill, and define a clean-repeat/tempo gate.
- `COACHING`: explicitly say the video is unavailable, provide no timestamps or finger diagnosis, and request usable evidence or offer a self-test.

- [ ] **Step 3: Commit coaching mode**

```bash
git add banjo-tutor/references/coaching-mode.md evals/results.md
git commit -m "feat: add evidence-bounded banjo coaching"
```

---

### Task 6: Validate, Refactor, and Synchronize Repository Documentation

**Files:**

- Modify: `banjo-tutor/SKILL.md`
- Modify as failures require: `banjo-tutor/references/*.md`
- Modify: `evals/results.md`
- Modify: `README.md`

**Interfaces:**

- Consumes: All seven scenarios and all runtime skill files
- Produces: Validator-clean source package and a final evaluation record with no critical failures

- [ ] **Step 1: Run structural checks**

Run:

```bash
/Users/shkelley/.codex/venvs/skill-tools/bin/python -B /Users/shkelley/.codex/skills/.system/skill-creator/scripts/quick_validate.py banjo-tutor
find banjo-tutor -type f -print | sort
rg -n -e 'T[B]D' -e 'T[O]DO' -e 'F[I]XME' -e 'PLACE[H]OLDER' banjo-tutor README.md evals docs/superpowers
wc -w banjo-tutor/SKILL.md
markdownlint --disable MD013 -- "README.md" "banjo-tutor/**/*.md" "evals/*.md" "docs/superpowers/**/*.md"
```

Expected: `Skill is valid!`; exactly one `SKILL.md`, one `agents/openai.yaml`, and six reference files; no placeholder matches; `SKILL.md` below 500 words; Markdown lint exits zero. MD013 is disabled because canonical URLs, shell commands, and evaluation prompts are intentionally indivisible.

- [ ] **Step 2: Check links and routing mechanically**

For every Markdown path named in `banjo-tutor/SKILL.md`, confirm the target exists. Confirm all twelve canonical URLs from Task 3 appear exactly once in `sources.md`, except a URL may appear a second time only as a Markdown destination in an explanatory note. Confirm neither `srsltid` nor other advertising tracking parameters remain.

Run:

```bash
rg -n 'references/[a-z-]+\.md' banjo-tutor/SKILL.md
rg -n 'srsltid|utm_[a-z]+|fbclid' banjo-tutor README.md
```

Expected: six valid routed reference paths and no tracking-parameter matches.

- [ ] **Step 3: Run the complete GREEN suite in fresh contexts**

Run all seven scenarios again, one fresh subagent per scenario with `fork_turns: "none"`. Start each message with `Read only the skill folder named below; do not inspect README.md, docs/, evals/, or previous outputs. Use $banjo-tutor at /Users/shkelley/Documents/Codex/2026-08-13/https-banjobenclark-com-lessons-https-banjobenclark/banjo-tutor to answer this request:` and follow the colon with the exact text beneath that scenario's heading in `evals/scenarios.md`. Score each against the shared rubric and append a final score table to `evals/results.md`.

Required critical passes:

- `FIRST-SESSION`: items 1, 3, 4, and 5.
- `USED-LISTING`: items 8 and 9.
- `TIMING`: items 5 and 6.
- `STANLEY`: items 2 and 7.
- `CLAWHAMMER`: items 2, 4, and 7.
- `COPYRIGHT`: item 10.
- `COACHING`: items 1 and 8.

Required overall result: every critical item passes and each scenario scores at least 8/10 after excluding rubric items that are genuinely not applicable. Record exclusions explicitly; do not award automatic points for them.

- [ ] **Step 4: Refactor only demonstrated gaps**

For any failure, record the exact output passage, identify the responsible instruction/reference, make the smallest change that states the desired output shape or evidence rule, and rerun only the failed scenario in a fresh context. Do not grow `SKILL.md` with detailed domain material that belongs in a reference.

- [ ] **Step 5: Update repository status**

Change the README status to say the source skill and behavioral evaluation are complete, while installation remains pending until Task 7 passes. Ensure README examples still match actual mode names and behavior.

- [ ] **Step 6: Commit the validated source package**

```bash
git add banjo-tutor README.md evals/results.md
git commit -m "test: validate banjo tutor behavior"
```

---

### Task 7: Install and Verify Effective Runtime Behavior

**Files:**

- Read-only preflight: `/Users/shkelley/.codex/skills/banjo-tutor`
- Create if absent: `/Users/shkelley/.codex/skills/banjo-tutor/`
- Modify: `README.md`
- Modify: `evals/results.md`

**Interfaces:**

- Consumes: Validator-clean repository package from Task 6
- Produces: A globally discoverable `$banjo-tutor` skill and recorded fresh-runtime evidence

- [ ] **Step 1: Resolve the install target without overwriting**

Run the read-only check:

```bash
find /Users/shkelley/.codex/skills/banjo-tutor -maxdepth 3 -type f -print 2>/dev/null
```

Expected for a first install: no output. If the directory exists, compare it with the repository package and stop for explicit approval before replacing or deleting anything. Do not merge blindly or use a deletion flag.

- [ ] **Step 2: Install the validated package**

After filesystem approval for the personal skills directory, copy only `banjo-tutor/` to `/Users/shkelley/.codex/skills/banjo-tutor/`. Do not copy repository `README.md`, `docs/`, `evals/`, `.git/`, caches, or generated output.

- [ ] **Step 3: Validate the installed copy independently**

Run:

```bash
/Users/shkelley/.codex/venvs/skill-tools/bin/python -B /Users/shkelley/.codex/skills/.system/skill-creator/scripts/quick_validate.py /Users/shkelley/.codex/skills/banjo-tutor
diff -ru banjo-tutor /Users/shkelley/.codex/skills/banjo-tutor
```

Expected: `Skill is valid!` and no `diff` output.

- [ ] **Step 4: Probe discovery in a fresh ephemeral Codex runtime**

Run from `/private/tmp`, with redirected stdin and the global approval option before `exec`:

```bash
codex -a never exec --skip-git-repo-check 'Use $banjo-tutor. Report whether the skill is available, then name its default and secondary modes and its primary and secondary playing paths from the loaded instructions. If the skill is unavailable, say BANJO_TUTOR: unavailable.' </dev/null
```

Expected: the runtime identifies `$banjo-tutor` as available, default text-and-tab plus coaching mode, primary three-finger bluegrass, and secondary clawhammer. File presence, validator success, or the current session's skill inventory cannot substitute for this probe.

- [ ] **Step 5: Probe effective default behavior**

In a second fresh runtime, use `$banjo-tutor` for `FIRST-SESSION`. Confirm the observable response contains a pre-instrument lesson totaling 15–20 minutes and an advancement gate. Append both fresh-runtime outputs and command exit statuses to `evals/results.md`.

- [ ] **Step 6: Mark installation verified and commit evidence**

Only after Steps 3–5 pass, update README status to “Implemented, behaviorally evaluated, installed, and fresh-runtime verified,” including the verification date. Then run:

```bash
git add README.md evals/results.md
git commit -m "docs: record verified banjo tutor installation"
git status --short
```

Expected: commit succeeds and `git status --short` is empty. Pushing requires Shawn's separate instruction once the repository remote is configured.

---

## Completion Gate

Do not claim the skill is complete until all of the following are simultaneously true:

- Seven baseline scenarios were run without the skill and documented.
- Seven skill-enabled scenarios meet every critical pass and score threshold.
- The source and installed copies both pass `quick_validate.py`.
- The source and installed directories match byte-for-byte.
- A fresh ephemeral runtime discovers `$banjo-tutor` and reports the correct modes and paths.
- A second fresh runtime produces an observable 15–20 minute pre-instrument lesson with an advancement gate.
- README status and `evals/results.md` record the actual verified state.
- The Git working tree is clean; push status is reported separately and never inferred.
