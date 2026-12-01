# Drum Hit Analysis

### Loudness and timing in 491 real drum performances

*An independent, personal-interest study of the Groove MIDI Dataset · Min · November 2026*

---

## Contents

- [Summary](#summary)
- [1. Introduction](#1-introduction)
- [2. Data](#2-data)
- [3. Method](#3-method)
- [4. Results](#4-results)
  - [4.1 Does harder mean tighter?](#41-does-harder-mean-tighter)
  - [4.2 Does louder mean earlier?](#42-does-louder-mean-earlier)
  - [4.3 Ghost notes](#43-ghost-notes)
  - [4.4 Flams and grace notes](#44-flams-and-grace-notes)
  - [4.5 Hitting past velocity 127](#45-hitting-past-velocity-127)
  - [4.6 Drummer profiles and genre](#46-drummer-profiles-and-genre)
- [5. Limitations](#5-limitations)
- [6. Conclusion](#6-conclusion)
- [References and licence](#references-and-licence)

---

## Summary

I went through every groove in the Groove MIDI Dataset (491 performances by 10 drummers, about 420,000 hits) to test two common ideas about drumming: that **hitting harder makes you tighter**, and that **louder hits land earlier**.

| Question | Answer | Key number |
|---|---|---|
| Does harder mean tighter? | **Yes, up to a point** | Softest snare notes scatter about 31 ms, loudest about 17 ms |
| Does it keep improving the harder you hit? | **No** | Kick levels off around velocity 50, snare around 100 |
| Does louder mean earlier? | **Only slightly** | About 0.8 ms earlier per 10 velocity, mostly from one drummer |
| How common are ghost notes? | **Very** | 47% of snare hits are at velocity 50 or below |
| Do flams have a typical shape? | **Yes** | Grace note about 28 ms early, at about half the velocity |
| How often is velocity 127 hit? | **Constantly on backbeats** | 57% of snare backbeats are exactly 127 |
| Drummer or genre: which shapes feel more? | **The drummer** | Except for how late the in-between 16ths sit |

---

## 1. Introduction

I spend a lot of time with drum MIDI, and two ideas keep coming up whenever people talk about "feel":

1. **Hitting harder makes you tighter.** A confident, full stroke lands where you mean it to.
2. **Louder hits land earlier.** When drummers dig in, they push ahead of the beat.

Both sound plausible, and both are easy to say and hard to check by ear. So I wanted to see whether real performances back them up. Along the way, I also looked at three things that kept turning up in the data: ghost notes and flams, which are soft by design; the velocity 127 ceiling, where the hardest hits all look the same; and how much individual drummers and musical genres differ.

This is a personal project, done out of curiosity and shared because I found the answers interesting. Every number in this report comes from the accompanying notebook, [`Drum_Hit_Analysis.ipynb`](Drum_Hit_Analysis.ipynb), which recomputes everything from the raw MIDI files.

---

## 2. Data

### The dataset

The [Groove MIDI Dataset](https://magenta.tensorflow.org/datasets/groove) was recorded by Google Magenta and published with the paper by Gillick et al. (2019). Ten drummers played a Roland TD-11 electronic kit along to a metronome, and every hit was recorded as MIDI. I used the 491 groove ("beat") performances in 4/4: 12.7 hours of playing, about 420,000 hits, from 50 to 290 BPM. The short stand-alone fill recordings were left out.

### Terms used in this report

- **Velocity**: how hard a note was hit, as the kit recorded it. 1 is barely touching the drum, 127 is the top of the scale.
- **ms**: milliseconds (thousandths of a second). For scale, a 16th note at 120 BPM lasts 125 ms, and most people start to notice a timing difference on its own somewhere around 10 to 20 ms.
- **Early and late**: negative numbers mean a hit came early (rushing), positive means late (laid back).
- **Ghost note**: a deliberately quiet snare tap between the main beats.
- **Flam and grace note**: two strokes on the same drum almost at once. The soft first stroke is the grace note.
- **Backbeat**: the snare on beats 2 and 4.

---

## 3. Method

![The five steps of the method](figures/00_method_steps.png)

*Figure 1. The method in five steps.*

### Measuring timing against the "usual spot"

A drummer who always puts the snare 8 ms behind the click on beat 2 isn't being sloppy; that's their feel. So instead of measuring every hit against the metronome, I measure it against **where that drummer usually put that drum on that 16th note in that performance** (the average over at least four such hits). What's left over is the hit-to-hit scatter, which is what "tight" or "loose" is really about.

![One real example measured from the metronome and from the usual spot](figures/00_method_example.png)

*Figure 2. A real example: 25 snare hits on beat 2 from one performance by drummer7. The dots are identical in both panels; only the reference line changes.*

In this example the drummer plays this snare about 19 ms ahead of the metronome as a habit. Measured from the metronome (A), a typical hit is 18 ms off. Measured from the usual spot (B), it is only about 13 ms off. The difference is feel, and what remains is scatter.

### Spread and loudness

**Spread** is how far hits typically land from their usual spot. Smaller spread means tighter playing. I use a robust version (based on the median distance), so a handful of wild hits can't dominate it.

In these grooves, the typical hit sits about 26 ms from the metronome grid but only about 18 ms from its usual spot. A good part of what looks like "off the grid" is deliberate, repeatable feel.

Loudness is treated the same way where it matters. In section 4.2, "louder" means **louder than that drummer usually played that note**, so a snare backbeat is never compared with a quiet hi-hat.

---

## 4. Results

### 4.1 Does harder mean tighter?

![Spread by velocity for snare, kick and closed hi-hat](figures/02_harder_tighter.png)

*Figure 3. Typical distance from the usual spot, by velocity, for the three drums that carry most grooves.*

This is the clearest result in the dataset. **The softest snare notes stray from their usual spot about 1.8 times as far as the loudest ones**: about 31 ms against 17 ms. On the kick it's about 28 ms against 16 ms. Across all drums, the softest fifth of hits has a spread of about 22 ms and the loudest fifth about 16 ms.

The shape of the lines matters as much as the gap. All the change is at the soft end. The kick stops getting tighter at around velocity 50 and the snare at around 100. Beyond that, **hitting even harder doesn't make you any tighter.** The closed hi-hat and ride hardly change at all: they're played at a steady, moderate level and stay about equally tight across the board.

**Is it just ghost notes and flams?** Ghost notes and grace notes are soft *and* deliberately placed off the usual spot, so they could fake this pattern on their own. I took them all out and looked again. The gap shrinks a little but doesn't go away: snare notes between velocity 50 and 64, with no ghosts and no flams, still spread about 23 ms, against 17 ms for the loudest ones.

My reading is that a committed, full stroke is a consistent stroke, while a tentative, soft one wanders. Once a stroke is committed, extra force adds nothing.

### 4.2 Does louder mean earlier?

![Timing against how much louder or softer than usual a hit was](figures/01_louder_earlier.png)

*Figure 4. Average distance from the usual spot against how much louder or softer than usual each hit was. Each dot is a tenth of that drum's hits.*

Louder-than-usual hits do land earlier, but by very little: **about 0.8 ms earlier for every 10 velocity louder**, across all drums. Loudness explains only about half a percent of the hit-to-hit timing scatter. The kick shows it most (about 2 ms per 10 velocity), the hi-hats barely at all, and the hi-hat pedal goes slightly the other way.

Two things make me cautious about calling it a rule:

- **Much of it is at the soft end.** The steepest part of Figure 4 is on the left: kick notes much softer than usual drag behind by 6 to 12 ms, while loud hits rush ahead by only a few ms.
- **It's mostly one person.** Drummer5's loudest-than-usual hits land about 19 ms ahead of their softest-than-usual ones. For every other drummer the gap is within about 3 ms either way, and two of them (drummers 3 and 10) lean slightly the other way. Without drummer5, the overall effect roughly halves. About 7 in 10 performances lean "louder = earlier", but gently.

So "louder means earlier" is a small, personal habit, not a law of drumming. "Softer means looser" is the much stronger story.

### 4.3 Ghost notes

![Snare velocity distribution](figures/03_snare_velocity.png)

*Figure 5. All snare velocities. The dashed line is the ghost-note threshold at velocity 50; the dark bar is velocity 127.*

Snare velocities split into two clear groups: a soft cluster around velocity 30 and loud accents piling up at the top. I used **velocity 50** as the line for a ghost note, and by that measure **47% of all snare hits are ghost notes**.

- Ghost notes are much looser: about 28 ms spread against 19 ms for the other snare notes.
- They're spread all over the bar, a bit more often on the "e" and "a" 16ths, and least often on beats 2 and 4, where the backbeat lives.
- How much a drummer uses them is very personal. Drummer3 plays ghost notes on only 8% of snare hits; drummers 1, 2 and 5 on more than half.
- By genre, Latin, jazz, funk and New Orleans grooves are the most ghost-heavy (just over half of snare hits), pop the least (about a quarter).

### 4.4 Flams and grace notes

![Flam timing and velocity](figures/04_flams.png)

*Figure 6. Snare flams: how far ahead the grace note comes (left) and the velocity of grace and main notes (right).*

I looked at every pair of snare hits less than 50 ms apart. Most turned out not to be flams at all, but quick, even doubles inside ghost-note patterns. The true flams (soft grace, loud main stroke) have a clear shape:

- **The grace note comes about 28 ms before the main note** (half of them between 19 and 37 ms).
- **It's played at about half the main note's velocity** (typically around 29 against 73).
- **The main note itself lands about 11 ms early**, so the pair as a whole is centred slightly before the beat. It's as if drummers aim the *flam* at the beat, not just the main stroke.

Some drummers flam a lot (drummers 1 and 5, about 25 to 28 flams per 1,000 snare hits) and some almost never (drummer3 played one).

### 4.5 Hitting past velocity 127

![Snare backbeats piling up at 127, and the estimated true level](figures/05_ceiling_127.png)

*Figure 7. Left: snare backbeat velocities. Right: estimated true average backbeat level per performance, against how many of its backbeats were capped at 127.*

MIDI velocity stops at 127. Hit the drum harder than the kit's top level and the note is still stored as 127, so a 127 really means "127 *or harder*".

For snare backbeats this happens all the time: **57% of all backbeats are exactly 127**, and in about half the performances most of the backbeats are capped. Only 15% of performances never touch the ceiling. Some drummers live there: drummers 6, 8 and 10 have more than 80% of their backbeats at 127.

It's still possible to estimate what's above the ceiling. If a drummer's backbeats vary around some average, the shape of the part you *can* see tells you roughly where the hidden part sits (a standard "censored" statistical fit). Doing that per performance, the drummers who hit the ceiling most of the time come out with a true backbeat level typically in the **130s and 140s**. Many of these drummers were regularly hitting harder than the MIDI scale can describe.

Two side effects:

- **It hides how much the backbeat varies.** In performances that rarely hit the ceiling, a backbeat wobbles about 10 velocity from one hit to the next. In heavily capped ones the wobble almost disappears, not because the drummer got more consistent, but because every hit reads 127.
- **It doesn't seem to hide a timing effect.** Hits at exactly 127, which include the very hardest strokes, are no tighter than hits at 113 to 126. That fits the result in section 4.1. And the small "louder = earlier" effect survives taking out every capped note.

### 4.6 Drummer profiles and genre

![Push and spread per drummer](figures/06_drummers.png)

*Figure 8. Each drummer's average position against the click (left) and typical spread around their usual spot (right).*

**Push** is where a drummer sits against the metronome on average. Most of these drummers play ahead of the click, from about 14 ms early (drummer7) to about 3 ms late (drummer3). Part of that could be a fixed delay in the recording setup, so it's best read as a comparison between drummers rather than an absolute. **Spread** varies too: the tightest drummers (drummers 3 and 8) scatter about 15 ms around their usual spot, the loosest (drummer6) about 31 ms.

| Drummer | Push (ms) | Spread (ms) | Ghost notes | Backbeats at 127 | In a few words |
|---|---|---|---|---|---|
| drummer1 | −12 | 16 | 56% | 35% | Ahead of the click, ghost-heavy, flams a lot |
| drummer2 | +1 | 23 | 60% | 0% | On the click, soft backbeat, ghost-heavy |
| drummer3 | +3 | 16 | 8% | 49% | Tight and even, almost no ghosts or flams |
| drummer5 | −10 | 20 | 59% | 17% | Ghost-heavy; strongest "louder = earlier" |
| drummer6 | −12 | 31 | 33% | 82% | Loud and loose |
| drummer7 | −14 | 19 | 43% | 33% | Furthest ahead of the click |
| drummer8 | −5 | 15 | 34% | 81% | Tightest, backbeats at the ceiling |
| drummer9 | −6 | 19 | 21% | 60% | Few ghosts, loud backbeats |

*Table 1. Profiles of the drummers with enough straight-feel grooves. Drummer4 (6 takes) and drummer10 (jazz swing only) are in the notebook.*

![How late the "e" and "a" 16ths sit, by genre](figures/07_genre_e_a.png)

*Figure 9. How late the in-between 16ths sit compared with each performance's average, by genre (number of performances in brackets).*

Genre has one clear signature: **how late the in-between 16ths (the "e" and "a" of "1 e & a") sit.** They're close to the grid in Latin, jazz, rock and hip-hop, a little late in funk, and clearly late in pop, soul and New Orleans grooves (15 to 20 ms). That partial lean towards swing is a big part of what makes those grooves feel laid back and "greasy" rather than square.

**Which matters more, the drummer or the genre?** I tried guessing each performance's numbers from the other performances by the same drummer, and separately from the other performances in the same genre. Knowing the drummer gets you much further for push (30% of the differences between performances, against 5% for genre), spread (19% against 5%) and ghost-note use (45% against 12%). For the "e"/"a" lateness, drummer and genre tell you about equally much (10% and 9%). Most genres here were played by only a handful of drummers, though, so some of what looks like a genre difference is really one player's habit.

---

## 5. Limitations

- **One electronic kit.** Every performance was played on the same Roland TD-11, to a metronome. An acoustic kit, a different velocity setting or no click could all change the numbers, and the pile at 127 is partly down to this kit's settings.
- **Ten drummers, unevenly.** A few drummers played most of the grooves.
- **Short takes.** Most grooves are under a minute, so slow drift over a whole song barely shows up here.
- **Straight 16th grid.** Swing and shuffle grooves don't fit a straight grid, so they're left out of the push and genre-placement numbers. That also leaves out drummer10, whose grooves are all jazz swing.
- **Push includes the setup.** The average offset from the click can include a fixed delay in the recording chain.
- **Patterns, not causes.** None of this proves that hitting harder *causes* tighter timing. It shows that the two go together.

---

## 6. Conclusion

The idea that **hitting harder makes you tighter** holds up, with an important twist. Soft notes, especially on snare and kick, wander about one and a half to twice as far from their usual spot as loud ones, and that survives taking out ghost notes and flams. But the benefit stops at a moderate, committed level: past roughly velocity 50 on the kick and 100 on the snare, extra force doesn't tighten anything. "Softer means looser" describes the data better than "harder means tighter".

The idea that **louder hits land earlier** is real but tiny: under 1 ms per 10 velocity, far below what anyone could hear note by note, and mostly the habit of one drummer.

The side questions turned out to be just as interesting. Ghost notes make up nearly half of all snare hits, and flams have a consistent shape: a grace note about 28 ms ahead at about half the velocity. The velocity 127 ceiling is hit constantly on backbeats, which hides how hard many drummers were really playing and how much their accents varied. And the drummer shapes the feel far more than the genre does, except for one thing genre really controls: how late the in-between 16ths sit.

If I take one thing away, it's that "feel" in this data is mostly personal and mostly about the soft notes. The loud notes are where the playing is most consistent; the quiet ones are where the variety lives.

---

## References and licence

Gillick, J., Roberts, A., Engel, J., Eck, D. and Bamman, D. (2019). *Learning to Groove with Inverse Sequence Transformations*. Proceedings of the 36th International Conference on Machine Learning (ICML), PMLR 97.

**Data.** Groove MIDI Dataset, Google Magenta: [magenta.tensorflow.org/datasets/groove](https://magenta.tensorflow.org/datasets/groove). Licensed under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Changes: the statistics, tables and charts in this report are my own analysis computed from the MIDI files. The dataset itself is not included in this repository.

**Code.** All numbers and figures come from [`Drum_Hit_Analysis.ipynb`](Drum_Hit_Analysis.ipynb) in this repository.
