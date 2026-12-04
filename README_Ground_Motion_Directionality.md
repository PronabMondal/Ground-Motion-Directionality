# Development of Ground Motion Directionality Relationships Using RotD50 and RotD100

**B.Tech Project \| Indian Institute of Technology Jodhpur**\
**Department:** Civil and Infrastructure Engineering\
**Project Supervisor:** Dr. Falak Vats\
**Project Period:** May 2026

## Overview

This project investigates the directional characteristics of earthquake
ground motions by comparing orientation-independent **RotD50** and
**RotD100** response spectra for near-fault and far-fault records. The
study evaluates how source-to-site distance and ground-motion
directionality influence seismic demand.

A total of **40 strong-motion records** from the **NGA-West2 database**
were analyzed: - 20 near-fault records (fault distance less than 10
km) - 20 far-fault records (fault distance between 80 km and 100 km)

## Objectives

-   Compute elastic response spectra for earthquake ground-motion
    records.
-   Develop RotD50 and RotD100 spectra through rotational analysis of
    the two horizontal components.
-   Quantify directional amplification using the RotD100/RotD50 ratio.
-   Compare near-fault and far-fault ground-motion characteristics.
-   Evaluate record-to-record variability using ensemble statistics.

## Methodology

### 1. Ground-motion data

Each selected earthquake record contains two perpendicular horizontal
acceleration components. Records were grouped into near-fault and
far-fault datasets based on their source-to-site distance.

### 2. Elastic response-spectrum calculation

Elastic response spectra were computed using a **Single Degree of
Freedom (SDOF) oscillator model** with **5% damping**. The analysis
covered natural periods from **0.01 s to 10 s**.

### 3. Rotational analysis

The two horizontal components were mathematically rotated over
orientations from 0° to 180°. For each orientation and vibration period,
the spectral acceleration was calculated.

-   **RotD100:** Maximum spectral acceleration across all orientations
    at each period.
-   **RotD50:** Median spectral acceleration across all orientations at
    each period.

### 4. Directionality and statistical analysis

The directional amplification measure was calculated as:

\[ `\text{Directionality Ratio}`{=tex}(T) =
`\frac{\text{RotD100}(T)}{\text{RotD50}(T)}`{=tex} \]

Ensemble mean, ensemble median, and standard deviation were evaluated to
compare the two record groups and characterize variability.

## Key Findings

  Metric                                   Near-fault records   Far-fault records
  -------------------------------------- -------------------- -------------------
  Number of records                                        20                  20
  Overall average RotD100/RotD50 ratio                 1.2367              1.2091
  Ratio at T = 0.3 s                                   1.2316              1.1532
  Ratio at T = 1.0 s                                   1.2773              1.2439

-   Near-fault records showed stronger directional amplification and
    greater record-to-record variability.
-   The near-fault ensemble directionality ratio increased with
    vibration period in the analyzed range.
-   The far-fault ratio showed a dip at intermediate periods and
    increased again at longer periods.
-   The findings indicate that a single constant directionality factor
    may not represent all seismic scenarios equally well.

## Tools and Concepts

**Tools:** Python-based computational procedures and graphical
analysis.\
**Engineering concepts:** Earthquake ground motions, response spectrum
analysis, SDOF systems, RotD50, RotD100, seismic directionality,
near-fault and far-fault effects, ensemble statistics, and standard
deviation analysis.

## Project Contributions

-   Reviewed literature on orientation-independent ground-motion
    measures and seismic directionality.
-   Collected and categorized earthquake records from the NGA-West2
    database.
-   Developed Python-based procedures for response-spectrum computation
    and rotational analysis.
-   Computed RotD50 and RotD100 response spectra and evaluated
    directionality ratios.
-   Performed ensemble mean, median, and standard deviation analysis.
-   Generated plots, interpreted engineering implications, and prepared
    the project report.

## Repository Structure

A suggested structure for publishing the project is:

``` text
ground-motion-directionality/
├── README.md
├── report/
│   └── BTP_Report.pdf
├── data/
│   └── README.md
├── src/
│   └── README.md
└── figures/
    └── README.md
```

Add only files you are permitted to share. Check the NGA-West2 database
terms before uploading earthquake records; where redistribution is not
permitted, provide instructions for obtaining the data instead of
committing the raw records.

## References

1.  Boore, D. M., Watson-Lamprey, J., & Abrahamson, N. A. (2006).
    *Orientation-independent measures of ground motion*. Bulletin of the
    Seismological Society of America, 96(4A), 1502--1511.
2.  Boore, D. M. (2010). *Orientation-independent, non-geometric-mean
    measures of seismic intensity from two horizontal components of
    motion*. Bulletin of the Seismological Society of America, 100(4),
    1830--1835.
3.  Baker, J. W., & Cornell, C. A. (2006). *Spectral shape, epsilon and
    record selection*. Earthquake Engineering and Structural Dynamics,
    35(9), 1077--1095.
4.  Bozorgnia, Y., Campbell, K. W., & Niazi, M. (2014). *NGA-West2
    Ground Motion Prediction Equations*. Earthquake Spectra, 30(3),
    973--987.
5.  Pacific Earthquake Engineering Research Center (PEER). *NGA-West2
    Ground Motion Database*.

------------------------------------------------------------------------

**Note:** This README describes the work documented in the project
report. Add the actual source code, figures, and any shareable data
files to the repository before presenting it as a fully reproducible
code repository.
