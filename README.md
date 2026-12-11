# PyEarthBuffer

<p align="center">
  <img src="https://raw.githubusercontent.com/changliao1025/pyearthbuffer/main/docs/source/_static/logo.png" alt="PyEarthBuffer Logo" width="220">
</p>

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24167618.svg)](https://doi.org/10.5281/zenodo.24167618)
[![License](https://img.shields.io/badge/license-BSD%203--Clause-blue.svg)](https://github.com/changliao1025/pyearthbuffer/blob/main/LICENSE.md)
[![PyPI version](https://badge.fury.io/py/pyearthbuffer.svg)](https://badge.fury.io/py/pyearthbuffer)
[![PyPI Downloads](https://static.pepy.tech/badge/pyearthbuffer)](https://pepy.tech/project/pyearthbuffer)
[![Conda Version](https://img.shields.io/conda/v/conda-forge/pyearthbuffer.svg)](https://anaconda.org/conda-forge/pyearthbuffer)
[![Conda Downloads](https://anaconda.org/conda-forge/pyearthbuffer/badges/downloads.svg)](https://anaconda.org/conda-forge/pyearthbuffer)
[![Documentation](https://readthedocs.org/projects/pyearthbuffer/badge/?version=latest)](https://pyearthbuffer.readthedocs.io)

> Geographic Coordinate System (GCS) geodesic buffer operations in Python.

## Overview

`pyearthbuffer` provides geodesic buffer operations on the WGS84 ellipsoid for both in-memory geometries and batch GIS vector files.

If you find this package useful, please cite it in your work. You can also support development by [buying me a coffee](https://www.buymeacoffee.com/changliao) or sponsoring on [GitHub](https://github.com/sponsors/changliao1025).

**PyEarthSuite Ecosystem:**
PyEarthBuffer is part of the modular **PyEarthSuite** ecosystem, allowing you to install only what you need while using all packages together:

- **[pyearth](https://github.com/changliao1025/pyearth)** - Core GIS operations, spatial toolbox, and system utilities
- **[pyearthviz](https://github.com/changliao1025/pyearthviz)** - 2D visualization utilities
- **[pyearthviz3d](https://github.com/changliao1025/pyearthviz3d)** - 3D visualization with GeoVista
- **[pyearthriver](https://github.com/changliao1025/pyearthriver)** - River network graph algorithms and data structures
- **[pyearthmesh](https://github.com/changliao1025/pyearthmesh)** - Mesh generation and manipulation tools
- **[pyearthbuffer](https://github.com/changliao1025/pyearthbuffer)** (this package) - Spatial buffering utilities
- **[pyearthhelp](https://github.com/changliao1025/pyearthhelp)** - Helper utilities for data access (NWIS, NLDI, GSIM) and HPC operations

## Installation

### Conda / Pip (Recommended)

`pyearthbuffer` depends on several geospatial packages including `gdal`, which are most reliably installed through `conda`:

```bash
conda install -c conda-forge pyearthbuffer
```

### Dependencies

**Required:**
- `gdal`
- `numpy`
- `pyearth`
- `scipy`

### Building from Source

```bash
git clone https://github.com/changliao1025/pyearthbuffer.git
cd pyearthbuffer
pip install -e .
```

## Quick Start

### 1. In-Memory Geometry Buffering

```python
import pyearthbuffer as peb

# Buffer a point (lon, lat) by 1,000 meters
point_wkt = peb.gcsbuffer((-74.006, 40.7128), distance=1000.0)

# Buffer a line corridor to GeoJSON
line_wkt = "LINESTRING (-74.006 40.7128, -73.990 40.7200)"
corridor = peb.gcsbuffer(line_wkt, distance=50.0, output_format="geojson")

# Buffer a polygon
poly_wkt = "POLYGON ((-74.0 40.7, -74.0 40.8, -73.9 40.8, -73.9 40.7, -74.0 40.7))"
poly_buffered = peb.gcsbuffer(poly_wkt, distance=500.0)
```

### 2. Batch File Buffering

```python
import pyearthbuffer as peb

# Buffer an entire vector dataset file
peb.gcsbuffer_file(
    input_file="input_roads.geojson",
    output_file="output_corridors.shp",
    distance=100.0,
    dissolve=True,  # Merge overlapping buffer zones
    preserve_attributes=True,
)
```

## Key Features

- **Object-based vector buffer (`gcsbuffer`):**
  - Geodesic buffers for Points, LineStrings, Polygons, and Multi-geometries on the WGS84 ellipsoid.
  - Accepts WKT strings, GeoJSON mappings, OGR geometries, or coordinate sequences.
  - Formats output as WKT, GeoJSON, or OGR geometry objects.
  - Explicit helpers: `gcsbuffer_point`, `gcsbuffer_line`, `gcsbuffer_polygon`.
- **File-based vector batch buffer (`gcsbuffer_file`):**
  - Batch-processes GIS vector files (Shapefile, GeoJSON, GeoPackage, etc.).
  - Preserves feature attribute tables and schema.
  - Supports dissolve/union (`dissolve=True`) and polygon area filtering (`min_area`).
  - Explicit helpers: `gcsbuffer_point_file`, `gcsbuffer_line_file`, `gcsbuffer_polygon_file`.

## Documentation

Full documentation, API reference, and tutorials are available at [https://pyearthbuffer.readthedocs.io](https://pyearthbuffer.readthedocs.io).

## Citation

If you use `PyEarthBuffer` in your research, please cite:

- Chang Liao. PyEarthBuffer: Geographic Coordinate System (GCS) Buffer Operations in Python. Zenodo. https://doi.org/10.5281/zenodo.24167618

## Acknowledgments

A portion of this research was performed using `Earth System Numerical Simulation Facility` Research Computing at Institute of Atmospheric Physics, Chinese Academy of Sciences.

## License & Disclaimer

Copyright © 2022, Battelle Memorial Institute.
Copyright © 2026, Institute of Atmospheric Physics, Chinese Academy of Sciences (IAP).
Licensed under the **BSD 3-Clause License** — see [LICENSE.md](https://github.com/changliao1025/pyearthbuffer/blob/main/LICENSE.md) for the full terms and conditions. For the 2022 DOE/PNNL-sponsored work, see also [disclaimer.md](https://github.com/changliao1025/pyearthbuffer/blob/main/disclaimer.md).

**Disclaimer:**
THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDERS OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
