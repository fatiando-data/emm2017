# Enhanced Magnetic Model (EMM) 2017

The Gauss coefficients for the Enhanced Magnetic Model 2017. The coefficients
are stored originally in multiple custom format ASCII files. Here, we'll
download them and package them in a single netCDF file, which is easier to load.

![Six panels with red, blue, and white figures showing mostly white (0) for g, h, and their secular variations for the core and g and h for the crustal field](preview.jpg)

| | Summary |
|--:|:--|
| File | `emm2017.nc` |
| Size | 5.1 Mb |
| Version | [v1](https://github.com/fatiando-data/emm2017/releases/latest) |
| License | [CC-BY](https://creativecommons.org/licenses/by/4.0/) |
| MD5 | `md5:451aba573a42355c90bbfe67f6a67f79` |
| SHA256 | `sha256:d77e4639f2a13df41bc2eb83095facc745fc2805b5edd9da485beef1e6a47aab` |
| Source | NOAA NCEI (accessed 2026-12-14). https://www.ncei.noaa.gov/products/enhanced-magnetic-model |
| Original license | public domain |
| Processing code | [`prepare.ipynb`](https://nbviewer.org/github/fatiando-data/emm2017/blob/main/prepare.ipynb) |

## Changes made

> These are the changes made to the original dataset.

Reformat as a single netCDF file with the 2 separate core coefficients for
all epochs and their secular variations, as well as the 2 coefficients for
the crustal field. Core coefficients and secular variation are 3D arrays with
the epoch, degree, and order as dimensions. Crustal field coefficients are 2D
arrays with degree and order as dimensions. Values where degree = 0 or degree
< order are set to NaN. Metadata was added to the netCDF file and all data and
coordinate variables.

## About this repository

This is a place to format and prepare the original dataset for use in our
tutorials and documentation.

We include the source code that prepares the datasets for redistribution by
filtering, standardizing, converting coordinates, compressing, etc.
The goal is to make loading the data as easy as possible (e.g., a single call
to `pandas.read_csv` or `xarray.load_dataset`).
Whenever possible, the code also downloads the original data (otherwise the
original data are included in this repository).

> 💡 **Tip:** The easiest way to download this dataset is using
> [Pooch](https://www.fatiando.org/pooch), particularly to download straight
> from the DOI of a release.

## Contributing

See our [Contributing Guidelines][contrib] for information on proposing new
datasets and making changes to this repository.

## License

All Python source code is made available under the BSD 3-clause license. You
can freely use and modify the code, without warranty, so long as you provide
attribution to the authors.

Unless otherwise specified, all data files and figures created by the code are
available under the Creative Commons Attribution 4.0 License (CC-BY).

See [`LICENSE.txt`](LICENSE.txt) for the full text of each license.

The license for the original data is specified in this `README.md` file.


[contrib]: https://github.com/fatiando-data/.github/blob/main/CONTRIBUTING.md
