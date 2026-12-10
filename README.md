# SafeTrail (web prototype)

A tourist safety platform: a dashboard where travellers can see a live safety score, get alerts, share their location and trigger an SOS, plus an AI service that clusters incident reports into risk zones.

This is the original web version of the project. It was later rebuilt as a mobile app (Way-Warden).

## What's inside

```
my-app/                  Next.js 15 + React 19 + TypeScript frontend
  src/app/page.tsx         landing page
  src/app/login, signup    auth screens
  src/app/dashboard        safety score, alerts, location tracking, emergency SOS
  src/app/sample           sample/demo page
  tourist_safety.html      standalone Google Maps prototype (SOS pins, danger-zone alerts)
ai_cluster_service.py    incident clustering service (Python)
sample_data.py           synthetic incident data for local testing
clusters_output.json     example output: clusters with summaries and risk labels
labeled_incidents.csv    example output: incidents tagged with their cluster
clusters_map.html        example output: map of incident clusters
clusters_boundary_map.html   example output: cluster boundaries on a map
```

## Features

- **Dashboard**: overall safety score broken down by location and time, with a safe / warning / danger status badge
- **Safety alerts and location tracking** panels
- **Emergency SOS** button
- **Danger-zone detection** in the Google Maps prototype: warns when the user enters a flagged area and lets them drop SOS pins
- **Incident clustering**: groups reports by location (DBSCAN) and by text + metadata (HDBSCAN with SBERT embeddings), then labels each cluster with a risk level and draws cluster boundaries on a map

## Tech stack

Next.js 15, React 19, TypeScript, lucide-react, Google Maps JS API, Python, scikit-learn, HDBSCAN, sentence-transformers, folium, MongoDB (optional)

## Run the frontend

```bash
cd my-app
npm install
npm run dev        # http://localhost:3000
```

Note: the dashboard currently uses demo data (the safety status is randomised) and is not connected to a backend.

## Run the clustering service

```bash
pip install pandas numpy scikit-learn sentence-transformers hdbscan folium scipy haversine pymongo matplotlib
python ai_cluster_service.py
```

With no `MONGO_URI` set, it generates synthetic incidents so you can try it locally. To use real data, set `MONGO_URI` to your MongoDB connection string. It writes `clusters_output.json`, `labeled_incidents.csv` and `clusters_boundary_map.html`.

## Status

Hackathon-stage prototype. The frontend UI is built; backend integration was not finished in this repo.
