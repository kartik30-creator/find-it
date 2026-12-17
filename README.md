\# Where to Look Next



Microscopy Hackathon 3, challenge 1.22 (Find It, Measure It).



A small tool that ranks spots on a sample worth measuring again, using four BSD

detectors, AFM height and Cu/Zn EDS maps. It also tries to estimate height from

BSD and tells you how well that matched AFM.



\## Run



&#x20;   pip install -r requirements.txt

&#x20;   python pipeline.py data/brass

&#x20;   streamlit run app.py



Put the brass files from the challenge dataset in `data/brass/`. The data is not

included here. `python make\_demo.py` makes fake data for a quick try.



\## Results (brass)



AFM covered 63% of the frame. BSD height did \*\*not\*\* agree with AFM on the test half:



| correlation | RMSE | flat-surface RMSE |

|---|---|---|

| 0.07 | 0.0298 | 0.0269 |



So BSD height isn't trusted and isn't used in the ranking. Spots are ranked by

contrast in BSD, AFM slope and EDS.



\## Limits



\- Only tested on brass, not the polymer or wire data.

\- Needs AFM, and assumes the supplied AFM to SEM alignment is right.

\- Label cut-offs were picked by hand.

\- EDS maps are signal strength, not concentration.

\- The ranking hasn't been validated against follow-up measurements.

