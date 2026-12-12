# Mineral Processing Plant Dashboard

A React dashboard for monitoring a mineral processing circuit (crushing → grinding → flotation → concentrate). It shows the plant's key numbers and how they change over time.

This is the front end of a digital twin I'm building. The data is currently sample data; the next step is to drive it with a Python process model.

## What it shows
- **Live KPIs:** throughput (t/h), recovery (%), head grade, tailings grade, reagent consumption, power use, pH
- **Change since last reading** for each KPI
- **Process flow:** status of each stage of the circuit
- **History charts** of throughput, recovery and grades (Chart.js)

## How it works
```
plantData.json  →  Express API (plant-dashboard-backend/server.js)  →  React front end (axios + Chart.js)
```
API routes: `/api/plant`, `/api/plant/current`, `/api/plant/history`, `/api/plant/stages`

## Run it locally
```bash
# 1. Backend (port 5000)
cd plant-dashboard-backend
npm install
node server.js

# 2. Front end
cd ..
npm install
npm run dev
```

## Limitations (honest status)
- Data comes from a static JSON file, not a real plant or a process model.
- The "AI Recommendation" card is a placeholder.

## Roadmap
1. Python process model of a grinding/leach circuit generating realistic data
2. ML model predicting recovery from operating conditions
3. FastAPI backend replacing the Express mock
4. 3D view of the plant (Blender → glTF → three.js)

## Tech
React 19 · Vite · Chart.js · axios · Express · lucide-react
