# 🌦️ Weather ETL Pipeline with Apache Airflow

A production-ready ETL (Extract, Transform, Load) pipeline built using **Apache Airflow**, **Docker**, and **PostgreSQL**. The pipeline extracts real-time weather data from the **Open-Meteo API**, transforms the JSON response into a structured format, and loads it into a PostgreSQL database.

This project demonstrates how modern data engineering pipelines are built using Airflow's TaskFlow API and Hooks while following industry-standard ETL practices.

---

# 📌 Features

- Extract live weather data from the Open-Meteo API
- Transform nested JSON into structured records
- Load processed data into PostgreSQL
- Apache Airflow TaskFlow API
- HTTP Hook integration
- PostgreSQL Hook integration
- Dockerized deployment
- Airflow Connections for secure credential management
- Modular ETL workflow
- Easily extensible for additional APIs and databases

---

# 🏗️ Architecture

```

                    +----------------------+
                    |  Open-Meteo API      |
                    +----------+-----------+
                               |
                               |
                        HTTP Hook (Extract)
                               |
                               ▼
                     Transform Weather Data
                               |
                               ▼
                   PostgreSQL Hook (Load)
                               |
                               ▼
                     PostgreSQL Database

```

The workflow is orchestrated using **Apache Airflow**.

---

# 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Apache Airflow 3 | Workflow Orchestration |
| Python | ETL Logic |
| Docker | Containerization |
| PostgreSQL | Data Storage |
| Open-Meteo API | Weather Data Source |
| Airflow HTTP Provider | API Integration |
| Airflow PostgreSQL Provider | Database Integration |

---

# 📂 Project Structure

```

Weather-ETL-Pipeline/
│
├── dags/
│   └── etlweather.py
│
├── logs/
│
├── plugins/
│
├── config/
│
├── Dockerfile
├── docker-compose.yaml
├── requirements.txt
├── .gitignore
└── README.md
# weather-etl-pipeline
