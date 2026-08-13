# Banjo Tutor

`banjo-tutor` is a personal Codex skill for learning five-string banjo from the first used-instrument search through confident traditional playing.

It is designed for an experienced musician who is new to banjo: explanations can move efficiently through rhythm, harmony, and ear training, while posture, picks, rolls, fifth-string technique, setup, and banjo-specific coordination are taught from first principles.

## Direction

The primary path is three-finger bluegrass, with Ralph Stanley's hard-driving mountain sound as a long-term stylistic north star. A clearly separated secondary path teaches clawhammer, including the rhythmic character heard in Tony Mabe's playing on Junior Sisk's “Just Load the Wagon.”

The tutor teaches foundations before imitation. It distinguishes general three-finger technique, Scruggs vocabulary, Stanley-style observations, and clawhammer rather than treating them as interchangeable “banjo style.”

## Modes

### Default text-and-tab mode

Routine lessons are sized for 15–20 minutes and include:

- one musical objective;
- the minimum technique needed to reach it;
- original ASCII tab when tab helps;
- a timed practice block;
- a measurable repeat-or-advance gate; and
- one listening target or next milestone.

### Coaching mode

When given audio, video, photographs, timing data, or detailed practice observations, the tutor provides evidence-bounded critique. It identifies the highest-leverage correction, prescribes a short diagnostic and corrective drill, and defines a measurable retest.

## Learning Paths

- Used-banjo selection and first setup
- Three-finger posture, pick attack, timing, rolls, chords, ornaments, tunes, and backup
- Traditional drive and deliberate Stanley-style study
- Separately labeled clawhammer foundations and repertoire
- Listening, self-assessment, and media-based coaching

Progress is determined by demonstrated control rather than a calendar. Timing and relaxed repeatability come before speed.

## Repository Layout

```text
.
├── README.md
├── banjo-tutor/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/
│       ├── curriculum.md
│       ├── technique.md
│       ├── coaching-mode.md
│       ├── repertoire-and-style.md
│       ├── used-banjo-and-setup.md
│       └── sources.md
├── docs/superpowers/
│   ├── plans/
│   └── specs/
└── evals/
```

Only `banjo-tutor/` is installed as the runtime skill. Repository documentation and evaluations remain outside the installed package.

## Example Requests

- “Build my first 15-minute practice session before I own a banjo.”
- “Compare these two used banjo listings for a bluegrass-first beginner.”
- “Teach me a forward roll without talking down to me about eighth notes.”
- “Give me a Stanley-style listening exercise without pretending it is a Ralph Stanley transcription.”
- “Switch to clawhammer and teach me the rhythmic feel behind ‘Just Load the Wagon.’”
- “Enter coaching mode and critique this video of my right hand.”

## Source Foundation

The initial source catalog includes [Banjo Ben Clark](https://banjobenclark.com/lessons), [Joff Lowson](https://jofflowson.com/banjo-for-complete-beginners/learn-to-play-the-banjo/), [The Ozark Banjo Co.](https://ozarkbanjo.com/free-beginner-clawhammer-banjo-lessons), [Banjo Compass](https://banjocompass.com/), [Deering](https://www.deeringbanjos.com/pages/learn-banjo), [BanjoSkills](https://www.youtube.com/channel/UCtyDtcUZlUWiSRBO39dXw1g), and user-selected Ralph Stanley and Junior Sisk listening references.

These sources are routed by strength and linked, not copied wholesale. Current prices, product specifications, availability, subscriptions, and lesson catalogs must be verified live when used.

## Content Boundaries

The tutor favors original exercises, public-domain tunes, user-supplied material, and authorized lessons. It does not fabricate artist transcriptions or provide a substitute for copyrighted commercial tablature. Media critique is limited to observable evidence and is not medical or luthier-grade diagnosis.

## Status

The source skill and its behavioral evaluation are complete. Installation and fresh-runtime discovery remain pending until Task 7 passes; a valid source folder is not proof that the skill is installed.

See the [approved design specification](docs/superpowers/specs/2026-08-13-banjo-tutor-design.md) for the complete behavior and acceptance criteria.
