
# Computational Analysis of Brayton Cycles

ME 401 – Heat Transfer  
Boise State University  
Fall 2026

## Project Overview

This project uses MATLAB to compare three Brayton
cycle configurations:

- Ideal Brayton cycle
- Non-ideal Brayton cycle
- Regenerative Brayton cycle

The objective is to investigate the effects of component
irreversibilities and thermal energy recovery on
thermodynamic performance.

## How to Run

1. Download `Brayton_Cycle_Analysis.m`.
2. Upload the file to MATLAB Online or open it in MATLAB.
3. Open the script and click Run.
4. Review the numerical output and generated figures.

No additional toolboxes are required by the model.

## Results

| Metric | Ideal | Non-Ideal | Regenerative |
|---|---:|---:|---:|
| Thermal efficiency (%) | 44.80 | 32.78 | 39.98 |
| Net work (kJ/kg) | 305.25 | 209.75 | 209.75 |
| Heat input (kJ/kg) | 681.42 | 639.95 | 524.65 |
| Recovered heat (kJ/kg) | 0 | 0 | 115.31 |

## Key Findings

- Component irreversibilities reduced thermal efficiency
  by 12.02 percentage points.
- Regeneration increased thermal efficiency by
  7.20 percentage points.
- Regeneration reduced external heat input by 18.02%.
- All three cycles satisfied the first-law energy balance.

## Model Limitations

The model assumes steady-state operation, constant
air properties, and negligible pressure losses.
Operating parameters are representative assumptions,
not actual aircraft engine specifications.

## AI Disclosure

ChatGPT assisted with project planning, MATLAB code
development, troubleshooting, visualization, results
interpretation, and report preparation.
