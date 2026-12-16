# Pressure–flow anomalies in pre-excavation grouting records

Code and example data for the paper:

> Shrestha, A., Strømsvik, H., Haugsand, M.H., Holmøy, K.H. Grouting behaviour under stepwise pressure–volume stop criteria: pressure–flow anomalies, grout take and GIN limits at the Fornebu Metro Line, Oslo.
> Manuscript submitted for publication.

The code detects pressure–flow anomalies (Patterns I, II and III) and sustained high grout acceptance in grouting
records, and classifies each borehole by grouting outcome (no grout take, refusal reached, maximum volume reached).
All thresholds and time windows are listed in Table S1 of the Supplementary Material.

## Files

| File / folder | Content |
|---|---|
| `grout_anomalies.ipynb` | Detection for one grouting report (one grouting round) |
| `sensitivity.ipynb` | Runs the detection on all reports with different thresholds (sensitivity analysis) |
| `Microcement/` | Five example grouting reports, microcement |
| `Colloidal_silica/` | Five example grouting reports, colloidal silica |

## How to run

Install Python 3.9 or later with numpy, pandas, scipy, matplotlib and Jupyter:

```
pip install numpy pandas scipy matplotlib jupyter
```

1. **One report:** open `grout_anomalies.ipynb` and run all cells. It runs on `Microcement/7112_R1.txt` by default;
   to use another report, change `INPUT_FILE` in the first code cell, for example to `r"Microcement/<report>.txt"`.
2. **Sensitivity analysis:** open `sensitivity.ipynb` and run all cells. It needs `grout_anomalies.ipynb` in the same
   folder and reads every report in `Microcement/` and `Colloidal_silica/`.

Results are written to `results/` and `results_sensitivity/`.

## Input format

One comma-separated text file per grouting round. Lines starting with `#` are metadata, for example
`# Material_report: Microcement` and `# Average_hole_length_m: 21`.

| Column | Unit | Description |
|---|---|---|
| `Hole_ID` | – | Borehole identifier |
| `t_s` | s | Time since the start of the borehole |
| `P_bar` | bar | Grouting pressure |
| `Q_L_min` | L/min | Grout flow |
| `V_L` | L | Cumulative grout take of the borehole |
| `L_m` (optional) | m | Borehole length |

The detection thresholds are set in `PAR` and the stop criteria in `RULES` in `grout_anomalies.ipynb`.

## Data

The grouting records belong to Fornebubanen (Oslo kommune). Only a few reports are included here as examples: five
grouting rounds with microcement and five with colloidal silica, reduced to the columns used by the code. The full
dataset used in the paper can be made available on request, subject to permission from Fornebubanen.

`grout_anomalies.ipynb` run on `Microcement/7112_R1.txt` gives the same results for this report as in the paper. The
sensitivity analysis on the example reports shows how the method works, but its numbers differ from the paper, which
used all reports.

## Licence

MIT, see `LICENSE`.
