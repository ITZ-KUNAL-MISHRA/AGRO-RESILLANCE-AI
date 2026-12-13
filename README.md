# AGRO-RESILIENCE AI

A Nepal-focused climate resilience decision-support prototype for farms, water, resources and scenarios.

## About

Single-file HTML prototype (no build step required). Open `index.html` in a browser to use the demo.

- Climate-smart farming workspace
- Crop planning, water management, soil intelligence
- Risk screening, energy & waste estimates
- **Central AGRO AI** (location-aware weather advice + optional Claude/proxy)
- Demo only — not an official warning service

## AI + Location

The AI feature asks for **location permission** so it can give weather-specific advice for your farm.  
When the browser shows the location prompt, click **Allow**.

You can also connect a Claude API key or a proxy under the AI settings for full conversational answers (optional).

## Run locally

```bash
# Just open the file, or serve it:
python3 -m http.server 8000
# Then visit http://localhost:8000
```

## Notes

- Demo sign-in: any non-empty password works
- All data stays in the browser (localStorage)
- Weather via Open-Meteo (no API key needed)
- Maps via Leaflet + Esri tiles
- Location access is requested only when you tap “Use my location”

## Upload to GitHub

Drag and drop `index.html` and `README.md` into your repo, or use Git.

**School-level demonstration · Not an official warning service**
