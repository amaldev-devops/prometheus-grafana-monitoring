# Prometheus and Grafana Monitoring Stack

A self-hosted infrastructure and Docker container monitoring project using **Prometheus, Grafana, Node Exporter, and cAdvisor**.

This project monitors Linux server resources and Docker container performance through real-time metrics and Grafana dashboards.

## Project Overview

The monitoring stack collects and visualizes:

- CPU usage
- Memory utilization
- Disk space and filesystem usage
- System uptime
- Docker container CPU usage
- Docker container memory usage

## Architecture

```text
                 GCP Linux VM
                      |
          +-----------+-----------+
          |           |           |
     Node Exporter  cAdvisor   Docker
          |           |        Containers
          |           |
          +-----+-----+
                |
           Prometheus
                |
             Grafana
                |
         Monitoring Dashboard
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Docker | Containerization |
| Docker Compose | Multi-container management |
| Prometheus | Metrics collection and storage |
| Grafana | Metrics visualization and dashboards |
| Node Exporter | Linux server metrics |
| cAdvisor | Docker container metrics |
| GCP | Cloud infrastructure |
| Ubuntu | Operating system |

## Project Structure

```text
prometheus-grafana-monitoring/
├── docker-compose.yml
├── .gitignore
├── README.md
├── prometheus/
│   ├── prometheus.yml
│   └── rules/
├── grafana/
│   └── provisioning/
│       ├── dashboards/
│       └── datasources/
│           └── prometheus.yml
└── scripts/
```

## Monitoring Components

### 1. Prometheus

Prometheus collects metrics from Node Exporter, cAdvisor, and itself.

- Scrape interval: 15 seconds
- Evaluation interval: 15 seconds
- Data retention: 7 days

Prometheus is bound to `127.0.0.1:9090` on the host.

### 2. Node Exporter

Node Exporter collects Linux system metrics, including:

- CPU utilization
- Memory usage
- Filesystem usage
- Disk statistics
- Network statistics
- System uptime

### 3. cAdvisor

cAdvisor collects Docker container metrics, including:

- Container CPU usage
- Container memory usage
- Container filesystem metrics
- Container network metrics

### 4. Grafana

Grafana provides dashboards for visualizing metrics collected by Prometheus.

The Prometheus data source is provisioned using:

```text
http://prometheus:9090
```

The Node Exporter Full dashboard (Grafana dashboard ID: **1860**) is used to visualize Linux server metrics.

## Installation and Setup

### Prerequisites

- Linux server (Ubuntu)
- Docker Engine
- Docker Compose
- SSH access to the server

### 1. Clone the repository

```bash
git clone https://github.com/amaldev-devops/prometheus-grafana-monitoring.git

cd prometheus-grafana-monitoring
```

### 2. Configure Grafana credentials

Create a `.env` file:

```bash
umask 077

echo "GRAFANA_ADMIN_USER=admin" > .env

echo "GRAFANA_ADMIN_PASSWORD=$(openssl rand -hex 24)" >> .env

chmod 600 .env
```

Keep this file private. Never commit it to GitHub.

### 3. Start the monitoring stack

```bash
docker compose up -d
```

### 4. Verify running containers

```bash
docker compose ps
```

### 5. Check Prometheus targets

Open Prometheus targets from the server or through an SSH tunnel:

```text
http://localhost:9090/targets
```

Verify that the Prometheus, Node Exporter, and cAdvisor targets are UP.

### 6. Access Grafana securely

Grafana is bound to localhost on port 3000.

From your local computer, establish an SSH tunnel:

```bash
gcloud compute ssh gcp-project-1 \
  --project=YOUR_PROJECT_ID \
  --zone=YOUR_VM_ZONE \
  -- -N -L 3000:127.0.0.1:3000
```

Open the browser:

```text
http://localhost:3000
```

Log in using the Grafana credentials configured in `.env`.

## Useful PromQL Queries

### Linux CPU usage

```promql
100 - (avg by(instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
) * 100)
```

### Linux memory usage

```promql
100 * (
  1 - node_memory_MemAvailable_bytes /
  node_memory_MemTotal_bytes
)
```

### Docker container memory usage (MiB)

```promql
container_memory_working_set_bytes{
  name!="",
  image!=""
} / 1024 / 1024
```

### Docker container CPU usage

```promql
rate(container_cpu_usage_seconds_total{
  name!="",
  image!=""
}[5m]) * 100
```

The container CPU query returns the percentage of one CPU core being used.

## Useful Docker Commands

Check running containers:

```bash
docker compose ps
```

View service logs:

```bash
docker compose logs -f
```

Restart the monitoring stack:

```bash
docker compose restart
```

Stop the monitoring stack:

```bash
docker compose down
```

Start the monitoring stack again:

```bash
docker compose up -d
```

## Security Considerations

- Grafana and Prometheus are bound to localhost on the host.
- Access Grafana through an SSH tunnel.
- Do not expose monitoring ports publicly without appropriate security controls.
- Store credentials in `.env`.
- Keep `.env` out of Git.
- Do not commit Prometheus or Grafana runtime data.
- Restrict SSH access to trusted users.

## Future Improvements

- Configure Prometheus alerting rules.
- Set up Grafana alert notifications.
- Monitor MongoDB using a Prometheus exporter.
- Create custom dashboards for Docker containers.
- Add application-level monitoring.
- Automate deployment using Ansible.

## Author

**Amal Dev P V**

GitHub: https://github.com/amaldev-devops

Reference:
https://roadmap.sh/projects/monitoring


## License

This project is available for learning and educational purposes.

