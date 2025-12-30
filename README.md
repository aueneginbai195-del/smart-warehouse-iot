# Smart Warehouse IoT Monitoring (Industry 4.0)

This project implements an Industry 4.0 IoT system for smart warehouse
environment and safety monitoring using simulated sensors.

## Sensors
- CO2 level (ppm)
- Noise level (dB)
- Occupancy detection (0/1)
- Door state (open/close)
- Light level

## Architecture
The IoT sensor behavior is simulated in Google Colab. Sensor data is sent
via HTTP POST requests to a Google Apps Script web application, which stores
the data in Google Sheets. Visualization is performed using Python dashboards
in Google Colab.

## Technologies
- Python (Google Colab)
- HTTP (Google Apps Script Web App)
- Google Sheets (Cloud-based storage)
- Plotly (Data visualization)
