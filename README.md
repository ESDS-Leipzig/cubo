<p align="center">
  <a href="https://github.com/davemlz/cubo"><img src="https://github.com/davemlz/cubo/raw/main/docs/_static/logo.png" alt="cubo"></a>
</p>
<p align="center">
    <em>On-Demand Earth System Data Cubes (ESDCs) in Python</em>
</p>
<p align="center">
<a href='https://pypi.python.org/pypi/cubo'>
    <img src='https://img.shields.io/pypi/v/cubo.svg' alt='PyPI' />
</a>
<a href='https://anaconda.org/conda-forge/cubo'>
    <img src='https://img.shields.io/conda/vn/conda-forge/cubo.svg' alt='conda-forge' />
</a>
<a href='https://cubo.readthedocs.io/en/latest/?badge=latest'>
    <img src='https://readthedocs.org/projects/cubo/badge/?version=latest' alt='Documentation Status' />
</a>
<a href='https://arxiv.org/abs/2404.13105'>
    <img src='https://img.shields.io/badge/arXiv-2404.13105-b31b1b.svg' alt='Documentation Status' />
</a>
<a href='https://doi.org/10.1109/IGARSS53475.2024.10640742'>
    <img src='https://img.shields.io/badge/Paper-10.1109/IGARSS53475.2024.10640742-brightgreen.svg' alt='Documentation Status' />
</a>
<a href="https://github.com/davemlz/cubo/actions/workflows/tests.yml" target="_blank">
    <img src="https://github.com/davemlz/cubo/actions/workflows/tests.yml/badge.svg" alt="Tests">
</a>
<a href="https://opensource.org/licenses/MIT" target="_blank">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License">
</a>
<a href="https://github.com/sponsors/davemlz" target="_blank">
    <img src="https://img.shields.io/badge/GitHub%20Sponsors-Donate-ff69b4.svg" alt="GitHub Sponsors">
</a>
<a href="https://www.buymeacoffee.com/davemlz" target="_blank">
    <img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-Donate-ff69b4.svg" alt="Buy me a coffee">
</a>
<a href="https://ko-fi.com/davemlz" target="_blank">
    <img src="https://img.shields.io/badge/kofi-Donate-ff69b4.svg" alt="Ko-fi">
</a>
<a href="https://twitter.com/dmlmont" target="_blank">
    <img src="https://img.shields.io/twitter/follow/dmlmont?style=social" alt="Twitter">
</a>
<a href="https://github.com/psf/black" target="_blank">
    <img src="https://img.shields.io/badge/code%20style-black-000000.svg" alt="Black">
</a>
<a href="https://pycqa.github.io/isort/" target="_blank">
    <img src="https://img.shields.io/badge/%20imports-isort-%231674b1?style=flat&labelColor=ef8336" alt="isort">
</a>
</p>

---

**GitHub**: [https://github.com/davemlz/cubo](https://github.com/davemlz/cubo)

**Documentation**: [https://cubo.readthedocs.io/](https://cubo.readthedocs.io/)

**PyPI**: [https://pypi.org/project/cubo/](https://pypi.org/project/cubo/)

**Conda-forge**: [https://anaconda.org/conda-forge/cubo](https://anaconda.org/conda-forge/cubo)

**Tutorials**: [https://cubo.readthedocs.io/en/latest/tutorials.html](https://cubo.readthedocs.io/en/latest/tutorials.html)

**Paper**: [https://doi.org/10.1109/IGARSS53475.2024.10640742](https://doi.org/10.1109/IGARSS53475.2024.10640742)

---

## News

> [!IMPORTANT]  
> :star: **Pinned (2026-02-12)**: Our `cubo` paper is out in IEEE! Check it here: **[Montero, D., Aybar, C., Ji, C., Kraemer, G., Sochting, M., Teber, K., & Mahecha, M.D. (2024). On-Demand Earth System Data Cubes.](https://doi.org/10.1109/IGARSS53475.2024.10640742)**

## Overview

[SpatioTemporal Asset Catalogs (STAC)](https://stacspec.org/) provide a standardized format that describes
geospatial information. Multiple platforms are using this standard to provide clients several datasets.
Nice platforms such as [Planetary Computer](https://planetarycomputer.microsoft.com/) use this standard.
Additionally, [Google Earth Engine (GEE)](https://developers.google.com/earth-engine/datasets/) 
also provides a gigantic catalogue that users can harness for different tasks in Python.

`cubo` is a Python package that provides users of STAC and GEE an easy way to create On-Demand Earth System Data Cubes (ESDCs). This is perfectly suitable for Deep Learning (DL) tasks. You can easily create a lot of ESDCs by just knowing a pair of coordinates and the edge size of the cube in pixels!

Check the simple usage of `cubo` with STAC here:

```python
import cubo
import xarray as xr

da = cubo.create(
    lat=4.31, # Central latitude of the cube
    lon=-76.2, # Central longitude of the cube
    collection="sentinel-2-l2a", # Name of the STAC collection
    bands=["B02","B03","B04"], # Bands to retrieve
    start_date="2021-06-01", # Start date of the cube
    end_date="2021-06-10", # End date of the cube (included)
    edge_size=64, # Edge size of the cube (px)
    resolution=10, # Pixel size of the cube (m)
)
```

![Cubo Description](https://github.com/davemlz/cubo/raw/main/docs/_static/cubo_desc.png)

This chunk of code just created an `xr.DataArray` object given a pair of coordinates, the edge size of the cube (in pixels), and additional information to get the data from STAC (Planetary Computer by default, but you can use another provider!). Note that you can also use the resolution you want (in meters) and the bands that you require.

Now check the simple usage of `cubo` with GEE here:

```python
import cubo
import xarray as xr

da = cubo.create(
    lat=51.079225, # Central latitude of the cube
    lon=10.452173, # Central longitude of the cube
    collection="COPERNICUS/S2_SR_HARMONIZED", # Id of the GEE collection
    bands=["B2","B3","B4"], # Bands to retrieve
    start_date="2016-06-01", # Start date of the cube
    end_date="2017-07-01", # End date of the cube (included)
    edge_size=128, # Edge size of the cube (px)
    resolution=10, # Pixel size of the cube (m)
    gee=True # Use GEE instead of STAC
)
```

This chunk of code is very similar to the STAC-based cubo code. Note that the `collection`
is now the ID of the GEE collection to use, and note that the `gee` argument must be set to
`True` (or `stac="ee"`).

And you can even combine multiple collections from STAC and GEE in one cube:

```python
import cubo

dt = cubo.create(
    lat=51.3397, # Central latitude of the cube
    lon=12.3731, # Central longitude of the cube
    collection=["sentinel-2-l2a", "COPERNICUS/S2_CLOUD_PROBABILITY"], # Collections to use
    bands={"sentinel-2-l2a": ["B02", "B03", "B04"], "COPERNICUS/S2_CLOUD_PROBABILITY": "probability"}, # Bands of each collection
    stac={
        "https://planetarycomputer.microsoft.com/api/stac/v1": "sentinel-2-l2a", # STAC collections
        "ee": "COPERNICUS/S2_CLOUD_PROBABILITY", # GEE collections
    },
    start_date="2022-06-14", # Start date of the cube
    end_date="2022-06-17", # End date of the cube (included)
    edge_size=128, # Edge size of the cube (px)
    resolution=10, # Pixel size of the cube (m)
    datatree=True, # One node per collection
)
```

All collections share the same pixel grid, so they are co-registered by design!

## How does it work?

The thing is super easy and simple.

1. You have the coordinates of a point of interest. The cube will be created around these coordinates (i.e., these coordinates will be approximately the spatial center of the cube).
2. Internally, the coordinates are transformed to the projected UTM coordinates [x,y] in meters (i.e., local UTM CRS). They are rounded to the closest pair of coordinates that are divisible by the resolution you requested.
3. The edge size you provide is used to create a Bounding Box (BBox) for the cube in the local UTM CRS given the exact amount of pixels (Note that the edge size should be a multiple of 2, otherwise it will be rounded, usual edge sizes for ML are 64, 128, 256, 512, etc.).
4. Additional information is used to retrieve the data from the STAC catalogue or from GEE: starts and end dates, name of the collection(s), endpoint of the catalogue(s), etc.
5. Then, by using `stackstac` and `pystac_client` the cube is retrieved as a `xr.DataArray`. In the case of GEE, the cube is retrieved
via `xee` using exactly the same pixel grid. When using multiple collections, the cubes are merged, or returned as a `xr.DataTree`.
6. Success! That's what `cubo` is doing for you, and you just need to provide the coordinates, the edge size, and the additional info to get the cube.

## Installation

Install the latest version from PyPI:

```
pip install cubo
```

Install `cubo` with the required GEE dependencies from PyPI:

```
pip install cubo[ee]
```

Upgrade `cubo` by running:

```
pip install -U cubo
```

Install the latest version from conda-forge:

```
conda install -c conda-forge cubo
```

Install the latest dev version from GitHub by running:

```
pip install git+https://github.com/davemlz/cubo
```

## Features

### Main function: `create()`

`cubo` is pretty straightforward, everything you need is in the `create()` function:

```python
da = cubo.create(
    lat=4.31,
    lon=-76.2,
    collection="sentinel-2-l2a",
    bands=["B02","B03","B04"],
    start_date="2021-06-01",
    end_date="2021-06-10",
    edge_size=64,
    resolution=10,
)
```

### Using different units for `edge_size`

By default, the units of `edge_size` are pixels. But you can modify this using the `units` argument:

```python
da = cubo.create(
    lat=4.31,
    lon=-76.2,
    collection="sentinel-2-l2a",
    bands=["B02","B03","B04"],
    start_date="2021-06-01",
    end_date="2021-06-10",
    edge_size=1500,
    units="m",
    resolution=10,
)
```

> [!TIP]
> You can use "px" (pixels), "m" (meters), or any unit available in [`scipy.constants`](https://docs.scipy.org/doc/scipy/reference/constants.html#units).

```python
da = cubo.create(
    lat=4.31,
    lon=-76.2,
    collection="sentinel-2-l2a",
    bands=["B02","B03","B04"],
    start_date="2021-06-01",
    end_date="2021-06-10",
    edge_size=1.5,
    units="kilo",
    resolution=10,
)
```

### Using another endpoint

By default, `cubo` uses Planetary Computer. But you can use another STAC provider endpoint if you want:

```python
da = cubo.create(
    lat=4.31,
    lon=-76.2,
    collection="sentinel-2-l2a",
    bands=["rededge1","rededge2","rededge3"],
    start_date="2020-01-01",
    end_date="2020-06-01",
    edge_size=128,
    resolution=20,
    stac="https://earth-search.aws.element84.com/v1"
)
```

### Keywords for searching data

You can pass `kwargs` to `pystac_client.Client.search()` if required:

```python
da = cubo.create(
    lat=4.31,
    lon=-76.2,
    collection="sentinel-2-l2a",
    bands=["B02","B03","B04"],
    start_date="2021-01-01",
    end_date="2021-06-10",
    edge_size=64,
    resolution=10,
    query={"eo:cloud_cover": {"lt": 40}} # kwarg to pass
)
```

### Multiple collections

You can use multiple collections by passing a list to `collection` and a dictionary with the bands of each collection to `bands`. By default, the cubes are merged along the `band` dimension (the `time` dimension is the union of the timestamps of all collections):

```python
da = cubo.create(
    lat=51.3397,
    lon=12.3731,
    collection=["sentinel-2-l2a", "sentinel-1-rtc"],
    bands={"sentinel-2-l2a": ["B04", "B08"], "sentinel-1-rtc": ["vv", "vh"]},
    start_date="2022-06-01",
    end_date="2022-06-15",
    edge_size=64,
    resolution=10,
)
```

> [!TIP]
> If the collections come from different STAC Catalogues (or from GEE), use a dictionary in `stac` with endpoints as keys and the collection(s) of each endpoint as values. Use the `"ee"` key for GEE collections.

### DataTrees and Datasets

Collections rarely share timestamps. Use `datatree=True` to get a `xr.DataTree` with one node per collection (each one with its own time and band dimensions, but sharing the spatial coordinates), and `dataset=True` to get one variable per band:

```python
dt = cubo.create(
    lat=51.3397,
    lon=12.3731,
    collection=["sentinel-2-l2a", "sentinel-1-rtc"],
    bands={"sentinel-2-l2a": ["B04", "B08"], "sentinel-1-rtc": ["vv", "vh"]},
    start_date="2022-06-01",
    end_date="2022-06-15",
    edge_size=64,
    resolution=10,
    datatree=True,
    dataset=True,
)

dt["sentinel-1-rtc"]["vv"]
```

> [!TIP]
> Keyword arguments (`stackstac_kw`, `gee_kw`, and search keyword arguments such as `query`) apply to all collections by default. Use collections as keys to set them per collection, e.g., `query={"sentinel-2-l2a": {"eo:cloud_cover": {"lt": 10}}}`.

### Static collections

Some collections do not change in time (e.g., elevation, soil or land cover). Use `static` to ignore the dates for them: all their items (or images) are mosaicked with the latest on top, and they have no `time` dimension:

```python
ds = cubo.create(
    lat=51.3397,
    lon=12.3731,
    collection=["sentinel-2-l2a", "cop-dem-glo-30"],
    bands={"sentinel-2-l2a": ["B04", "B08"], "cop-dem-glo-30": "data"},
    start_date="2022-06-01",
    end_date="2022-06-15",
    edge_size=64,
    resolution=10,
    static="cop-dem-glo-30",
    dataset=True,
)
```

> [!NOTE]
> GEE images (`ee.Image` assets, e.g., `"OpenLandMap/SOL/SOL_BULKDENS-FINEEARTH_USDA-4A1H_M/v02"`) are detected automatically and are always static. When merging into a `xr.DataArray`, static collections are repeated along the `time` dimension.

### Pixel coordinates

By default, the `x` and `y` coordinates are the top-left corners of the pixels (for both STAC and GEE). Use `xy_coords="center"` to get the center of the pixels instead:

```python
da = cubo.create(
    lat=4.31,
    lon=-76.2,
    collection="sentinel-2-l2a",
    bands=["B02","B03","B04"],
    start_date="2021-06-01",
    end_date="2021-06-10",
    edge_size=64,
    resolution=10,
    xy_coords="center",
)
```

## License

The project is licensed under the MIT license.

## Citation

If you use this work, please consider citing the following paper:

```bibtex
@inproceedings{montero2024cubo,
  title = {On-Demand Earth System Data Cubes},
  url = {http://dx.doi.org/10.1109/IGARSS53475.2024.10640742},
  DOI = {10.1109/igarss53475.2024.10640742},
  booktitle = {IGARSS 2024 - 2024 IEEE International Geoscience and Remote Sensing Symposium},
  publisher = {IEEE},
  author = {Montero,  David and Aybar,  César and Ji,  Chaonan and Kraemer,  Guido and S\"{o}chting,  Maximilian and Teber,  Khalil and Mahecha,  Miguel D.},
  year = {2024},
  month = jul,
  pages = {7529–7532}
}
```

## Logo Attribution

The logo and images were created using <a href="https://www.flaticon.com/free-icons/dice" title="dice icons">dice icons created by Freepik - Flaticon</a>.

[![RSC4Earth](https://github.com/davemlz/cubo/raw/main/docs/_static/esds.png)](https://rsc4earth.de/authors/esds/)
