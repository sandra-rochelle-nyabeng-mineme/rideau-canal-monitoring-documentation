# Rideau Canal Skateway – Real-time Monitoring System  
**CST8916 – Remote Data and Real-time Applications**  
**Final Project**



## 1.Project Title and Description

The **Rideau Canal Skateway Real-time Monitoring System** is a cloud-based IoT application designed to continuously monitor ice conditions across three key locations along the Rideau Canal in Ottawa: **Dow’s Lake**, **Fifth Avenue**, and **NAC**.

The system simulates IoT sensors, streams real-time environmental data through Azure services, computes safety metrics using Stream Analytics, stores aggregated results in Cosmos DB, archives historical data in Blob Storage, and presents the information through an interactive web dashboard hosted on Azure App Service.

This project demonstrates end-to-end cloud development, real-time data processing, IoT integration, NoSQL storage, server-side API development, and front-end visualization techniques.

<br>

## 2.Student Information

- **Name:** Sandra Rochelel Nyabeng Mineme  
- **Student ID:** 041268641 
- **Course:** CST8916 – Remote Data and Real-time Applications (Fall 2025)



## 3.Scenario Overview

### Problem Statement  
The National Capital Commission (NCC) must ensure the **safety of skaters** on the Rideau Canal Skateway. Manual monitoring is slow and inconsistent, making it difficult to react quickly to changing environmental conditions. The National Capital Commission (NCC) need a real-time data streaming and visualization system.

### Project Objectives  
This project aims to create a **fully automated, real-time monitoring pipeline** that:

- Simulates IoT sensors across three canal locations  
- Streams data every 10 seconds to Azure IoT Hub  
- Aggregates and analyses measurements every 5 minutes  
- Determines ice safety status (**Safe**, **Caution**, **Unsafe**)  
- Stores aggregated results in **Cosmos DB**  
- Archives historical data in **Blob Storage**  
- Displays real-time and historical trends via an Azure-hosted dashboard  

<br>

## 4.System Architecture

![Architecture Diagram](architecture/architecture-diagram.png)

### Data Flow Explanation

1. **IoT Sensors (Simulated in Python)**  
   - Generate measurements: ice thickness, surface temperature, snow accumulation, external temperature  
   - Send JSON messages every 10 seconds  

2. **Azure IoT Hub**  
   - Acts as the central ingestion point for device telemetry  

3. **Azure Stream Analytics**  
   - Processes data in **5-minute tumbling windows**  
   - Calculates average/min/max values  
   - Applies safety logic  
   - Outputs aggregated results to:
     - **Cosmos DB** (real-time dashboard queries)
     - **Blob Storage** (historical archives)

4. **Azure Cosmos DB (NoSQL)**  
   - Stores latest aggregated data per location for fast queries  

5. **Azure Blob Storage**  
   - Stores JSON files grouped by date/time for later analysis  

6. **Azure App Service (Web Dashboard)**  
   - Hosts the Node.js backend + HTML/CSS/JS frontend  
   - Displays:
     - Real-time metrics for each location  
     - Safety badges  
     - Last-hour charts (Chart.js)
     - Auto-refresh every 30 seconds  


##  5.Implementation Overview

### IoT Sensor Simulation (Python)  
Repository containing:
- `sensor_simulator.py` to simulate 3 independent devices  
- Sends JSON messages every 10 seconds  
- Uses Azure IoT Device SDK  

**Repo:** https://github.com/sandra-rochelle-nyabeng-mineme/rideau-canal-sensor-simulation



###  Azure IoT Hub
- Three registered devices:
  - `device-dows-lake`
  - `device-fifth-avenue`
  - `device-nac`  
- Each device has its own connection string  
- IoT Hub receives continuous telemetry  



### Azure Stream Analytics Job
- Input: IoT Hub  
- Outputs: Cosmos DB + Blob Storage  
- Windowing: **TumblingWindow(5 minutes)**  
- Includes safety logic:
  - **Safe**  
  - **Caution**  
  - **Unsafe**  

```
WITH Aggregated AS (
    SELECT
        location,
        System.Timestamp AS windowEnd,
        AVG(iceThickness) AS avgIceThickness,
        MIN(iceThickness) AS minIceThickness,
        MAX(iceThickness) AS maxIceThickness,
        AVG(surfaceTemperature) AS avgSurfaceTemperature,
        MIN(surfaceTemperature) AS minSurfaceTemperature,
        MAX(surfaceTemperature) AS maxSurfaceTemperature,
        MAX(snowAccumulation) AS maxSnowAccumulation,
        AVG(externalTemperature) AS avgExternalTemperature,
        COUNT(*) AS readingCount
    FROM
        iothubinput TIMESTAMP BY timestamp
    GROUP BY
        location,
        TumblingWindow(minute, 5)
),
WithSafety AS (
    SELECT
        *,
        CASE
            WHEN avgIceThickness >= 30 AND avgSurfaceTemperature <= -2 THEN 'Safe'
            WHEN avgIceThickness >= 25 AND avgSurfaceTemperature <= 0 THEN 'Caution'
            ELSE 'Unsafe'
        END AS safetyStatus
    FROM Aggregated
)

--  SELECT explicite vers Cosmos DB
SELECT
    location,
    windowEnd,
    avgIceThickness,
    minIceThickness,
    maxIceThickness,
    avgSurfaceTemperature,
    minSurfaceTemperature,
    maxSurfaceTemperature,
    maxSnowAccumulation,
    avgExternalTemperature,
    readingCount,
    safetyStatus
INTO cosmosoutput
FROM WithSafety;

--  Blob peut rester en *
SELECT *
INTO bloboutput
FROM WithSafety;

```

### Azure Cosmos DB (NoSQL)
- **Database:** `RideauCanalDB`  
- **Container:** `SensorAggregations`  
- **Partition key:** `/location`  
- **Document ID pattern:** `{location}-{timestamp}`  
- Optimized for fast reads by the dashboard  



### Azure Blob Storage
- **Container:** `historical-data`  
- **Path pattern:** `aggregations/{date}/{time}`  
- Stores line-separated JSON files for long-term storage  



### Web Dashboard (Node.js + Express + Chart.js)
- Backend: Node.js Express server  
- Cosmos DB SDK used for data retrieval  
- Endpoints:
  - `/api/latest` – latest aggregated record per location  
  - `/api/history?minutes=60` – last hour trends  
- Frontend:
  - Real-time cards for each location  
  - Safety badges  
  - Auto-refresh every 30 seconds  
  - Trend graphics (Chart.js)  

**Repo:** https://github.com/sandra-rochelle-nyabeng-mineme/rideau-canal-dashboard
  
### Azure App Service deployment


## 6.Repository Links

| Component | Repository URL |
|----------|----------------|
| **Main Documentation Repository** | https://github.com/sandra-rochelle-nyabeng-mineme/rideau-canal-monitoring-documentation |
| **Sensor Simulation Repository** | https://github.com/sandra-rochelle-nyabeng-mineme/rideau-canal-sensor-simulation|
| **Web Dashboard Repository** |https://github.com/sandra-rochelle-nyabeng-mineme/rideau-canal-dashboard
 |


All links are also available in `LINKS.md`.

<br>

## 7.Video Demonstration

**YouTube (Unlisted):** _[insert YouTube link]_



## 8.Setup Instructions 

###  Prerequisites
- Azure Subscription  
- Python 3.10+  
- Node.js 18+  
- Git + GitHub  
- Three public repositories  



### Steps to Reproduce the Entire System

1. Clone all three repositories  
2. Create Azure resources :
 - IoT Hub
 - Cosmos DB : create a database, then a container and a partition key `/location' and Enable autoscale
 - Storage Account : create a storage account, create a container and configure this container as the stream analytics blob output
 - Stream Analytics
 - App Service : Create an App Service Plan, create a web app and configure cosmos settings. Then configure deployment from github using Publish Profile and Github actions.
3. Register the 3 IoT devices  
4. Configure Stream Analytics inputs/outputs   : IoT Hub is the input and the outputs are Cosmos DB for the aggregated metrics and Blob Storage for the raw archive events.
5. Upload the Stream Analytics query  
6. Run the sensor simulator  
7. Start Stream Analytics job  
8. Verify data in Cosmos DB  
9. Verify archive files in Blob Storage  
10. Run dashboard locally  
11. Deploy dashboard to Azure App Service  

For detailed setup per component, refer to:
- `rideau-canal-sensor-simulation/README.md`
- `rideau-canal-dashboard/README.md`

<br>

## 9.Results and Analysis

### Validate End-to-End System

- Check Stream Analytics monitoring to verify events in/out.
- Confirm new documents in Cosmos DB → Data Explorer.
- Check Blob Storage for archived JSON files.
- Open the Dashboard URL and confirm live values and statuses per location.

### Sample Observations  
- When **surface temperature rises**, the ice weakens → status changes to **Caution** or **Unsafe**.  
- When **ice thickness ≥ 30 cm** and **surface temp ≤ -2°C**, the system marks **Safe**.  
- Snow accumulation does not influence safety status but is clearly visible on the dashboard.  
- Stream Analytics produces consistent aggregated results every 5 minutes.
- Fifth Avenue tends to have slightly thinner ice in the simulation, resulting in more frequent Caution/Unsafe states.

### System Performance Observations

- IoT Hub handles a steady stream of device messages without throttling.
- Stream Analytics processes data reliably in 5-minute windows, with only a small delay before results appear.
- Cosmos DB read latency remains low (typically under a few tens of milliseconds) for the dashboard queries.
- The dashboard refresh interval (e.g., 30 seconds) provides a near real-time view without overloading the API.

<br>

## 10. Challenges and Solutions



| Challenge                     | Description                            | Solution                                                              |
|------------------------------|----------------------------------------|-----------------------------------------------------------------------|
| Missing Node modules          | App Service couldn't find dependencies | Fixed `package.json`, ensured proper dependencies, enabled Oryx build |
| No Cosmos DB writes           | Output misconfigured                   | Corrected DB/container/partition key                                  |
| Blob output unreadable        | Wrong serialization                    | Set output to *line-separated JSON*                                   |
| Dashboard "Application Error" | Missing environment variables          | Added `COSMOS_*` values in App Service                                |
| IoT messages missing          | Wrong device connection string         | Regenerated keys                                                      |
| Timestamp issues              | Timezone differences                   | Normalized timestamps to UTC                                          |


<br>

## 11.AI Tools Used

This project incorporated assistance from AI tools under the course’s allowed usage policy.

### **Tools Used**
- ChatGPT  
 

### **Purpose**
- Debug API logic  
- Clarify Azure configuration  
 

### Work Done by the Student

- Creating and configuring all Azure resources (IoT Hub, Stream Analytics, Cosmos DB, Blob Storage, App Service).
- Implementing the sensor simulation logic and environment configuration.
- Implementing the Node.js/Express backend & connecting it to Cosmos DB.
- Building the frontend dashboard layout and styling.
- Wiring the end-to-end pipeline, testing, and debugging.
- Recording and editing the final demo video.
 

<br>

## 12.References

- Microsoft Azure Documentation  
- Azure IoT Hub SDK  
- Azure Stream Analytics SQL Reference  
- Azure Cosmos DB SDK for Node.js  
- Chart.js Documentation  
- Express.js Documentation  

### Libraries

- Node.js – JavaScript runtime
- Express.js – Web application framework for Node
- @azure/cosmos – Azure Cosmos DB SDK for Node
- dotenv – Environment variable management
- cors – Cross-Origin Resource Sharing middleware
- Chart.js or similar (if used) – Frontend charting library

