# SIMS Pro

Android SIMS (Secondary Ion Mass Spectrometry) semiconductor analysis workbench.

## Current prototype
- Wafer / substrate / thin-film and interface analysis workspace
- H–U element index and common isotope mass-number reference panel
- Depth-profile visualization and CSV/TXT import
- Basic background subtraction and moving-average smoothing
- RSF parameter entry and sputter-rate metadata
- Contamination screening worksheet and failure-analysis checklists
- CSV export and printable report
- Offline-first Android WebView shell

## Build
GitHub Actions builds a debug APK on pushes to `main` and manual workflow dispatch. Download the `SIMS-Pro-debug-apk` artifact from the Actions run.

## Data and validation limits
The built-in curve is synthetic demonstration data. This prototype does not control a SIMS instrument, acquire detector signals, certify ppb detection limits, guarantee sub-nanometer depth resolution, or replace instrument-specific calibration. Quantitative concentration results require validated relative sensitivity factors (RSFs), matrix-matched standards, sputter-rate/depth calibration, interference assessment, detection-limit validation, and uncertainty evaluation. Imported CSV values are plotted as supplied; units and column meaning must be verified by the analyst.

## Suggested CSV
`depth_nm,intensity` followed by numeric rows, for example `0,1200`.
