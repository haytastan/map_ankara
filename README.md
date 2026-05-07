# JupiterNotebook Map Ankara

A small Jupyter Notebook project that creates an interactive map with
`folium`, centered on Turkey and highlighting Ankara.

## What this project does

- Builds a map view using `folium`.
- Centers the map over Turkey.
- Adds marker/circle marker examples for Ankara.

## Project structure

- `turkey-ankara.ipynb`: main notebook with map code.
- `LICENSE`: GNU GPL v3 license.

## Requirements

- Python 3.9+ (recommended)
- Jupyter Notebook
- folium

## Installation

From the project folder:

```bash
python -m pip install --upgrade pip
python -m pip install notebook folium
```

## Run

```bash
python -m jupyter notebook turkey-ankara.ipynb
```

If port `8888` is busy, run on another port:

```bash
python -m jupyter notebook --port 8889 turkey-ankara.ipynb
```

## Usage notes

- Open `turkey-ankara.ipynb` in Jupyter.
- Use `File -> Trust Notebook` if the map does not render.
- Run all cells to display the interactive map.

## Troubleshooting

- **Package not found (`jupiter-notebook`)**:
  use `jupyter` or `notebook` package names, not `jupiter-notebook`.
- **`ERR_CONNECTION_REFUSED`**:
  usually means the notebook server did not start successfully; check the shell output where you launched Jupyter.
- **`jupyter` command not recognized**:
  run with `python -m jupyter notebook ...` instead.

## Author

Hayati TASTAN  
Initial notebook work: Feb 13, 2022
