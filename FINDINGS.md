# Do drummers hit harder to play tighter?

*What 12.7 hours of real drum grooves say about loudness and timing.*

I spend a lot of time with drum MIDI, and two ideas kept coming up whenever people talk about "feel":

1. **Hitting harder makes you tighter.** A confident, full stroke lands where you mean it to.
2. **Louder hits land earlier.** When drummers dig in, they push ahead of the beat.

Both sound plausible. I wanted to see whether real performances back them up, so I went through every groove in the Groove MIDI Dataset: 491 performances by 10 drummers, about 420,000 individual hits. This page is the plain-language version of what I found. The full working, with every table and chart, is in the notebook [`Drum_Hit_Analysis.ipynb`](Drum_Hit_Analysis.ipynb).

**The short version:** harder really does mean tighter, but only up to a point. Louder-than-usual hits do land a touch earlier, but the effect is tiny and mostly comes from one drummer. Along the way I found that almost half of all snare hits are ghost notes, that flams have a surprisingly consistent shape, and that more than half of all snare backbeats were hit harder than MIDI can even record.

---

## A few words first

- **Velocity** is how hard a note was hit, as the electronic kit recorded it: 1 is barely touching the drum, 127 is the top of the scale.
- **ms** means milliseconds (thousandths of a second). For scale: a 16th note at 120 BPM lasts 125 ms, and most people start to notice a timing difference on its own somewhere around 10 to 20 ms.
- **Early and late.** Negative numbers mean a hit came early (rushing), positive means late (laid back).
- **The usual spot.** A drummer who always puts the snare 8 ms behind the click on beat 2 isn't being sloppy; that's their feel. So instead of measuring every hit against the metronome, I measure it against where *that drummer* usually put *that drum* on *that 16th note* in *that performance*. What's left over is the hit-to-hit scatter, which is what "tight" or "loose" is really about.
- **Spread** is how far hits typically land from their usual spot. Smaller spread means tighter playing.

In these grooves, the typical hit sits about 26 ms from the metronome grid, but only about 18 ms from its usual spot. So a good part of what looks like "off the grid" is actually deliberate, repeatable feel.

---

## 1. Does harder mean tighter? Yes, up to a point

![Spread by velocity for snare, kick and closed hi-hat](figures/02_harder_tighter.png)

This is the clearest result in the whole dataset. **The softest snare notes stray from their usual spot about 1.8 times as far as the loudest ones**: about 31 ms against 17 ms. On the kick it's about 28 ms against 16 ms. Across all drums, the softest fifth of hits has a spread of about 22 ms and the loudest fifth about 16 ms.

But look at the shape of those lines. All the change is at the soft end. The kick stops getting tighter at around velocity 50 and the snare at around 100. Beyond that, **hitting even harder doesn't make you any tighter.** The hi-hat and ride hardly change at all: they're played at a steady, moderate level and stay about equally tight across the board.

**Is it just ghost notes and flams?** That was my first worry. Ghost notes (quiet snare taps between the main beats) and grace notes (the soft first stroke of a flam) are soft *and* deliberately off the usual spot, so they could fake this pattern on their own. So I took them all out and looked again. The gap shrinks a little but doesn't go away: snare notes between velocity 50 and 64, with no ghosts and no flams, still spread about 23 ms, against 17 ms for the loudest ones.

My reading is that a committed, full stroke is a consistent stroke, while a tentative, soft one wanders. Once a stroke is "committed", extra force adds nothing.

---

## 2. Does louder mean earlier? A little, and mostly for one drummer

![Timing against how much louder or softer than usual a hit was](figures/01_louder_earlier.png)

Here I compared each hit's loudness with how loud that drummer usually played that same note, so that "louder" means "louder than usual", not "a snare backbeat compared with a quiet hi-hat".

Louder-than-usual hits do land earlier, but by very little: **about 0.8 ms earlier for every 10 velocity louder**, across all drums. Loudness explains only about half a percent of the hit-to-hit timing scatter. The kick shows it most (about 2 ms per 10 velocity), the hi-hats barely at all, and the hi-hat pedal actually goes slightly the other way.

Two things make me cautious about calling it a rule:

- **Much of it is at the soft end.** In the chart, the steepest part is on the left: kick notes much softer than usual drag behind by 6 to 12 ms. Loud hits rush ahead by only a few ms.
- **It's mostly one person.** Drummer5's loudest-than-usual hits land about 19 ms ahead of their softest-than-usual ones. For every other drummer the gap is within about 3 ms either way, and two of them (drummers 3 and 10) lean slightly the other way. Without drummer5, the overall effect roughly halves. About 7 in 10 performances lean "louder = earlier", but gently.

So "louder means earlier" is a small, personal habit, not a law of drumming. "Softer means looser" is the much stronger story.

---

## 3. Ghost notes: almost half the snare part

![Snare velocity distribution](figures/03_snare_velocity.png)

Snare velocities split into two clear groups: a soft cluster around velocity 30 and loud accents piling up at the top. I used **velocity 50** as the line for a ghost note, and by that measure **47% of all snare hits are ghost notes**. That surprised me.

- Ghost notes are much looser: about 28 ms spread against 19 ms for the other snare notes.
- They're spread all over the bar, a bit more often on the "e" and "a" 16ths, and least often on beats 2 and 4, where the backbeat lives.
- How much a drummer uses them is very personal. Drummer3 plays ghost notes on only 8% of snare hits; drummers 1, 2 and 5 on more than half.
- By genre, Latin, jazz, funk and New Orleans grooves are the most ghost-heavy (just over half of snare hits), pop the least (about a quarter).

---

## 4. Flams and grace notes have a consistent shape

![Flam timing and velocity](figures/04_flams.png)

A flam is a soft grace note followed almost immediately by the main stroke. I looked at every pair of snare hits less than 50 ms apart.

Most fast snare pairs turned out not to be flams at all, but quick, even doubles inside ghost-note patterns. The true flams (soft grace, loud main stroke) have a clear shape:

- **The grace note comes about 28 ms before the main note** (half of them between 19 and 37 ms).
- **It's played at about half the main note's velocity** (typically around 29 against 73).
- **The main note itself lands about 11 ms early**, so the pair as a whole is centred slightly before the beat. It's as if drummers aim the *flam* at the beat, not just the main stroke.

Some drummers flam a lot (drummers 1 and 5, about 25 to 28 flams per 1,000 snare hits) and some almost never (drummer3 played one).

---

## 5. Hitting "past" 127

![Snare backbeats piling up at 127, and the estimated true level](figures/05_ceiling_127.png)

MIDI velocity stops at 127. Hit the drum harder than the kit's top level and the note is still stored as 127. So a 127 really means "127 *or harder*".

For snare backbeats (the snare on beats 2 and 4), this happens all the time: **57% of all backbeats are exactly 127**, and in about half the performances most of the backbeats are capped. Only 15% of performances never touch the ceiling. Some drummers live there: drummers 6, 8 and 10 have more than 80% of their backbeats at 127.

You can still estimate what's above the ceiling. If a drummer's backbeats normally vary around some average, the shape of the part you *can* see tells you roughly where the hidden part sits. Doing that per performance, the drummers who hit the ceiling most of the time come out with a "true" backbeat level typically in the **130s and 140s**. Many of these drummers were regularly hitting harder than the MIDI scale can describe.

Two side effects:

- **It hides how much the backbeat varies.** In performances that rarely hit the ceiling, a backbeat wobbles about 10 velocity from one hit to the next. In heavily capped ones the wobble almost disappears, not because the drummer got more consistent, but because every hit reads 127.
- **It doesn't hide a timing effect, as far as I can tell.** Hits at exactly 127 (which include the very hardest strokes) are no tighter than hits at 113 to 126. That fits the "harder stops helping" result above. And the small "louder = earlier" effect survives taking out every capped note.

---

## 6. Drummers have personalities; genres less so

![Push and spread per drummer](figures/06_drummers.png)

**Push** is where a drummer sits against the metronome on average. Most of these drummers play ahead of the click, from about 14 ms early (drummer7) to about 3 ms late (drummer3). Part of that could be a fixed delay in the recording setup, so it's best read as a comparison between drummers rather than an absolute. **Spread** varies too: the tightest drummers (drummers 3 and 8) scatter about 15 ms around their usual spot, the loosest (drummer6) about 31 ms.

![How late the "e" and "a" 16ths sit, by genre](figures/07_genre_e_a.png)

Genre has one clear signature: **how late the in-between 16ths (the "e" and "a" of "1 e & a") sit.** They're close to the grid in Latin, jazz, rock and hip-hop, a little late in funk, and clearly late in pop, soul and New Orleans grooves (15 to 20 ms). That partial lean towards swing is a big part of what makes those grooves feel laid back and "greasy" rather than square.

**Who matters more, the drummer or the genre?** I tried guessing each performance's numbers from the other performances by the same drummer, and separately from the other performances in the same genre. Knowing the drummer gets you much further for push (30% of the differences between performances against 5% for genre), tightness (19% against 5%) and how many ghost notes they play (45% against 12%). For the "e/a" lateness, drummer and genre tell you about equally much (10% and 9%).

One catch: most genres in this dataset were played by only a handful of drummers, so some of what looks like a genre difference is really one player's habit.

---

## What I take away from this

- **Softer means looser** is the real loudness story. Soft notes, especially on snare and kick, wander about one and a half to twice as far as loud ones.
- **Harder only helps up to a point.** Past a moderate, committed level, extra force doesn't tighten anything.
- **Louder means earlier** is real but tiny (under 1 ms per 10 velocity), and it's mostly a personal habit.
- **Ghost notes and flams** are a big, structured part of real drumming: nearly half the snare part, and flams with a consistent 28 ms, half-velocity shape.
- **The 127 ceiling** is hit constantly on backbeats, which hides how hard drummers were actually playing and how much their accents varied.
- **The drummer shapes the feel more than the genre does**, except for how late the in-between 16ths sit.

## Things to keep in mind

- **One electronic kit.** Every performance was played on the same Roland TD-11, to a metronome. An acoustic kit, a different velocity setting or no click could all change the numbers, and the 127 pile is partly down to this kit's settings.
- **Ten drummers, unevenly.** A few drummers played most of the grooves.
- **Short takes.** Most grooves are under a minute, so slow drift over a whole song barely shows up here.
- **Straight 16th grid.** Swing and shuffle grooves don't fit a straight grid, so they're left out of the push and genre-placement numbers. That also leaves out drummer10, whose grooves are all jazz swing.
- **Patterns, not causes.** None of this proves that hitting harder *causes* tighter timing. It shows the two go together.

## Credit and licence

All numbers come from the **Groove MIDI Dataset** by Jon Gillick, Adam Roberts, Jesse Engel, Douglas Eck and David Bamman (Google Magenta), introduced in:

> Jon Gillick, Adam Roberts, Jesse Engel, Douglas Eck and David Bamman. 2019. *Learning to Groove with Inverse Sequence Transformations*. Proceedings of the 36th International Conference on Machine Learning (ICML), PMLR 97.

The dataset is licensed under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) and is available from [magenta.tensorflow.org/datasets/groove](https://magenta.tensorflow.org/datasets/groove). Changes: the statistics, tables and charts here are my own analysis computed from the MIDI files. The dataset itself is not included in this repository.
