# Project Links – Real-time Rideau Canal Monitoring System

**Student Name:** Sandra Rochelle Nyabeng Mineme  
**Student ID:** 041268641  
**Course:** CST8916 – Remote Data and Real-time Applications  
**Semester:** Fall 2025  



##  Repository Links

### 1. Main Documentation Repository  
https://github.com/sandra-rochelle-nyabeng-mineme/rideau-canal-monitoring-documentation

  
This repository contains the complete documentation for the Rideau Canal Real-Time Ice Monitoring System, developed for CST8916. It explains the project’s purpose, architecture, and end-to-end data flow, from simulated IoT sensors sending telemetry to Azure IoT Hub, through Stream Analytics processing, to storage in Cosmos DB and Blob Storage, and finally to visualization in the Node.js dashboard.

The documentation summarizes how each Azure component was configured, including IoT devices, Stream Analytics inputs/outputs, Cosmos DB containers, and Blob Storage archives. It also describes the setup of the backend API and the frontend dashboard powered by Chart.js. Key screenshots validate that the system is working, showing device activity, job metrics, Cosmos DB documents, blob file outputs, and the running dashboard.

Additionally, the repository provides an overview of each codebase, the final system behavior, and a concise analysis of results. A troubleshooting section highlights major technical issues encountered during development and how they were resolved. The file also includes the demo video link, an AI-usage disclosure, and references to the documentation and libraries used.

<br>


### 2. IoT Sensor Simulation Repository  
https://github.com/sandra-rochelle-nyabeng-mineme/rideau-canal-sensor-simulation

**IoT Sensor Simulator Code:**  
This repository contains the Python-based simulator that generates synthetic ice-monitoring telemetry for the three Rideau Canal locations: Dow’s Lake, Fifth Avenue, and NAC. It loads device connection strings from a `.env` file, creates an IoT Hub client for each device, and sends JSON messages every few seconds containing ice thickness, surface temperature, snow accumulation, external temperature, and timestamps. The simulator reproduces realistic variations to mimic real environmental conditions and continuously pushes device-to-cloud messages into Azure IoT Hub. This data drives the entire real-time monitoring pipeline and is used by Stream Analytics, Cosmos DB, Blob Storage, and the final dashboard. The repository includes the simulation script, environment templates, dependency files, and instructions for running the generator locally.

<br>

### 3. Dashboard Web Application Repository  
https://github.com/sandra-rochelle-nyabeng-mineme/rideau-canal-dashboard

This repository contains the Node.js and Express-based web application that displays the real-time monitoring results produced by the system. The backend exposes REST API endpoints that query Azure Cosmos DB for the latest aggregated measurements and historical trends, while the frontend uses HTML, CSS, and Chart.js to render location cards, safety indicators, and time-series charts. The dashboard automatically refreshes every 30 seconds, allowing users to observe evolving ice conditions across Dow’s Lake, Fifth Avenue, and NAC. The project includes all client and server code, configuration files, and instructions for local execution and Azure App Service deployment.

<br>

##  Video Demonstration (YouTube)
https://youtu.be/keDn9cIfLrE

