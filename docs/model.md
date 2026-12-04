# FlamMap / MTT: model and integration guide

FlamMap maps potential fire behaviour; its Minimum Travel Time (MTT) module computes two-dimensional fire growth through the fastest travel pathways. This repository focuses on MTT growth, rather than treating every FlamMap map as a simulated perimeter.

## Formulation and scientific context

MTT searches for minimum cumulative spread times across a landscape. Official help distinguishes its constant weather and fuel moisture from the time-varying environment used by FARSITE.

The 2002 minimum-travel-time paper describes the growth algorithm; the 2006 FlamMap overview places it within a broader mapping and treatment-planning system. Keep algorithm, application and stochastic ensemble products distinct.

## Inputs and outputs

**Inputs.** Landscape fuel, canopy and terrain layers; fixed wind and fuel moisture; ignition; calculation resolution, maximum simulation time and spotting settings.

**Outputs.** Arrival-time fields, travel paths and fire-behaviour attributes; ensembles may produce burn probability. A probability surface is not a single-run burned perimeter.

## Scope and limitations

The constant environment is a substantive scenario constraint. Comparisons with changing-weather engines need a matched constant-forcing experiment. Node spacing and spotting settings affect travel paths and derived boundaries.

Published evaluation belongs to the scenario, implementation and observations tested.
The synthetic square example in this repository checks interchange mechanics; it is
not a FlamMap / MTT simulation or a measure of predictive accuracy.

## Obtain and verify the engine

Install a pinned FlamMap release from the official distribution and use the corresponding help. Configure an MTT run explicitly and retain its full inputs; verify arrival-time units and export settings on a small landscape.

**Access and rights.** Review the distribution terms for the exact FlamMap build and dependencies before packaging an executable. Landscape and weather data require separate provenance and permissions.

These are upstream setup requirements, not an automated installation supplied here.
Keep the simulator separate from the shared Python contract package. The baseline
container currently runs contract tools only.

## Burnament adapter boundary

Use `flammap-mtt` as the `model_id` in a genuine FlamMap / MTT run manifest. Keep
`model_id: synthetic` in the shared example so that a fixture cannot be mistaken for
model evidence. Record the engine version/commit, executable checksum, complete
configuration, hardware, runtime and input provenance for real runs.

1. Prepare the native inputs described above; retain source, access method, format,
   license, required citations, units and checksums. No model data is downloaded by
   this documentation update.
2. Run a documented upstream reference case and preserve its logs before adapting
   a tournament scenario. Record numerical resolution and any configuration changes.
3. Convert the native output to cumulative burned-area polygons at the requested
   elapsed seconds. Declare CRS, no-data handling, threshold, holes and boundary
   clipping. Never substitute an intensity or probability map for burned area.
4. Validate the resulting manifest and polygons with the [shared contract](contract.md),
   then return a provenance-preserving bundle through [coordination](coordination.md).

**Current implementation:** shared validation, polygon normalization and request/return
handling exist. Native FlamMap / MTT execution and an end-to-end FlamMap / MTT adapter have not
been implemented or scientifically validated here.

The template also carried an [ELMFIRE historical importer](elmfire-import.md).
It is retained as inherited tooling and is not a native adapter for this model.

## Authoritative starting points

- [Official MTT help](https://owfflammaphelp62.firenet.gov/Runs/Minimum_Travel_Time_Tab.htm)
- [FlamMap capabilities paper](https://research.fs.usda.gov/treesearch/download/25948.pdf)

[References and citing literature](literature.md) record the seed publications and
the scope of the citation search. Sources reviewed on 2026-12-04.
