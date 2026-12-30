# Alexis Sánchez — Shot Distribution (2015/16)

A spatial analysis of Alexis Sánchez's shooting performance for Arsenal in the 2015/16 Premier League season, using StatsBomb Open Data, Python and mplsoccer.

## Visualisation

![Alexis Sánchez — Shot Distribution](alexis_sanchez_shot_distribution_2015_16.png)

The graphic contains a shot-origin map, a goalmouth placement map and a nine-zone penalty-area distribution panel, using the same visual framework as the Thierry Henry 2003/04 shot distribution study.

## Methodology

- Extract all recorded Sánchez shot events from Arsenal's available 2015/16 Premier League fixtures and check match coverage and event uniqueness.
- Separate shot-origin and shot-end coordinates and validate them against StatsBomb's pitch and goalmouth dimensions.
- Map spatially valid non-penalty shots individually, with goals in red and non-goals as hollow grey markers. Consolidate all documented penalty attempts into a single numbered gold marker at the penalty spot (108, 40).
- Plot all valid goal endpoints in the goalmouth, including scored penalties.
- Divide the penalty area into nine equal-area zones. Calculate each zone's percentage relative to all spatially valid non-penalty shots inside the box with a known shot type.

The number on the penalty marker represents total attempts, not penalties scored. Spatial anomalies are retained in the original event data and reported separately. The graphic reports mapped shot and goal coverage.

## Repository structure

```
alexis_sanchez_shot_distribution_2015_16.ipynb
alexis_sanchez_shot_distribution_2015_16.png
README.md
requirements.txt
```

## Usage

Install the dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook in Jupyter and run the cells in order. The notebook retrieves the event data through statsbombpy (internet access required) and exports the final graphic as a 300 DPI PNG.

## Data source

[StatsBomb Open Data](https://github.com/statsbomb/open-data)

**Analysis & Visualisation:** The Football Vizionary
