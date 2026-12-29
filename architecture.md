# Initial system architecture

The architecture is intentionally provisional. The first deliverable should be a reproducible research pipeline, not a complex public-facing warning platform.

## Proposed components

1. **Data discovery:** locate and record satellite acquisitions and contextual datasets.
2. **Preprocessing:** prepare SAR / optical observations using selected specialist tools.
3. **Analysis:** run deformation or change-detection experiments.
4. **Quality assessment:** produce masks, metadata, and uncertainty indicators.
5. **Storage:** keep source metadata, processing configuration, and derived outputs traceable.
6. **Visualisation:** display study boundaries, acquisition dates, quality layers, and experimental results.
7. **Documentation:** preserve methods, versions, limitations, and validation evidence.

## Possible technology choices

- Python for orchestration and analysis.
- GDAL / Rasterio / GeoPandas for geospatial data handling.
- Specialist InSAR software such as SNAP, ISCE, MintPy, or LiCSBAS where appropriate.
- A web map framework only after the data pipeline is understood.

No framework is mandatory at this stage. Avoid committing to a stack before the pilot data and processing method are selected.
