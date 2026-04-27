# 🚀 Cloud Native Monitoring System

A cloud-native monitoring project built with **Python Flask**, containerized using **Docker**, deployed on **Kubernetes**, and integrated with **Prometheus + Grafana** for real-time observability.

This project demonstrates practical DevOps skills such as containerization, orchestration, workload scaling, metrics monitoring, and dashboard visualization.

---

# 📌 Project Overview

The application monitors system resource usage and displays:

- CPU Utilization
- Memory Utilization
- High Resource Usage Alerts

When CPU or Memory crosses threshold values, the system alerts:

> High CPU or Memory Detected, scale up!!!

The project was deployed in Kubernetes and monitored through Prometheus and Grafana dashboards.

---

# 🛠 Tech Stack

- Python
- Flask
- psutil
- Docker
- Kubernetes
- Helm
- Prometheus
- Grafana
- AWS ECR
- AWS EKS
- Boto3

---

# ✨ Features

✅ Real-time CPU Monitoring  
✅ Real-time Memory Monitoring  
✅ Threshold-based Alerts  
✅ Dockerized Flask Application  
✅ Kubernetes Deployment & Service  
✅ Pod Scaling with Replicas  
✅ Prometheus Metrics Collection  
✅ Grafana Dashboards  
✅ AWS ECR Integration  
✅ AWS EKS Ready Deployment

---

# 📂 Project Structure

```text
cloud-native-monitoring-system/
│── app.py
│── Dockerfile
│── requirements.txt
│── deploy.yaml
│── ecr.py
│── eks.py
│── README.md

```

⚙️ How It Works
User Accesses Flask App
        ↓
App Reads CPU + Memory using psutil
        ↓
Displays Live Metrics
        ↓
Containerized using Docker
        ↓
Deployed on Kubernetes
        ↓
Prometheus Scrapes Metrics
        ↓
Grafana Visualizes Dashboards
