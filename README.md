# SkyWise

**Weather, at a glance.** SkyWise is a responsive weather dashboard for live conditions, local forecasts, air quality, and historical weather trends.

**Live demo:** [skywise-weather-fawn.vercel.app](https://skywise-weather-fawn.vercel.app/)

## What you can explore

- Current conditions and a 24-hour forecast, with a 7-day outlook
- City search, browser-based location lookup, and saved places
- Temperature display in Celsius or Fahrenheit, plus Dark, Light, and System themes
- Air quality, UV, precipitation, humidity, wind, visibility, sunrise, sunset, and moon phase
- A 12-month historical view for temperature, precipitation, humidity, and wind
- Responsive layouts and browser weather notifications

## Weather data and services

SkyWise uses the free [Open-Meteo](https://open-meteo.com/) Forecast, Geocoding, Air Quality, and Historical Weather APIs. Weather icons are served by [Meteocons](https://meteocons.com/), charts use [Chart.js](https://www.chartjs.org/), and the interface font is served by Google Fonts. Location names use BigDataCloud for reverse geocoding, with OpenStreetMap's Nominatim service as a fallback.

No API key or build step is needed. The dashboard requests data directly from these services in your browser. The historical archive can lag behind current conditions by several days.

## Run locally

Open `index.html` in a modern browser, or serve this folder with any static web server. Browser location access requires HTTPS or localhost and your permission; city search works without location access.

## Privacy

SkyWise has no account or application backend. Theme, temperature-unit, and saved-city preferences are stored in your browser. Searching sends the city query to Open-Meteo Geocoding; loading a forecast sends the selected coordinates to Open-Meteo. If you choose browser location, your coordinates are also used for reverse geocoding to find a readable place name.

## Project structure

- `index.html` — dashboard markup, styles, and application logic
