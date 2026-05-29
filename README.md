# SentinelPulse AI

### Industrial HVAC Predictive Maintenance Platform

SentinelPulse AI is a real-time industrial predictive maintenance system designed for HVAC (Heating, Ventilation, and Air Conditioning) compressor units. It uses AI/ML models, real-time Kafka telemetry streaming, and interactive dashboards to predict equipment failures before they happen — enabling proactive maintenance and reducing costly downtime.

---

## Table of Contents

- [Features](#features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Deployment](#installation--deployment)
- [Default Login Credentials](#default-login-credentials)
- [Dashboard Pages](#dashboard-pages)
- [Grafana Dashboard](#grafana-dashboard)
- [AI Models](#ai-models)
- [Environment Variables](#environment-variables)
- [Troubleshooting](#troubleshooting)

---

## Features

- **Real-Time Telemetry Streaming**: Apache Kafka ingests live sensor data (temperature, vibration, pressure, RPM, power usage) from industrial HVAC compressors.
- **AI-Powered Failure Prediction**: Scikit-learn and XGBoost models analyze telemetry data to predict failure probability and health scores.
- **Anomaly Detection**: Automated anomaly detection flags abnormal sensor readings in real-time.
- **Digital Twin Machine Grid**: Visual representation of all monitored machines with live health status indicators.
- **Interactive Dashboards**: Streamlit-based dashboards for monitoring, analytics, alerts, and work order management.
- **Grafana Observability**: Pre-configured Grafana dashboard connected to PostgreSQL for advanced telemetry visualization.
- **AI HVAC Assistant**: AI-powered chatbot (Google Gemini) for technical troubleshooting with detailed diagnostic reports.
- **Manual Inspection Portal**: Technicians can submit manual inspection reports with AI-powered risk assessment.
- **Email Alerts**: Automated critical alert notifications sent via email.
- **Role-Based Access Control**: Admin and Technician roles with different access levels.
- **Work Order Management**: Create, assign, and track maintenance work orders.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SentinelPulse AI                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐    ┌──────────────┐    ┌───────────────────────┐  │
│  │   Kafka       │    │  PostgreSQL   │    │   Streamlit App       │  │
│  │  (Streaming)  │───▶│  (Database)   │◀──│   (Dashboard UI)      │  │
│  └──────┬───────┘    └──────────────┘    └───────────────────────┘  │
│         │                                                           │
│  ┌──────┴───────┐    ┌──────────────┐    ┌───────────────────────┐  │
│  │  Zookeeper    │    │   Grafana     │    │   AI/ML Models        │  │
│  │  (Kafka Mgmt) │    │  (Analytics)  │    │   (Scikit/XGBoost)    │  │
│  └──────────────┘    └──────────────┘    └───────────────────────┘  │
│                                                                     │
│  ┌──────────────┐    ┌──────────────┐                               │
│  │  Producer     │    │  Consumer     │                              │
│  │  (Simulator)  │───▶│  (Processor)  │                              │
│  └──────────────┘    └──────────────┘                               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Data Flow:**
1. The **Kafka Producer** simulates real-time HVAC sensor telemetry and publishes it to a Kafka topic.
2. The **Kafka Consumer** reads the telemetry stream, runs it through the AI prediction models, and writes enriched data (with health scores, failure probabilities, and anomaly flags) into **PostgreSQL**.
3. The **Streamlit Dashboard** reads from PostgreSQL to display real-time monitoring, analytics, and AI-powered insights.
4. **Grafana** connects directly to PostgreSQL for advanced observability and visualization panels.

---

## Technology Stack

| Component             | Technology                          |
|-----------------------|-------------------------------------|
| Frontend Dashboard    | Streamlit (Python)                  |
| Backend Database      | PostgreSQL 15                       |
| Message Streaming     | Apache Kafka + Zookeeper            |
| Observability         | Grafana                             |
| AI/ML Engine          | Scikit-learn, XGBoost, Joblib       |
| AI Assistant          | Google Gemini API                   |
| Containerization      | Docker & Docker Compose             |
| Language              | Python 3.11                         |

---

## Project Structure

```
SentinelPulse_AC/
├── .env                          # Environment variables (secrets - do not commit)
├── .env.example                  # Template for environment variables
├── .dockerignore                 # Docker build exclusions
├── .gitignore                    # Git exclusions
├── Dockerfile                    # Python application Docker image
├── README.md                     # This file
├── requirements.txt              # Python dependencies
│
├── kafka/                        # Kafka services & Docker orchestration
│   ├── docker-compose.yml        # Full stack orchestration (all services)
│   ├── producer.py               # Telemetry data simulator/producer
│   ├── validated_consumer.py     # Kafka consumer with AI model inference
│   └── email_service.py          # Email alert service
│
├── database/
│   └── schema.sql                # PostgreSQL schema & seed data
│
├── ai_models/                    # Trained ML models & training scripts
│   ├── train_model.py            # Model training script
│   ├── train_anomaly_model.py    # Anomaly detection model training
│   ├── prepare_dataset.py        # Dataset preparation utilities
│   ├── compressor_model.pkl      # Trained compressor failure model
│   ├── anomaly_model.pkl         # Trained anomaly detection model
│   ├── scaler.pkl                # Feature scaler
│   ├── anomaly_scaler.pkl        # Anomaly feature scaler
│   └── encoder.pkl               # Label encoder
│
├── dashboards/                   # Streamlit application
│   ├── Login.py                  # Login & registration page (entry point)
│   ├── pages/
│   │   ├── 0_Home.py             # Admin home dashboard with live KPIs
│   │   ├── 1_Sensor_Monitoring.py# Real-time sensor data monitoring
│   │   ├── 2_Manual_Inspection.py# Manual inspection submission form
│   │   ├── 3_AI_Assistant.py     # AI HVAC troubleshooting chatbot
│   │   ├── 4_Analytics.py        # Historical analytics
│   │   ├── 5_History.py          # Telemetry history viewer
│   │   ├── 6_Alerts.py           # Alert management dashboard
│   │   ├── 7_Machine_Details.py  # Machine deep-dive with AI diagnostics
│   │   └── 8_Work_Orders.py      # Work order management
│   ├── utils/
│   │   ├── auth.py               # Authentication logic
│   │   ├── db.py                 # Database connection utilities
│   │   └── ui.py                 # UI components & styling helpers
│   ├── styles/
│   │   └── main.css              # Custom CSS theme (purple glow aesthetic)
│   └── assets/
│       └── logo.png              # Application logo
│
├── grafana/                      # Grafana configuration
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── datasource.yml    # Auto-configured PostgreSQL datasource
│   │   └── dashboards/
│   │       └── dashboards.yml    # Dashboard provisioning config
│   └── dashboards/
│       └── telemetry_dashboard.json  # Pre-built HVAC telemetry dashboard
│
└── alerts/                       # Alert notification scripts
    ├── email_alert.py            # Email notification handler
    └── whatsapp_alert.py         # WhatsApp notification handler
```

---

## Prerequisites

Before deploying SentinelPulse AI, ensure you have the following installed on your system:

1. **Docker Desktop** (includes Docker Engine + Docker Compose)
   - Windows: [Download Docker Desktop](https://www.docker.com/products/docker-desktop/)
   - macOS: [Download Docker Desktop](https://www.docker.com/products/docker-desktop/)
   - Linux: Install via `sudo apt install docker.io docker-compose -y`

2. **Git** (optional, for cloning the repository)
   - [Download Git](https://git-scm.com/downloads)

> **Note:** You do NOT need to install Python, PostgreSQL, Kafka, or Grafana manually. Docker handles all of these automatically.

---

## Installation & Deployment

### Step 1: Clone or Download the Repository

```bash
git clone https://github.com/your-username/SentinelPulse_AC.git
cd SentinelPulse_AC
```

Or download and extract the ZIP file.

### Step 2: Configure Environment Variables

Copy the example environment file and update it with your credentials:

```bash
cp .env.example .env
```

Edit the `.env` file and set your values:

```env
DB_HOST=localhost
DB_NAME=telemetry_db
DB_USER=postgres
DB_PASSWORD=root1234
DB_PORT=5432
GOOGLE_API_KEY=your_google_api_key_here
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password_here
ALERT_RECEIVER=receiver_email@gmail.com
```

> **Important:** The `GOOGLE_API_KEY` is required for the AI Assistant and Detailed AI Diagnostic features. You can get a free API key from [Google AI Studio](https://aistudio.google.com/apikey).

### Step 3: Start the Entire Application

Navigate to the `kafka` directory and launch all services:

```bash
cd kafka
docker-compose up --build -d
```

This single command will automatically:
- Pull and start **Zookeeper** (Kafka cluster manager)
- Pull and start **Apache Kafka** (message streaming)
- Pull and start **PostgreSQL 15** (database with auto-initialized schema)
- Pull and start **Grafana** (observability dashboard)
- Build and start the **Streamlit Dashboard** (web application)
- Build and start the **Telemetry Producer** (sensor data simulator)
- Build and start the **Telemetry Consumer** (AI-powered data processor)

### Step 4: Access the Application

Once all containers are running (usually takes 1-2 minutes for first build):

| Service               | URL                          |
|-----------------------|------------------------------|
| **Streamlit Dashboard** | http://localhost:8501       |
| **Grafana Dashboard**   | http://localhost:3000       |

### Step 5: Verify All Services Are Running

```bash
docker ps
```

You should see 7 containers running:
- `streamlit_app`
- `telemetry_producer`
- `telemetry_consumer`
- `kafka`
- `zookeeper`
- `postgres`
- `grafana`

---

## Default Login Credentials

### Streamlit Application

| Role       | Username | Password  |
|------------|----------|-----------|
| Admin      | admin    | admin123  |
| Technician | tech1    | tech123   |

### Grafana

| Role  | Username | Password |
|-------|----------|----------|
| Admin | admin    | admin    |

> New technicians can self-register via the "Register Technician" tab on the login page.

---

## Dashboard Pages

| Page                 | Access Role          | Description                                                              |
|----------------------|----------------------|--------------------------------------------------------------------------|
| **Home**             | Admin                | Live KPIs, alert center, digital twin grid, machine health rankings      |
| **Sensor Monitoring**| Admin, Technician    | Real-time sensor data table with live telemetry readings                 |
| **Manual Inspection**| Admin, Technician    | Submit manual inspection reports with AI-powered risk assessment         |
| **AI Assistant**     | Admin, Technician    | AI chatbot for HVAC troubleshooting (supports detailed diagnostic mode)  |
| **Analytics**        | Admin                | Historical data analytics and trend visualization                        |
| **History**          | Admin, Technician    | Browse past telemetry records and inspection history                     |
| **Alerts**           | Admin, Technician    | View, acknowledge, and manage system alerts                              |
| **Machine Details**  | Admin, Technician    | Deep-dive into individual machines with AI diagnostic report generation  |
| **Work Orders**      | Admin, Technician    | Create, assign, and track maintenance work orders                        |

---

## Grafana Dashboard

Grafana is pre-configured with a **HVAC Telemetry & AI Analytics** dashboard that includes:

- Air Compressor Health Score (per machine)
- Failure Probability (%) gauges
- Vibration Level monitoring
- Compressor Temperature tracking
- Outlet Pressure readings
- Motor RPM & Power Usage

The dashboard auto-refreshes every 5 seconds and is connected directly to the PostgreSQL telemetry database.

**Access:** http://localhost:3000 → Dashboards → HVAC Telemetry & AI Analytics

---

## AI Models

SentinelPulse uses two pre-trained machine learning models:

### 1. Compressor Failure Prediction Model
- **Algorithm:** XGBoost Classifier
- **Input Features:** Temperature, Vibration, Pressure, RPM, Power Usage
- **Output:** Failure probability (%), Health score, Risk level (LOW/MEDIUM/HIGH/CRITICAL)

### 2. Anomaly Detection Model
- **Algorithm:** Isolation Forest (Scikit-learn)
- **Purpose:** Detects abnormal sensor readings that deviate from normal operational patterns
- **Output:** NORMAL / ANOMALY DETECTED

### Retraining Models (Optional)

If you want to retrain the models with new data:

```bash
cd ai_models
python prepare_dataset.py
python train_model.py
python train_anomaly_model.py
```

---

## Environment Variables

| Variable             | Description                                    | Required |
|----------------------|------------------------------------------------|----------|
| `DB_HOST`            | PostgreSQL host (use `localhost` or `postgres`) | Yes      |
| `DB_NAME`            | Database name                                  | Yes      |
| `DB_USER`            | Database username                              | Yes      |
| `DB_PASSWORD`        | Database password                              | Yes      |
| `DB_PORT`            | Database port                                  | Yes      |
| `GOOGLE_API_KEY`     | Google Gemini API key for AI features           | Yes      |
| `EMAIL_USER`         | Gmail address for sending alert emails          | Optional |
| `EMAIL_PASSWORD`     | Gmail App Password for SMTP                     | Optional |
| `ALERT_RECEIVER`     | Email address to receive critical alerts        | Optional |

> **Note:** When running inside Docker Compose, `DB_HOST` is automatically overridden to `postgres` (the container name).

---

## Troubleshooting

### Common Issues

**1. "ModuleNotFoundError" on Streamlit pages**
- Rebuild the Streamlit container: `docker-compose up --build -d streamlit-app`

**2. Grafana not loading**
- Ensure all containers are running: `docker ps`
- Restart Grafana: `docker-compose restart grafana`

**3. No telemetry data appearing**
- Check if the producer and consumer are running: `docker logs telemetry_producer` and `docker logs telemetry_consumer`
- Ensure Kafka is healthy: `docker logs kafka`

**4. AI Assistant not responding**
- Verify your `GOOGLE_API_KEY` is set correctly in the `.env` file
- The assistant falls back to a local knowledge base if the API key is missing

### Useful Docker Commands

```bash
# View logs for a specific container
docker logs streamlit_app
docker logs telemetry_consumer

# Restart a specific service
docker-compose restart streamlit-app

# Stop all services
docker-compose down

# Stop and remove all data (fresh start)
docker-compose down -v

# Rebuild and restart everything
docker-compose up --build -d
```

---

## Stopping the Application

To stop all services:

```bash
cd kafka
docker-compose down
```

To stop and **delete all data** (database, volumes):

```bash
cd kafka
docker-compose down -v
```

---

## License

This project is developed for educational and research purposes.

---

**Built with passion by the SentinelPulse AI Team**
