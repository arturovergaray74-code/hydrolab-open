# HydroLab Open

An early-stage, bilingual educational hydrology toolkit. Open `index.html` in a browser; no dependencies or server required. Deploy via GitHub Pages from the repository root.

## Modules
- Depth–duration power law: h = a t^n, t in hours, h in mm, a calibrated for hours; mean intensity h/t. CSV export covers 1–24 hours.
- Rational method: Q = C i A / 3.6 (m³/s), i in mm/h, A in km². Assumes uniform rainfall and a suitable small catchment; intensity should correspond to concentration time and selected return period.
- Runoff volume: V = 1000 C P A (m³), P in mm, A in km². Constant runoff coefficient approximation.

Example checks: a=40, n=0.35, t=2 gives h≈50.982 mm; C=0.5, i=50, A=2 gives Q≈13.889 m³/s; C=0.4, P=30, A=2 gives V=24000 m³.

Educational only. Not validated for professional engineering design. Parameters must be calibrated locally. No user or adoption metrics are claimed.

## Roadmap
Hydrograph simulation, rainfall time series import, automated tests, and further documentation.

## License
MIT.
