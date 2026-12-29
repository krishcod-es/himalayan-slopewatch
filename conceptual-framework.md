# Conceptual framework

## Inspiration from Structural Health Monitoring

Structural Health Monitoring (SHM) commonly involves repeated measurement, feature extraction, change detection, diagnosis, and assessment of uncertainty in engineered assets. Examples include bridges, buildings, and mechanical systems.

The project explores an analogy with natural slopes:

| SHM concept | Possible slope-monitoring analogue | Caution |
|---|---|---|
| Repeated measurement | Repeat satellite acquisitions | Sampling is intermittent and geometry-dependent |
| Displacement / deformation | Surface motion or terrain change | Satellite measures only components observable by its geometry and method |
| Baseline condition | Reference observation period | A baseline may already include active movement |
| Anomaly detection | Unusual spatial or temporal change | An anomaly is not automatically hazardous |
| Condition assessment | Evidence-informed slope interpretation | Requires geological context and independent validation |

## What makes natural slopes different?

Natural slopes are heterogeneous, fractured, weathered, hydrologically influenced, and affected by changing vegetation, snow, erosion, and human activity. Their behaviour cannot be reduced to the condition of a bolt or a machine component.

A measured displacement signal may have multiple explanations. A lack of a detected signal does not prove stability.

## Proposed evidence chain

1. A sensor records repeat observations.
2. A processing method estimates a change or displacement signal.
3. Quality checks assess whether the signal is credible.
4. Geological and environmental context is considered.
5. Independent observations are used for validation where possible.
6. Conclusions are stated with uncertainty and scope.

The project must not skip steps 3–5.
