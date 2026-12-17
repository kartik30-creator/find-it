# Where to look next

**Problem.** Bright contrast in SEM can be chemistry or surface shape, and slow
measurements (AFM, EDS) can't be done everywhere.

**Data.** FusionScope packages: Cu-Zn brass, PS/LDPE polymer, Nb3Sn wire.

**Method.** AFM is shifted onto the BSD image. The differences between opposite
BSD quadrants are fitted to AFM slope on the left half, then integrated into a
height map and tested on the right half. BSD, slope and EDS are clustered to find
features. Each is labelled composition, shape, both or unsure, and ranked by
contrast strength and disagreement with AFM.

**Results.** (fill from your runs, add 2-3 screenshots)

| Sample | Correlation | RMSE | Flat-guess RMSE | Top spot |
|---|---|---|---|---|
| Brass | | | | |
| Polymer | | | | |
| Wire | | | | |

**Limits.** Needs AFM for calibration, assumes matching fields of view, hand-picked
label thresholds, scores are a ranking and not a probability.

**Next.** Handle nested scans, and test whether a fit from one sample works on another.
