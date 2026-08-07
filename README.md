# fern-documentary

> A Claude Code skill that turns one sentence into a complete Fern-style 3D documentary production blueprint — timeline, asset prompts, 30-second motion prompts, narration, and an edit checklist.

## Overview

[Fern](https://www.youtube.com/@FernTV) makes cinematic 3D documentaries: minute-by-minute
incident reconstructions narrated in a flat, clinical voice. A real Fern episode takes
researchers, writers, and 3D animators.

This skill compresses the *planning department* of that studio into a single reply. You give
it one idea — "Make me a Fern-style documentary about X, treat it as a real incident" — and
it returns a complete production blueprint you execute yourself in
[Higgsfield](https://higgsfield.ai).

**It never generates media.** No images, no video, no audio. The deliverable is the plan:
every prompt sits in its own copy-button code block, ready to paste. The reason it works this
way is the skill's core insight — *writing a script is easy; the hard part is making every
shot look like it belongs in the same film.* So every visual decision is locked at the
planning stage, before you spend a single generation credit.

| | |
|---|---|
| **Input** | One sentence |
| **Output** | Case file: timeline · scene table · asset registry · motion prompts · narration · edit checklist |
| **Pipeline** | Higgsfield stills → Seedance 2.5 (30s blocks, native audio) → SeedAudio narration |
| **Default film** | 3 blocks ≈ 1:30 of footage |
| **You generate** | Everything. Manually. |

## Install

The skill is a plain directory — `SKILL.md` plus three reference files. Copy it into either
skills location.

### Global (available in every project)

```bash
git clone https://github.com/tmoody1973/claude-skill-fern-documentary.git
cp -R claude-skill-fern-documentary/skills/fern-documentary ~/.claude/skills/
```

### Project-scoped (this repo only)

```bash
mkdir -p .claude/skills
cp -R /path/to/claude-skill-fern-documentary/skills/fern-documentary .claude/skills/
```

Verify — the skill should appear in Claude Code's skill listing as `fern-documentary`:

```bash
ls ~/.claude/skills/fern-documentary/
# SKILL.md  references/
```

### Use it

Just ask. The skill's description matches natural phrasing, so no slash command is needed:

```
Make me a Fern-style documentary about the 1986 Chernobyl control-room shift.
Treat it as a real incident.
```

It replies with the whole blueprint in one message — no interview, no stopping for approval.
Missing decisions are inferred and each inference is stated in one line in the case-file header.

## How it works

### The Fern formula — four pillars

Drop one and it stops feeling like Fern:

1. **Minute-by-minute timeline storytelling** — every scene carries an in-world clock time, and
   the narration keeps citing it ("At 09:14…"). Those timestamps become overlay graphics in the edit.
2. **Cinematic 3D reconstruction** — one locked visual style per film. Consistency is engineered,
   never hoped for.
3. **A cold, clinical narrator that sounds like evidence** — the voice never reacts, never sells.
   It reads the case file into the record.
4. **Curiosity loops** — every non-final scene ends on an open door; the film opens one big loop
   and closes it only at the end.

Above all: **treat every story as a real incident.** Real events get case-file treatment
naturally; fictional topics get it deliberately — dates, clock times, file numbers, clinical
language, zero winking at the camera. Playing it straight is the signature.

### Two formats, two style bibles

The skill picks a format from the topic, then reads the matching bible before writing any prompt.

| Format | Use for | Look | Reference |
|---|---|---|---|
| **Incident Reconstruction** | Single events at human scale — an accident, a disappearance, a heist, an origin story | Low-poly environments, stylized geometric figures, motivated cinematic lighting, muted palette with one accent color | [`style-incident.md`](skills/fern-documentary/references/style-incident.md) |
| **Large-Scale Investigation** | Geographic scale — a vanished aircraft, a search operation, a spreading disaster | Night cartography, glowing route lines, radar sweeps, search grids, topographic relief, amber + cyan on deep navy | [`style-investigation.md`](skills/fern-documentary/references/style-investigation.md) |

Narration is shared across both: [`narration.md`](skills/fern-documentary/references/narration.md).

### Scene math

Every scene is **one 30-second Seedance 2.5 generation** — a "block." That's the economic engine:
instead of stitching dozens of mismatched clips, one prompt carries an entire continuous scene,
and the film's visual foundation is done in a handful of generations.

```
blocks = ceil(minutes × 60 / 30)
```

- One block = one scene = **one location, no cuts inside the block**. Camera movement inside is
  encouraged; location changes happen in the edit, between blocks.
- Arc across blocks: routine → anomaly → escalation → aftermath. At 3 blocks that's
  setup / incident / aftermath, with the final block earning the loop close.
- Clock times run chronologically across the film (08:41 → 08:52 → 09:14).

### The two consistency locks

Films fall apart when the style drifts mid-scene. Two mechanisms prevent it, and they are the
most important thing in the skill:

**Lock 1 — the style suffix.** Each style bible defines one STYLE SUFFIX sentence with an
`[ACCENT]` slot. Fill it once, then append it **verbatim to every image prompt and every motion
prompt in the film**. Never paraphrase, shorten, or "improve" it between prompts — one changed
word is how drift starts.

**Lock 2 — reference images.** Seedance 2.5 accepts up to 50 references. Every asset a scene shows
is generated once as a still, then attached to that block. Each scene pack ends with an `Attach:`
line listing every asset ID — dump them all in, including extra angles. Same references across
blocks = same world across the film.

Two corollaries:
- A motion prompt may only show **registered assets**. If a beat needs a forklift, register
  `PROP-04` first.
- Every recurring character keeps one **descriptor line** (age, build, hair, clothing with colors,
  one distinguishing item) reused word-for-word in every prompt that shows them.

**No readable text inside generations** — models garble it. Timestamps, labels, and captions are
edit overlays. In the investigation format, HUD elements are abstract tick marks, never words.

### Narration rules

The narrator is reading paperwork into the record, not telling a story.

- **Present tense, always.** "He signs into the lab." Past tense turns a file into a story.
- **Short declarative sentences.** Fragments land like stamped exhibits: "Eleven visits. No incidents."
- **Numbers are texture.** At least one per scene — clock times, counts, distances, IDs.
  Precision is what makes an invented incident feel documented.
- **Withhold, then name.** "The specimen," "the individual in the east stairwell" — reveal what
  things actually are only when the timeline forces it.
- **Zero editorializing.** If a fact is shocking, state it flatter than the facts around it.

Word budget (the clinical read runs ~2.4 words/second):

| Block | Target | Hard max |
|---|---|---|
| 30s | ~65 words | 75 |
| 15s | ~32 words | 38 |
| 10s | ~22 words | 26 |

### Blueprint output

Delivered in this order, every prompt in its own labeled code block:

```
CASE FILE header   — title, logline, format, runtime, generation count, accent color
TIMELINE           — chapters with clock ranges
SCENE TABLE        — # | chapter | clock | what happens | assets
HIGGSFIELD SETTINGS — the cheat block (stills / blocks / narration settings)
ASSET REGISTRY     — CHAR-xx, LOC-xx, PROP-xx (or MAP-, TER-, OVL-, VEH-) + image prompt each
SCENE PACKS        — per scene: narration (w/ word count) + 30s motion prompt + Attach line
NARRATION MASTER   — full VO in one paste + SeedAudio voice card
EDIT CHECKLIST     — assembly, overlays, pacing, export
```

## Production workflow

1. **Stills** — Higgsfield → Create → Image, 16:9. Paste each asset prompt, regenerate until it
   looks right, download every keeper. Extra angles are free consistency ammo.
2. **Blocks** — Seedance 2.5, duration 30s, **native audio ON**. Upload every reference from the
   scene's `Attach:` line, paste the motion prompt, generate. Queue all blocks rather than watching
   one render. If a block drifts off-style, re-run it with the same references *before* touching
   the prompt.
3. **Narration** — Audio tab → SeedAudio. Dial the voice per the voice card, calibrate on one
   sentence 3–5 times adjusting one dial at a time, then generate the full script in one take.
   **Save the voice as an asset** — every future episode reuses it.
4. **Edit** — narration on top, the blocks' native audio bed ducked under it, small monospaced
   timestamp overlays in the corner, extend push-ins on evidence, trim dead air.

## Other modes

**Mini mode** — ask for a single sequence (a teaser, a test, a 10-second search-grid shot) and the
skill skips the case file: 2–4 asset prompts + one motion prompt + optional narration line, under
the same two locks.

**Real events** — for incidents with real victims the skill holds to verified public facts only,
no gore, no lingering on victims, and generalizes private individuals unless they're part of the
public record. The clinical distance *is* the style.

## Repo structure

```
claude-skill-fern-documentary/
├── README.md
└── skills/
    └── fern-documentary/
        ├── SKILL.md                          # The skill: formula, flow, output template
        └── references/
            ├── narration.md                  # Voice rules, word budgets, curiosity loops, voice card
            ├── style-incident.md             # Style bible: human-scale reconstructions
            └── style-investigation.md        # Style bible: geographic-scale investigations
```

## Attribution

This skill was distributed as a `.skill` bundle; **the original author is unknown to this repo's
maintainer**. This repository packages and documents it for easier installation and reference —
the skill files under `skills/fern-documentary/` are unmodified from the source bundle.

If you're the author and want attribution added or the repo taken down, open an issue.

"Fern" refers to the YouTube channel whose editorial style this skill emulates; this project is
unaffiliated with it. Higgsfield, Seedance, and SeedAudio are third-party products referenced by
the workflow, also unaffiliated.
