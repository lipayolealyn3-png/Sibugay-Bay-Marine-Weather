# Sibugay Bay Marine Weather

**Question:** When is it safe for small-scale fisherfolk in Sibugay Bay and nearby coastal towns to go out to sea this week based on wind, rain, and wave height?

**Live App (Vercel):https://sibugay-bay-marine-weather.vercel.app

## Public APIs Used (Keyless)
1. **Open-Meteo Weather Forecast API**
   https://api.open-meteo.com/v1/forecast?latitude=7.78&longitude=122.59&hourly=temperature_2m&timezone=auto
2. **Open-Meteo Marine API**
   `https://marine-api.open-meteo.com/v1/marine?latitude=7.65&longitude=122.65&hourly=wave_height,wind_wave_height,sea_surface_temperature&timezone=auto
'

## Charts & Features
- **Wind Speed & Gusts (Line Chart)** — tracks sustained wind and sudden squall gusts.
- **Coastal Wave Breakdown (Line Chart)** — compares total wave height, wind waves, and swell.
- **Wind vs. Wave Safety Map (Scatter Plot)** — joins both APIs and colors hours by `Safe`, `Caution`, or `No-Sail`.
- **Hourly Rain Probability (Bar Chart)** — highlights high-chance rain windows.
- Interactive **Coastal Location**, **Forecast Window**, and **Vessel Class** filters.
- 
