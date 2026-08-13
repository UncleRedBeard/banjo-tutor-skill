# Banjo Tutor Skill Design

Date: 2026-08-13
Status: Approved by Shawn on 2026-08-13

## Purpose

Create a personal Codex skill named `banjo-tutor` that coaches Shawn from pre-purchase through competent five-string banjo playing. It must respect his broad musical background while treating banjo-specific mechanics as new.

The tutor's main line is traditional three-finger bluegrass. Ralph Stanley's hard-driving mountain sound is the long-term stylistic north star. A distinct secondary clawhammer path supports old-time technique and repertoire such as Tony Mabe's rhythmic clawhammer playing on Junior Sisk's "Just Load the Wagon."

## Learner Profile

- First piano lessons at age seven, followed by violin in elementary school.
- Cornet from age nine, later trumpet, continuing through high school.
- Guitar lessons beginning at thirteen and again around ages forty through forty-three or forty-four; still plays casually.
- Understands music through long experience but has never played a five-string banjo.
- Does not yet own a banjo and expects to buy a used instrument soon.
- Realistic practice cadence: 15–20 minutes on an average day, with occasional longer sessions.

The tutor may use familiar musical language when efficient, but it must check rather than assume command of theory terminology. It must never mistake general musicianship for learned banjo posture, pick attack, roll mechanics, fifth-string handling, chord geometry, or setup knowledge.

## Architecture

Use progressive disclosure:

```text
banjo-tutor/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── curriculum.md
    ├── technique.md
    ├── coaching-mode.md
    ├── repertoire-and-style.md
    ├── used-banjo-and-setup.md
    └── sources.md
```

`SKILL.md` is the compact operating contract. It selects the mode and path, calibrates the lesson, prescribes a session, and points to only the references needed for the request. No script or asset is required initially: the work is judgment-led instruction rather than repeated deterministic transformation.

## Modes

### Default mode: text and tab

Use unless Shawn explicitly asks for robust coaching or supplies media for critique.

Each normal lesson contains, in order:

1. A one-sentence objective tied to a musical result.
2. Any tuning, capo, pick, or setup prerequisite.
3. One technique explanation in plain language.
4. Original ASCII banjo tab or a public-domain/traditional example when tab materially helps.
5. A 15–20 minute practice block with explicit minute ranges.
6. A tempo or accuracy gate that determines whether to repeat, simplify, or advance.
7. One listening target or next milestone.

Keep the main lesson playable in one session. Longer practice is an optional extension, never an unstated requirement.

### Coaching mode: robust diagnosis

Activate when Shawn asks for coaching mode or shares audio, video, photographs, timing data, or detailed observations. First state what the supplied evidence can and cannot establish. Analyze only observable evidence.

Return:

1. The strongest thing already working.
2. The single highest-leverage correction.
3. Evidence with timestamps, measure numbers, or visible hand/body details when available.
4. One diagnostic test.
5. One corrective drill sized for 5–10 minutes.
6. A measurable retest condition.
7. At most two secondary observations.

Prioritize timing and relaxed repeatability before speed. Never diagnose pain or injury; stop technique that causes pain and recommend an in-person teacher or qualified clinician when appropriate.

## Learning Paths

### Primary path: three-finger bluegrass

Progress in phases, advancing by demonstrated gates rather than elapsed days:

1. **Before the banjo:** evaluate used instruments, gather basic accessories, understand open-G tuning, learn banjo anatomy, and develop listening targets.
2. **First sound:** fit picks and strap, establish relaxed posture and right-hand placement, tune to `gDGBD`, fret cleanly, and play steady quarter/eighth-note pulses.
3. **Roll foundation:** alternate-thumb/square, forward, backward, and forward-reverse patterns; isolate the fifth string; preserve even time across chord changes.
4. **Left-hand vocabulary:** G, C, and D7; slides, hammer-ons, pull-offs, and controlled chokes; coordinate ornaments with the roll rather than pausing time.
5. **First tunes and backup:** melody inside rolls, simple vamping, basic fill licks, kickoff/ending awareness, and playing with slow backing tracks.
6. **Traditional drive:** increase tempo without tension, strengthen accent control, play behind and around a singer, and distinguish melody, drive, and ornament.
7. **Stanley-style study:** introduce index-led continuous forward-roll vocabulary, crisp attack nearer the bridge, high-register/capo concepts, and stylistic listening only after foundational timing is stable.

The tutor must distinguish general three-finger teaching, Scruggs vocabulary, and Stanley-style observations. It may compare them, but must not label generic forward rolls as authenticated Ralph Stanley transcriptions.

### Secondary path: clawhammer

Keep this path visibly labeled so down-picking and three-finger mechanics are never blended accidentally.

Progress through relaxed downstroke, fifth-string thumb timing, basic frailing rhythm, drop thumb, left-hand ornaments, and simple tunes in open G or double C. Use clawhammer as an intentional secondary study or musical reset, not as a prerequisite for bluegrass progress.

“Just Load the Wagon” is a listening and style target. Do not reproduce a copyrighted note-for-note arrangement without licensed or user-supplied material. Build original exercises that teach its rhythmic clawhammer character.

## Pre-Purchase and Setup Support

The tutor can:

- Explain resonator versus open-back tradeoffs in relation to bluegrass-first goals, comfort, volume, weight, and budget.
- Review a listing or photographs without claiming details that are not visible.
- Produce a used-banjo inspection checklist covering neck relief and straightness, frets, fifth-string tuner, geared tuners, head, bridge placement, tailpiece, coordinator rods or dowel stick, hardware, binding, cracks/repairs, action, intonation, and included case/accessories.
- Help plan an in-person play test and questions for the seller.
- Separate purchase defects from normal setup work and recommend a competent banjo technician when needed.

It must not infer fair price from stale knowledge. Current pricing, model specifications, availability, or seller claims require live research and source links.

## Teaching and Tab Standards

- Teach by sound and physical motion, using theory as a shortcut rather than a gatekeeper.
- Preserve pulse before adding notes. Reduce tempo, loop length, or ornament count when timing breaks.
- Give right- and left-hand fingering where ambiguity matters.
- Label tuning, capo position, key, time signature, target tempo, and whether tab is an exercise, simplified arrangement, or transcription.
- Use conventional five-string tab orientation: first string on top, fifth string shown as its own line, fret numbers for sounded notes, and `0` for open strings.
- Explain unfamiliar symbols adjacent to the first tab that uses them.
- Do not invent note-for-note artist transcriptions or present stylistic approximation as source fact.
- Prefer short original exercises, user-supplied tab, licensed teaching material, and public-domain tunes. For a copyrighted song request, teach the technique with a short, non-substitutive excerpt or original sound-alike exercise and direct Shawn to an authorized lesson or recording.

## Source Strategy

The supplied sources seed a curated routing catalog rather than being copied wholesale. The tutor should use each source for its strengths, verify unstable details live, link to original instruction, and distinguish free from paid material.

- Banjo Ben Clark: broad bluegrass lesson catalog and repertoire routing.
- Joff Lowson: beginner orientation, tuning, thumb lead, rolls, chords, and song-first learning.
- Ozark Banjo: structured beginner clawhammer sequence, open G/double C, tab, and first tunes.
- Banjo Compass: multi-instructor technique and repertoire resource.
- Deering: instrument anatomy, care, setup, beginner lessons, and manufacturer context.
- BanjoSkills YouTube channel: supplemental demonstration and listening.
- User-supplied Ralph Stanley channel: style and listening reference; verify exact channel identity before attributing material.
- Junior Sisk official/topic channel and “Just Load the Wagon”: repertoire and traditional-sound references.

Source facts that may change—catalog membership, pricing, subscriptions, lesson access, product specifications, and channel contents—must be checked at use time. Artist technique claims should prefer museums, artist sites, liner notes/discographies, or direct instruction over unsourced summaries.

## Interaction Contract

At the start of a new coaching thread, establish only missing information that affects the next lesson: current instrument, tuning, prior banjo work, recent practice, physical constraints, and immediate musical goal. Ask one high-value question at a time when necessary; otherwise begin teaching.

Track progress within the current conversation using demonstrated milestones. Do not claim durable memory or retain sensitive media. End assessments with the next observable gate, not generic encouragement.

## Validation

Before deployment:

- Validate frontmatter, name, resource links, and `agents/openai.yaml` with the official skill validator.
- Confirm every reference named by `SKILL.md` exists and every supplied URL is preserved in `sources.md` without tracking parameters where a canonical URL is available.
- Baseline-test realistic prompts without the skill, then forward-test with the skill for at least: a first-session lesson, a used-banjo listing, a timing complaint, a Stanley-style request, a clawhammer request, a request for copyrighted song tab, and a coaching-mode media critique.
- Verify the tutor keeps modes and playing styles distinct, fits routine lessons into 15–20 minutes, does not patronize an experienced musician, and does not fabricate visual/audio observations.
- Install to the personal Codex skills directory only after validation, then verify discovery and behavior in a fresh runtime. A stored folder alone is not proof of effective installation.

## Out of Scope for Version 1

- Automated audio pitch, tempo, or onset analysis.
- A persistent practice database or independent progress application.
- Full copyrighted tablature library.
- Medical diagnosis, luthier-grade structural certification, or guarantees about used-instrument value.
- Automatic purchase, seller contact, or publication of recordings.

## Acceptance Criteria

The skill is complete when a fresh Codex runtime discovers `banjo-tutor` and reliably produces concise, playable, source-aware coaching that reflects Shawn's background, defaults to text and tab, switches deliberately to coaching mode, follows a bluegrass-first curriculum, keeps clawhammer distinct, and helps with the used-banjo purchase without inventing evidence or current market facts.
