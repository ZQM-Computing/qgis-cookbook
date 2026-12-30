# Installation and runtime prerequisites

## Supported installation target

This cookbook's fleet note records QGIS 3.44.15 LTR on Windows nodes. As of 2026-12-29, the official QGIS download page lists QGIS 3.44.16 as the current 3.44 LTR point release. Treat 3.44.15 as a historical fleet observation, not the current installer target. The examples remain design-only and have not been runtime-tested against either point release.

Install the official QGIS 3.44 LTR distribution for your operating system. QGIS bundles the matching Python/PyQGIS runtime and native geospatial dependencies; use that bundled environment rather than attempting to replace PyQGIS with a PyPI package.

## Windows

Use the official [QGIS Windows download](https://qgis.org/download/) page. Choose either:

- **OSGeo4W Network Installer** for managed updates or side-by-side QGIS versions. Select the QGIS LTR package (`qgis-ltr`).
- **Standalone LTR installer** for a single desktop installation.

The regular standalone installer may omit optional projection grids. If a coordinate transformation requires a missing grid, install the appropriate official grid package rather than silently accepting a lower-accuracy fallback. Record whether the full-grids package is installed.

After installation, launch QGIS Desktop and open **Plugins → Python Console**.

## macOS

Use the official [QGIS macOS LTR installer](https://qgis.org/download/). Open the downloaded signed/notarized DMG and move QGIS to Applications. Launch QGIS and open **Plugins → Python Console**. The official installer supports Intel and Apple silicon; record the architecture and QGIS point release.

## Linux

Use the official [QGIS Linux installation instructions](https://qgis.org/download/) for the exact distribution and release. QGIS publishes distribution-specific packages and repositories; do not substitute a generic `apt install qgis` command or mix QGIS packages from incompatible repositories. Select the 3.44 LTR package where the distribution is supported and record the package source, QGIS version, Python version, GDAL, GEOS, and PROJ versions.

## Verify PyQGIS and Processing

Run this in the QGIS Python Console:

```python
from qgis.core import Qgis, QgsApplication
print("QGIS:", Qgis.QGIS_VERSION)
print("QGIS version integer:", Qgis.QGIS_VERSION_INT)
print("Prefix:", QgsApplication.prefixPath())
```

For patterns using Processing, confirm the Processing plugin/provider is installed and enabled in **Plugins → Manage and Install Plugins**. Then run:

```python
import processing
print("Processing module:", processing.__file__)
```

Do not install `qgis` from PyPI as a replacement for the QGIS application's bundled PyQGIS bindings. Standalone Python scripts require the QGIS-specific environment, library paths, plugin paths, and Qt runtime for that platform; the cookbook does not yet provide a validated cross-platform launcher for that setup.

## Data and plugin prerequisites

- Start with synthetic sample data and a disposable QGIS profile/project.
- Install only the Processing provider and plugins required by a specific pattern.
- Record plugin name, exact version, source repository, and license. Do not install arbitrary plugin archives.
- Projection grids are optional files but can be required for particular CRS transformations; verify grid availability before accepting transformation results.

## Validation status

All four patterns are design-only. CI checks Python syntax, synthetic fixture structure, and documentation contracts; it does not launch QGIS or validate PyQGIS imports, Processing execution, plugin behavior, layout exports, or generated GIS artifacts.

**Status: platform-specific vendor installation routes and in-application PyQGIS/Processing checks documented; no independent installation or runtime validation performed.**
