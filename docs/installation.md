# Installation and runtime prerequisites

All four patterns are design-only. The README identifies QGIS 3.44.15 LTR, Python console, and PyQGIS; CI checks syntax and fixtures but does not launch QGIS.

Install the matching QGIS runtime from the official [QGIS download page](https://qgis.org/download/). Select the documented 3.44.15 LTR build only if it remains available and supported for the OS; otherwise record the actual supported LTR as a compatibility change. Keep PyQGIS, Python, GDAL, GEOS, and PROJ from that same QGIS distribution. Do not install a separate PyPI package named `qgis` as a replacement for bundled bindings.

Verify in the QGIS Python Console:

```python
from qgis.core import Qgis
print(Qgis.QGIS_VERSION)
```

For Processing examples, confirm the Processing provider is available and initialize it using the supported QGIS environment for that platform. The repository has no clean-checkout install command or runtime-tested pattern. Use synthetic data and disposable outputs only.

**Status: QGIS installation prerequisites documented; cookbook patterns remain design-only and unvalidated.**
