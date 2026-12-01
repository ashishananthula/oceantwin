# OceanTwin - Intelligent 3D Ocean Digital Twin & Observation Platform

## Project Overview
OceanTwin is a high-performance, web-based interactive 3D digital twin platform designed for the Smart India Hackathon 2026. It harmonizes ocean numerical model outputs (ROMS, HYCOM) with real-time in-situ observations (Argo floats, gliders, CTD casts) to support disaster management, marine research, and fisheries authorities.

## Features
- **3D Digital Twin Globe**: Interactive WebGL globe with real-time SST, current vectors, and particle flow simulations.
- **Model vs Observation Panel**: Live KPI tracking, RMSE analysis, and multi-hazard alert feeds.
- **Data Explorer**: Multi-source tabular query tool for NetCDF4 grids and in-situ CSV telemetry.
- **AI Anomaly Detection**: Diagnostic engine for thermal anomalies and upwelling events with 92% confidence scoring.
- **Standards-Compliant API**: Interactive Swagger/ReDoc documentation for all oceanographic endpoints.

## Setup Instructions

### Prerequisites
- Python 3.12+
- Node.js 20+

### Quick Start
1. Clone the repository.
2. Run the unified full-stack launcher:
   ```bash
   python3 run.py
   ```
3. Access the dashboard at `http://localhost:8080`.

### Development Mode
- **Backend**: `python3 -m uvicorn backend.main:app --reload`
- **Frontend**: `cd frontend && npm run dev`