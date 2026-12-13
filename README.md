# F1 Telemetry Analyst

A Streamlit app that compares two Formula 1 drivers' fastest laps from a qualifying session or a race, using lap timing and car telemetry from [FastF1](https://docs.fastf1.dev/).

Pick a season, a Grand Prix, a session and two driver codes. The app shows who was quicker and by how much, how each driver used speed, throttle and brake around the lap, and where on the track Driver 1 was fastest.

<!-- Screenshot: run the app locally, then save a capture as docs/screenshot.png and add:
![F1 Telemetry Analyst comparing VER and LEC at Monaco 2023](docs/screenshot.png) -->

## What it shows

**Telemetry Traces tab**
- The lap-time gap between the two fastest laps, and which driver set the quicker one.
- Speed (km/h), throttle (%) and brake against distance along the lap, one line per driver in team colors.

**Speed Visualization tab**
- A map of the circuit drawn from Driver 1's fastest lap, colored by speed (purple = slowest, yellow = fastest).

## Quick start

Needs Python 3.10 or later. The install was checked on Python 3.13.

```bash
git clone https://github.com/Shubh-kr/SportsAnalytics-Prototype.git
cd SportsAnalytics-Prototype
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
streamlit run f1_analysis.py
```

Streamlit opens the app at http://localhost:8501.

## Using it

1. In the sidebar, choose the **Year** (2022 or 2023), **Grand Prix** (Monaco, Bahrain, Silverstone or Monza) and **Session** (Qualifying or Race).
2. Enter two three-letter driver codes, for example `VER` and `LEC`. Lower case is fine.
3. Press **Analyze Telemetry**.

The first load of a session downloads data from the F1 live timing service and can take a minute. FastF1 stores it in a local `cache/` folder, so loading the same session again is much faster.

## How it works

- `fastf1.get_session(year, gp, session).load()` downloads laps and telemetry for the chosen session.
- `laps.pick_drivers(...).pick_fastest()` selects each driver's fastest lap.
- The traces use `get_car_data().add_distance()`, keeping every 8th sample to keep the plots light.
- The speed map uses the lap's X/Y position telemetry, drawn as a matplotlib `LineCollection` colored by speed.

## Project structure

```
f1_analysis.py     Streamlit app (sidebar inputs, data loading, both tabs)
requirements.txt   Python dependencies
```

## Limitations

- Only the seasons and Grands Prix listed above are offered in the sidebar.
- The speed map is drawn for Driver 1 only.
- Data comes from the F1 live timing service through FastF1, so the app needs internet access, and a session can fail to load if that service is unavailable.

## Tech stack

Python, Streamlit, FastF1, pandas, NumPy, matplotlib.
