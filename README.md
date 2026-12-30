# QGIS Cookbook

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **QGIS cookbook** — PyQGIS automation, processing scripts, and plugin patterns. The fleet's recorded QGIS version is 3.44.15 LTR on Windows nodes; the current upstream LTR point release must be checked before installation. This cookbook covers PyQGIS automation and processing; it complements qgis-resources, which covers QGIS resources, rather than duplicating it. It is intended for GIS developers who automate QGIS with Python. Validate each pattern against your own data, software versions, and operating environment before adopting it.

GIS developers who automate QGIS with Python.

## Status

**Status:** Active, public — four patterns are drafted at evidence gate 1 (design-only); none is runtime-validated. CI checks Python syntax, synthetic fixture structure, and documentation contracts only. It does not execute QGIS or certify the examples.

**What this repository is:** QGIS patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- QGIS 3.44 LTR (current point release; see installation guide)
- Python console and PyQGIS bundled with the selected QGIS build
- A sample project and layers

## Quickstart

No runnable quickstart is claimed yet: all four patterns are design-only and none is runtime-validated.

## Examples / Patterns

### Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-pyqgis-basics](examples/01-pyqgis-basics/README.md) | Written — design-only, gate 1 target | Loading layers, running processing algorithms, and writing outputs from Python |
| 02 | [02-processing-scripts](examples/02-processing-scripts/README.md) | Written — design-only, gate 1 target | Writing processing scripts with parameters and outputs |
| 03 | [03-map-automation](examples/03-map-automation/README.md) | Written — design-only, gate 1 target | Automating map exports and layouts |
| 04 | [04-plugin-pattern](examples/04-plugin-pattern/README.md) | Written — design-only, gate 1 target | Structuring a minimal plugin from a working script |
### Repository layout

```text
qgis-cookbook/
├── examples/
│   ├── 01-pyqgis-basics/
│   ├── 02-processing-scripts/
│   ├── 03-map-automation/
│   └── 04-plugin-pattern/
├── README.md
└── LICENSE
```

## Validation

CI checks Python syntax, synthetic fixture structure, and documentation contracts only. It does not execute QGIS or certify the examples. No QGIS runtime validation is claimed.

## Coordinate reference systems and spatial semantics

This README does not establish one repository-wide CRS/SRID, axis order, or unit convention. Each spatial example must document its input/output CRS, units, axis order, and transformation behavior before use.

## Data provenance and licensing

The README identifies synthetic fixture structure in CI but does not identify a real external dataset or a source-data license. Review input-data terms separately from the MIT code license before reuse.

## Performance and operational limits

No representative performance benchmark, capacity guarantee, or production workload limit is established by this README. Validate memory, storage, network, and dataset-scale requirements in the target environment.

## Security

Do not commit credentials, private datasets, tokens, or sensitive operational configuration. Review authentication, network exposure, and least-privilege settings before using any live-tool or service-backed pattern. This README does not certify production security.

## Relationships

- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — GeoDataFrame patterns: joins, overlays, and spatial analysis
- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR conversion, reprojection, and raster/vector utilities
- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — Spatial indexing, joins & KNN, SRID management, vector tiles

Related cookbook links are documentation references unless a specific pattern documents and validates a build dependency, runtime dependency, data flow, or deployment relationship.

## Maintenance

- Complete gate-1 reproducibility for all four patterns: confirm paths, run instructions, synthetic fixtures, expected outputs, and failure behavior.
- Verify the plugin metadata and Processing Toolbox steps against the installed QGIS 3.44.15 LTR build.
- Promote patterns to gate 3 only after a recorded QGIS runtime run with output artifacts and independent feature-count / visual checks.

Maintained independently by ZQM Computing. Fleet and version statements are dated observations; verify current versions and runtime state before adopting a pattern.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the example, fixture, validation, and evidence requirements. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE).
