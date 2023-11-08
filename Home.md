# Cambridge Digital Hospitals Project

This project contains code for a Digital Hospitals website with various dashboards, created by the Institute for Manufacturing at the University of Cambridge in collaboration with the Cambridge University Hospitals NHS Foundation Trust (CUH NFT).

## Apps

### Sensors Dashboard

This app implements a dashboard for viewing sensor data collected using the an instance of the [Adaptive City Program](https://github.com/AdaptiveCity/acp_server#adaptive-city-program-real-time-server) real-time server. Sensors registered with the server instance will send data to the server to be saved to database, while a Python RESTful service serves the collected data. The RESTful service has two modes:

- Historical data is served using HTTP.
- Live data is served using the WebSocket protocol.

See More (coming soon)

### Histopathology Simulation Dashboard

This app implements a dashboard for estimating the performance of a histopathology lab under different scenarios, based on a model of the histopathology lab at Addenbrooke's Hospital (part of CUH NFT). Scenarios can also be combined in analyses to compare performance metrics.

See More (coming soon)

## For developers

- [[Summary of third-party libraries used in this project|Third_party_libs]]
- [[TODO list|TODO]]
- Sphinx documentation (eventually?)
