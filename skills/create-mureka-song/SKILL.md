---
name: create-mureka-song
description: Generate complete song prompts for Mureka (AI music generation platform) including title, style prompt, and lyrics. Use this skill whenever the user wants to write a song, create lyrics, make a Mureka prompt, generate music lyrics, or mentions Mureka in the context of songwriting. Also trigger when the user says things like "let's write a song about...", "I need lyrics for...", "make me a song", or references AI music generation. This skill handles the full songwriting workflow — concept -> structured lyrics -> style prompt -> rhythm/syllable quality check.
---

# Create Mureka Song

This skill walks the user through creating a complete Mureka-ready song: title, style prompt (<=1000 chars), and lyrics (<=5000 chars). The goal is radio-ready quality with strong choruses, solid syllabic rhythm, and style prompts that translate well to Mureka's AI music engine.

## Mureka Platform Rules

These are hard constraints from the platform — violating them produces bad output:

- **Production notes must use [brackets] only.** Mureka vocalizes parenthetical text (like this) as sung lyrics. Section labels, tempo cues, ad-libs, and all non-sung instructions go in [square brackets].
  - [Verse 1], [Slow build], [Whispered], [Ad-lib: yeah, yeah]
  - WRONG: (Verse 1), (Slow build), (laughing)
- **Lyrics max: 5000 characters.** Count includes section labels and whitespace.
- **Style prompt max: 1000 characters.** This is tight — be precise and prioritize.

## Workflow Overview

The conversation follows this arc. Move through it naturally — don't dump the whole process on the user upfront.

### Phase 1: Concept Discovery

Ask the user what kind of song they want. Pull out:

- **Subject/theme** — what's the song about?
- **Mood/energy** — upbeat, melancholy, hype, chill, anthemic?
- **Any style preferences** — genre, reference artists, tempo?
- **Audience/context** — is this for fun, a demo, a specific occasion?

If the user gives a clear brief ("write a country song about shipping logistics"), skip the interview and move to Phase 2. Don't over-interrogate — infer what you can and note assumptions.

### Phase 2: Lyric Drafting

Generate an initial lyric sketch using the Lyric Drafter instructions in [references/lyric-drafter.md](references/lyric-drafter.md). Read that file before drafting.

Key principles for the draft:

- **Default structure:** Verse 1 -> Pre-Chorus -> Chorus -> Verse 2 -> Pre-Chorus -> Chorus -> Bridge -> Chorus (final). The user can override this.
- **Label every section with [brackets].**
- **The chorus is king.** It should be the most memorable, singable part. Open vowel sounds carry better melodically. Keep chorus lines shorter than verse lines — they need to breathe and repeat easily.

Show the sketch to the user and ask for feedback. They may want to amend tone, swap lines, change structure, add a section, etc. Iterate until they approve.

Present the lyric sketch clearly with section labels. After each revision, confirm: "Want to keep iterating or are these lyrics good to go?"

### Phase 3: Style Prompt Generation

Once lyrics are approved, generate 3 style prompt options and present them to the user. Each option should be a distinct creative direction — not just minor wording variations.

A good Mureka style prompt prioritizes these elements (in rough order of impact):

1. **Genre/subgenre** — e.g., "90s hip-hop boom bap", "indie folk", "K-pop dance-pop"
2. **Tempo/energy** — e.g., "upbeat 128 BPM", "slow ballad", "mid-tempo groove"
3. **Vocal style** — e.g., "raspy male vocal", "ethereal female harmonies", "talk-singing"
4. **Instrumentation** — e.g., "acoustic guitar, hand claps, light percussion", "808 bass, synth pads"
5. **Mood/atmosphere** — e.g., "nostalgic and warm", "dark and brooding", "playful and bright"
6. **Production style** — e.g., "lo-fi bedroom production", "polished pop production", "live band feel"

Stay within the 1000-character limit. Don't waste characters on vague filler ("a song that feels emotional") — be specific and concrete.

Let the user pick one of the three, combine elements, or write their own. Finalize the style prompt.

### Phase 4: Rhythm & Syllable Analysis

After lyrics and style are locked, run a rhythm quality pass using the instructions in [references/rhythm-analyzer.md](references/rhythm-analyzer.md). Read that file before analyzing.

This phase:

- Maps out beats and syllables per line, visualized for the user
- Checks stressed/unstressed patterns against the intended tempo and genre
- Flags lines with awkward phrasing, too many crammed syllables, or unnatural stress
- Pays special attention to the chorus — it must flow effortlessly
- Suggests specific line rewrites where rhythm is off

Present the analysis visually — show the beat grid. If changes are needed, propose them and get user approval. Small tweaks here can make a huge difference in how the song sounds when Mureka renders it.

### Phase 5: Music Theory Pass

A final polish pass applying music theory principles:

- **Rhyme scheme consistency** — are verse rhyme patterns maintained? Are there unintentional near-rhymes that feel sloppy?
- **Vowel quality in the chorus** — open vowels (ah, oh, ee, ay) sing better than closed ones (uh, ih). Nudge chorus hooks toward open sounds.
- **Melodic phrasing** — do line lengths allow natural breathing? Are there spots where a singer would run out of air?
- **Repetition and variation** — enough repetition for catchiness, enough variation to avoid monotony? Does the chorus earn its repetitions?
- **Emotional arc** — does the song build? Does the bridge provide contrast? Does the final chorus feel like a payoff?

Suggest any final tweaks. Get user sign-off.

### Phase 6: Final Output

Present the complete, production-ready song package:

```
## [Song Title]

### Style Prompt
[the finalized style prompt]

### Lyrics
[the finalized lyrics with all bracket-notation intact]
```

Confirm character counts are within limits. If either exceeds the limit, trim and get approval.

## Quality Bar

Before presenting the final output, verify:

- [ ] All production notes use [brackets], never (parentheses)
- [ ] Lyrics <= 5000 characters
- [ ] Style prompt <= 1000 characters
- [ ] Chorus is the strongest, most memorable section
- [ ] Every section is labeled with [brackets]
- [ ] No awkward syllable cramming in any line
- [ ] Rhyme scheme is consistent within sections
- [ ] Emotional arc builds across the song
