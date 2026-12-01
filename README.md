# Drum Hit Analysis

A side project I did out of curiosity. The question: **when drummers hit harder, do they also play tighter?** And while we're at it, do louder hits land earlier?

To find out, I went through 491 real drum performances by 10 drummers from the [Groove MIDI Dataset](https://magenta.tensorflow.org/datasets/groove), about 420,000 hits in total.

![Harder hits are tighter, and the change is all at the soft end](figures/02_harder_tighter.png)

## The short version

- **Harder does mean tighter, up to a point.** Soft snare hits stray about 31 ms from the drummer's usual timing, loud ones about 17 ms. Past a certain level, hitting harder stops helping.
- **Louder is only slightly earlier.** It works out to about 0.8 ms for every 10 steps of velocity (how hard a hit is, from 1 to 127), and much of it comes from one drummer.
- **Ghost notes are everywhere.** 47% of snare hits are the quiet kind.
- **127 is a real ceiling.** 57% of snare backbeats are recorded at the maximum, so many were probably hit even harder than that.

Along the way I also looked at flams, and at how drummers and genres differ.

## Where to look

| File | What it is |
|---|---|
| [Drum_Hit_Analysis.pdf](Drum_Hit_Analysis.pdf) | The full report, laid out for reading |
| [Drum_Hit_Analysis.md](Drum_Hit_Analysis.md) | The same report, readable right here on GitHub |
| [Drum_Hit_Analysis.ipynb](Drum_Hit_Analysis.ipynb) | The notebook with the code behind the numbers and charts |
| [figures/](figures) | The charts the notebook produces |

You don't need to read any code to follow the report.

## Running it yourself

1. Download the MIDI-only version of the dataset (`groove-v1.0.0-midionly.zip`) from the [dataset page](https://magenta.tensorflow.org/datasets/groove).
2. Unzip it so that the file `Data/groove/info.csv` exists in this folder.
3. Install the packages and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook Drum_Hit_Analysis.ipynb
```

## Data credit and licence

This project uses the Groove MIDI Dataset by Jon Gillick, Adam Roberts, Jesse Engel, Douglas Eck and David Bamman, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was introduced in this paper:

> Jon Gillick, Adam Roberts, Jesse Engel, Douglas Eck and David Bamman. 2019. *Learning to Groove with Inverse Sequence Transformations*. Proceedings of the 36th International Conference on Machine Learning (ICML), PMLR 97.

The dataset itself isn't included in this repository. The statistics, tables and charts here are my own analysis computed from it.
