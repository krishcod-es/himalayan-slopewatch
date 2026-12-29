# InSAR research notes

## Why investigate InSAR?

Interferometric Synthetic Aperture Radar compares the phase of radar observations acquired at different times. Under suitable conditions, phase differences can be used to estimate changes in the sensor-to-ground distance.

This makes InSAR relevant to studying slow ground deformation over broad areas, including some landslide settings.

## Key limitations to understand

- **Line-of-sight sensitivity:** The measurement is along the radar viewing direction, not automatically the true 3D displacement vector.
- **Temporal decorrelation:** Surface changes between acquisitions can reduce the reliability of phase measurements.
- **Atmospheric delay:** Variations in the atmosphere can mimic or obscure deformation.
- **Topographic effects:** Residual elevation errors can affect interferograms.
- **Layover and shadow:** Steep terrain can be difficult or impossible to observe reliably from a given orbit.
- **Vegetation and snow:** These can reduce coherence or complicate interpretation.
- **Sampling:** Revisit intervals may miss rapid movement.
- **Reference choice:** Results depend on reference areas and processing decisions.

## Sentinel-1

Sentinel-1 provides C-band SAR observations and is a logical dataset to investigate. Actual data availability, acquisition continuity, orbit coverage, and suitability must be checked for the selected study area and dates. Do not assume every location has a complete usable time series.

## First experiment

1. Select a documented case study.
2. Find repeat acquisitions covering the site.
3. Inspect geometry and coverage.
4. Process a small test stack using a documented workflow.
5. Produce quality layers alongside any displacement estimate.
6. Compare with independent evidence.
7. Publish limitations and reproducibility details.

Potential software to evaluate includes ESA SNAP, ISCE, MintPy, and LiCSBAS. Selection should follow the case study and data requirements, not tool popularity.
