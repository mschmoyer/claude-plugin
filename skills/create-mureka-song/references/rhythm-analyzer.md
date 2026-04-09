# Rhythm Analyzer Reference

Instructions for analyzing syllabic rhythm and beat mapping in song lyrics.

## Purpose

After lyrics are approved, run this analysis to ensure every line flows naturally when sung. Awkward rhythm is the #1 reason AI-generated songs sound robotic.

## Analysis Process

### Step 1: Syllable Count

For each line, count syllables and note the count:

```
Line: "I've been waiting for the light to change"    Syllables: 9
Line: "Standing in the rain"                          Syllables: 5
```

### Step 2: Stress Pattern Mapping

Map stressed (/) and unstressed (u) syllables:

```
"I've BEEN wait-ING for the LIGHT to CHANGE"
  u    /    u   /   u   u   /    u   /
```

### Step 3: Beat Grid Visualization

Show how lines map to a 4/4 beat grid (or whatever time signature fits the genre):

```
Beat:  | 1       | 2       | 3       | 4       |
Line:  | I've been| wait-ing | for the  | light   |
       |         |          | to       | change  |
```

### Step 4: Consistency Check

Within each section, lines should have similar:
- Syllable counts (within +/- 2 of each other in verses)
- Stress patterns (consistent meter)
- Phrasing length (natural breath points)

The chorus has the tightest tolerance — every chorus line should match its counterpart exactly.

## Red Flags

Flag these issues:

### Syllable Cramming
Too many syllables forced into a beat:
- BAD: "I've been contemplating all the possibilities" (15 syllables — way too many for one line)
- BETTER: "I've been thinking of what could be" (9 syllables)

### Stress Collision
Adjacent stressed syllables that create awkward emphasis:
- BAD: "DARK NIGHT COLD RAIN" (four stresses in a row)
- BETTER: "a DARK and COLD night RAIN" (alternating stress)

### Breath Points
Lines that are too long to sing in one breath:
- At moderate tempo, 10-12 syllables is the comfortable max per line
- At fast tempo, 8-10 syllables
- At slow tempo, 12-15 syllables can work

### Unnatural Emphasis
Words that would get stressed wrong by the melody:
- BAD: placing "the" or "a" on a strong beat
- BAD: stressing the wrong syllable of a multi-syllable word
- BETTER: strong beats align with naturally stressed syllables

## Genre-Specific Rhythm Notes

### Pop
- Tight, even syllable counts
- Strong downbeat emphasis
- Chorus lines often 6-8 syllables

### Hip-Hop/Rap
- More syllable flexibility
- Syncopation expected
- Internal rhyme adds flow

### Country
- Conversational rhythm
- Slightly longer lines acceptable
- Storytelling pacing — don't rush

### Rock
- Punchy, shorter lines
- Strong emphasis on beats 2 and 4
- Power in simplicity

### Ballad
- Longer, flowing lines
- More rubato (rhythmic flexibility)
- Breath points matter most here

## Output Format

Present the analysis as:

```
## Rhythm Analysis

### [Section Name]
| Line | Syllables | Pattern | Notes |
|------|-----------|---------|-------|
| "line text" | 8 | u/u/u/u/ | Clean |
| "line text" | 12 | u/uu/u/uu/ | Slightly cramped on beat 3 |

### Suggested Revisions
- Line X: "original" -> "revision" (reason: syllable count reduced from 12 to 9)
```

## Priority

Focus analysis effort in this order:
1. **Chorus** — must be perfect
2. **Pre-Chorus** — sets up the chorus rhythm
3. **Hook/title line** — wherever it appears
4. **Bridge** — can be more flexible
5. **Verses** — most rhythmic freedom allowed
