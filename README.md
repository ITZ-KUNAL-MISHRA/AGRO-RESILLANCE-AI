# AGRO-RESILIENCE AI

A Nepal-focused climate resilience decision-support prototype for farms, water, resources and scenarios.

## About

Single-file HTML prototype (no build step required). Open `index.html` in a browser to use the demo.

- Climate-smart farming workspace
- Crop planning, water management, soil intelligence
- Risk screening, energy & waste estimates
- Central AGRO AI (rule-based, local)
- Demo only — not an official warning service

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

## Git

```bash
git init
git add index.html README.md
git commit -m "Initial AGRO-RESILIENCE AI prototype"
git remote add origin <your-repo-url>
git push -u origin main
```

**School-level demonstration · Not an official warning service**
