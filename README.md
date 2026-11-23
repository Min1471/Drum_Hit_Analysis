# Drum Hit Analysis

A personal side project: **when drummers hit harder, do they also play tighter? And do louder hits land earlier?** I went through every groove in the [Groove MIDI Dataset](https://magenta.tensorflow.org/datasets/groove) (491 performances by 10 drummers, about 420,000 hits) to find out, and looked at ghost notes, flams, the velocity 127 ceiling, and how drummers and genres differ along the way.

- **Read the findings:** [`Hit_Harder_Play_Tighter.md`](Hit_Harder_Play_Tighter.md), plain language, no code.
- **See the working:** [`Drum_Hit_Analysis.ipynb`](Drum_Hit_Analysis.ipynb), every number and chart computed from the raw MIDI files.

## Run it yourself

1. Download the MIDI-only version of the Groove MIDI Dataset (`groove-v1.0.0-midionly.zip`) from [magenta.tensorflow.org/datasets/groove](https://magenta.tensorflow.org/datasets/groove) and unzip it so that `Data/groove/info.csv` exists.
2. Install the Python packages: `pip install -r requirements.txt`
3. Open and run the notebook: `jupyter notebook Drum_Hit_Analysis.ipynb`

## Data credit and licence

The Groove MIDI Dataset is by Jon Gillick, Adam Roberts, Jesse Engel, Douglas Eck and David Bamman, and is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was introduced in:

> Jon Gillick, Adam Roberts, Jesse Engel, Douglas Eck and David Bamman. 2019. *Learning to Groove with Inverse Sequence Transformations*. Proceedings of the 36th International Conference on Machine Learning (ICML), PMLR 97.

The dataset is not included in this repository. The statistics, tables and charts here are my own analysis of it.
