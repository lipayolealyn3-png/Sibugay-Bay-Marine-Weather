# Sibugay Bay Marine Weather

**Question:** When is it safe for small-scale fisherfolk in Sibugay Bay and nearby coastal towns to go out to sea this week based on wind, rain, and wave height?

**Live App (Vercel):https://sibugay-bay-marine-weather.vercel.app

## Public APIs Used (Keyless)
1. **Open-Meteo Weather Forecast API**
   `https://api.open-meteo.com/v1/forecast?latitude=7.7844&longitude=122.5867&hourly=temperature_2m,precipitation_probability,wind_speed_10m,wind_gusts_10m&timezone=Asia%2FManila&forecast_days=3`
2. **Open-Meteo Marine API**
   `https://marine-api.open-meteo.com/v1/marine?latitude=7.7844&longitude=122.5867&hourly=wave_height,wind_wave_height,swell_wave_height&timezone=Asia%2FManila&forecast_days=3`

## Charts & Features
- **Wind Speed & Gusts (Line Chart)** — tracks sustained wind and sudden squall gusts.
- **Coastal Wave Breakdown (Line Chart)** — compares total wave height, wind waves, and swell.
- **Wind vs. Wave Safety Map (Scatter Plot)** — joins both APIs and colors hours by `Safe`, `Caution`, or `No-Sail`.
- **Hourly Rain Probability (Bar Chart)** — highlights high-chance rain windows.
- Interactive **Coastal Location**, **Forecast Window**, and **Vessel Class** filters.
- 
