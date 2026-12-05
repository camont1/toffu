# Toffu — Geocoding Map Tool

![Status](https://img.shields.io/badge/status-legacy-orange)
![Maintenance](https://img.shields.io/badge/maintenance-inactive-red)
![Functionality](https://img.shields.io/badge/functionality-unverified-lightgrey)
![License](https://img.shields.io/badge/license-MIT-blue)

> [!WARNING]
> **Legacy and unmaintained project**
>
> This project was originally developed for educational purposes
> and is no longer actively maintained. Its functionality,
> dependencies, and compatibility with current environments
> have not been verified.
>
> This repository is preserved as a historical reference
> and is not recommended for production use.

## About

Toffu is a Python project originally developed to simplify
geoprocessing and geocoding tasks, particularly for public
health researchers.

The project was created as a learning initiative to explore
geographic data processing, external APIs, and map visualization.

## Original Features

- Geographic data processing.
- Address geocoding using Google Maps API.
- Heatmap generation.
- Geographic marker visualization.

## Project Status

| Aspect | Status |
|---|---|
| Purpose | Educational |
| Lifecycle | Legacy |
| Maintenance | Inactive |
| Functionality | Unverified |
| Compatibility | Unverified |
| Production readiness | Not recommended |

## Setup

Run these commands from the repository root. Create and activate a virtual
environment:

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the project dependencies:

```bash
python -m pip install -r requeriments.txt
```

To install the pre-commit hooks, run this once after installing the
dependencies:

```bash
pre-commit install
```

You can run the hooks manually against the whole project with:

```bash
pre-commit run --all-files
```

## Usage

Load an Excel file and geocode its addresses using a Google Maps API key:

```python
import toffu as tf

dataframe = tf.get_dataframe("dados.xlsx")
dataframe_with_geoinfo = tf.get_geoinformation(
    dataframe, key="YOUR_GOOGLE_MAPS_API_KEY"
)
```

Create a heatmap and add markers to it:

```python
import toffu.mapa as tfm

mapa, contagem = tfm.get_heatmap(dataframe_with_geoinfo)
tfm.set_markers(mapa, dataframe_with_geoinfo)
```

The heatmap and marker map are saved as `mapa_heat.html` and
`mapa_markers.html` in the current directory.

## License

This project is licensed under the [MIT License](LICENSE).
