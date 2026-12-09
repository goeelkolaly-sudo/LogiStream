<div align="center">

# LOGISTREAM

### Cold Chain Fleet Telemetry & Logistics Monitor

Real-time streaming and batch Lakehouse pipeline for monitoring fleet telemetry and logistics operations.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Apache HBase](https://img.shields.io/badge/Apache%20HBase-BD2C2C?style=for-the-badge&logo=apache&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

**Digital Egypt Pioneers Initiative (DEPI) — Microsoft Data Engineering Track**

</div>

---

## System Architecture

![System Architecture](./project%20files/System%20Architecture.jpeg)

---

## Overview

Cold-chain fleets often have delayed visibility into temperature anomalies, vehicle and driver telemetry, and shipment delays. This leads to cargo spoilage and SLA breaches.

LOGISTREAM addresses this with a hybrid **Lambda / Lakehouse** pipeline running in Docker. It serves two needs at once:

- **Real-time operations:** low-latency lookups and live fleet monitoring.
- **Historical analytics:** a Star Schema data warehouse and KPI reporting.

## Key Features

- Telemetry simulator that turns a static logistics dataset into a live JSON event stream.
- Dual-path ingestion: every event is routed to both a real-time store and a data lake.
- Driver PII masking before data reaches the analytical layer.
- Date-partitioned Star Schema in Parquet format.
- Scheduled orchestration and health checks with Airflow.
- Live monitoring dashboard (Streamlit) and historical KPI dashboard (Power BI).
- Fully containerized environment.

## Data Pipeline

| Stage | Component | Description |
|---|---|---|
| Source | `Transportation and Logistics Tracking Dataset.xlsx` | Kaggle logistics dataset |
| Simulation | `simulator.py` | Reads records and streams JSON events into Kafka |
| Ingestion | `dual_consumer.py` | Consumes from Kafka and splits traffic into two paths |
| Real-time path | Apache HBase | Low-latency storage for live lookups |
| Batch path | MinIO `s3a://fleet-bucket/` | Raw JSON landing zone (Bronze) |
| Processing | `spark_lakehouse.py`, `spark_dwh.py` | Cleaning, validation, PII masking, Silver transformations merged in memory |
| Serving (Gold) | MinIO | Date-partitioned Star Schema Parquet tables |
| Export | `export_dwh.py`, `read_dwh.py` | Query and export Gold datasets to `dwh_export/` |
| Orchestration | Apache Airflow | Scheduled runs and service health checks |
| Visualization | Streamlit, Power BI | Live monitoring and historical analytics |

### Star Schema (Gold Layer)

| Table | Type | Purpose |
|---|---|---|
| `fact_telemetry` | Fact | Telemetry measurements and events |
| `dim_vehicle` | Dimension | Vehicle attributes |
| `dim_driver` | Dimension | Driver attributes (PII masked) |
| `dim_trip` | Dimension | Trip and shipment details |
| `dim_time` | Dimension | Date and time attributes |
| `latest_status` | Snapshot | Latest known status per vehicle |

## Project Structure

```text
.
├── project files/
│   ├── System Architecture.jpeg
│   ├── LogiStream Presentation.pptx
│   ├── LogiStream Infographic.pdf
│   ├── LogiStream_DEPI_Documentation.pdf
│   └── proposal, requirements, literature review
└── LogiStream IoT Data Pipeline/
    ├── airflow/              # DAGs and orchestration scripts
    ├── dwh_export/           # Gold Layer Parquet exports
    ├── simulator.py          # Telemetry event simulator
    ├── consumer.py           # Stream consumer
    ├── dual_consumer.py      # Kafka -> HBase + MinIO routing
    ├── hbase_consumer.py     # HBase consumer
    ├── spark_lakehouse.py    # Bronze -> Gold processing
    ├── spark_dwh.py          # Star Schema build
    ├── export_dwh.py         # Gold export
    ├── read_dwh.py           # Gold query
    ├── app.py                # Streamlit dashboard
    ├── docker-compose.yml    # Docker services
    └── requirements.txt      # Python dependencies
```

## Quick Start

**1. Go to the pipeline directory and install dependencies**

```bash
cd "LogiStream IoT Data Pipeline"
pip install -r requirements.txt
```

**2. Start the Docker services**

```bash
docker compose up -d
```

**3. Start the telemetry simulator**

```bash
python simulator.py
```

**4. Launch the live dashboard**

```bash
streamlit run app.py
```

## Known Limitations

- The source data is a static dataset replayed as a stream by the simulator, not live vehicle sensors.
- Silver transformations run in memory inside the Spark job and are not stored as a separate layer.
- Power BI dashboards are used for historical analysis and are not part of the Docker stack.

## Team Members

| # | Name | GitHub |
|:-:|---|---|
| 1 | Yousef Elsayed Mohamed Ahmed Abdelaal Elkolaly | [@goeelkolaly-sudo](https://github.com/goeelkolaly-sudo) |
| 2 | Zakaria Ahmed Muhyiddin Almashd | — |
| 3 | Abdalaziz Ayman Ali Wahba | — |
| 4 | Abdelmonem Khaled Abdelmonem Ahmed | — |
| 5 | David Fady Farg Tawfik | — |
| 6 | Muhammad Ali Nassim Elnezami | — |

**Program:** DEPI — Microsoft Data Engineering Track
**Cohort:** `DKH5_AIS5_S1` | **Group:** `NHA-5-308`
