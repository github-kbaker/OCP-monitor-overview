# OCP Infrastructure Monitoring Dashboard

<p align="center">
  <img src="https://customer-assets.emergentagent.com/job_6fe690af-29cf-455a-9229-1d757fabccf7/artifacts/60329q9t_image.png" alt="DEVOPS Lab" width="300"/>
</p>

<p align="center">
  <strong>A Grafana-style Infrastructure Monitoring Dashboard for OpenShift Container Platform (OCP) Clusters</strong>
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#dashboard-sections">Dashboard Sections</a> •
  <a href="#installation">Installation</a> •
  <a href="#api-reference">API Reference</a> •
  <a href="#architecture">Architecture</a>
</p>

---

## Overview

This project provides a centralized infrastructure monitoring dashboard for OpenShift Container Platform (OCP) clusters. Built with React and FastAPI, it simulates Prometheus metrics to demonstrate real-time monitoring capabilities across multiple clusters.

![Dashboard Overview](https://img.shields.io/badge/React-19.0.0-blue) ![FastAPI](https://img.shields.io/badge/FastAPI-Python-green) ![License](https://img.shields.io/badge/License-MIT-yellow)

## Features

- **Multi-Cluster Federation** - Monitor multiple OCP clusters from a single dashboard
- **Real-time Metrics** - Simulated Prometheus metrics with 30-second auto-refresh
- **Dark Theme** - Professional Grafana-style dark interface
- **Interactive Charts** - Built with Recharts for smooth visualizations
- **Alert Management** - Severity-based alert panel with firing/pending states
- **Capacity Forecasting** - Predictive exhaustion warnings for CPU, memory, and disk
- **Responsive Design** - Works across desktop and tablet screens

## Dashboard Sections

### 1. Global Overview
- Cluster health status (Green/Yellow/Red)
- Node availability (Ready/Total)
- API availability percentage
- Total CPU & Memory usage
- Running/Pending/Failed pods
- Multi-cluster comparison charts

### 2. Control Plane Health
- API Server Latency (P95/P99)
- API Error Rate
- etcd Latency & Disk fsync duration
- Scheduler Queue Depth
- Controller Queue Depth

### 3. Node & Infrastructure
- Per-node CPU, Memory, Disk utilization
- Network traffic (RX/TX Mbps)
- Node conditions monitoring:
  - MemoryPressure
  - DiskPressure
  - PIDPressure
- Pod capacity per node

### 4. Workloads & Namespaces
- Pod count per namespace
- Pod restart distribution
- Replica availability
- HPA (Horizontal Pod Autoscaler) scaling activity
- Workload details table with status indicators

### 5. Application Performance
- Requests Per Second (RPS)
- Latency percentiles (P50/P95/P99)
- Error rates (5xx/4xx)
- Success rate per service
- Service-level metrics table

### 6. Capacity & Trends
- Resource utilization trends (7d/30d/90d)
- Forecasted exhaustion dates
- Total cluster capacity summary
- Warning thresholds visualization

## Installation

### Prerequisites
- Node.js 18+ 
- Python 3.9+
- MongoDB (optional, for persistence)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/github-kbaker/devops_openshift-lab.git
cd devops_openshift-lab

# Backend setup
cd backend
pip install -r requirements.txt
cp .env.example .env  # Configure environment variables
uvicorn server:app --host 0.0.0.0 --port 8001

# Frontend setup (new terminal)
cd frontend
yarn install
yarn start
```

### Environment Variables

**Backend (`/backend/.env`)**
```env
MONGO_URL=mongodb://localhost:27017
DB_NAME=ocp_monitor
CORS_ORIGINS=*
```

**Frontend (`/frontend/.env`)**
```env
REACT_APP_BACKEND_URL=http://localhost:8001
```

## API Reference

### Clusters

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/clusters` | GET | List all available clusters |
| `/api/overview` | GET | Get overview metrics for all clusters |
| `/api/namespaces` | GET | List all namespaces |

### Cluster-specific Metrics

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/clusters/{cluster_id}/metrics` | GET | Comprehensive cluster metrics |
| `/api/clusters/{cluster_id}/nodes` | GET | Node-level metrics |
| `/api/clusters/{cluster_id}/workloads` | GET | Workload metrics (optional: `?namespace=`) |
| `/api/clusters/{cluster_id}/applications` | GET | Application performance metrics |
| `/api/clusters/{cluster_id}/capacity` | GET | Capacity and trend data |
| `/api/clusters/{cluster_id}/alerts` | GET | Active alerts |

### Example Response

```json
// GET /api/clusters
{
  "clusters": [
    {"id": "ocp-prod-infra", "name": "OCP Production", "region": "us-east-1", "nodes": 12},
    {"id": "ocp-nonprod-infra", "name": "OCP Non-Production", "region": "us-west-2", "nodes": 8},
    {"id": "ocp-dev-infra", "name": "OCP Development", "region": "eu-west-1", "nodes": 5}
  ]
}
```

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend (React)                          │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌────────────┐ │
│  │   Global    │ │  Control    │ │    Node     │ │  Workload  │ │
│  │  Overview   │ │   Plane     │ │   Infra     │ │  Details   │ │
│  └─────────────┘ └─────────────┘ └─────────────┘ └────────────┘ │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────────┐│
│  │    App      │ │  Capacity   │ │      Alerts Panel           ││
│  │ Performance │ │   Trends    │ │                             ││
│  └─────────────┘ └─────────────┘ └─────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Backend (FastAPI)                           │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │              Mock Prometheus Metrics Generator               ││
│  │  • CPU/Memory/Disk usage    • Network traffic               ││
│  │  • API latency metrics      • Pod/Node status               ││
│  │  • Alert generation         • Capacity forecasting          ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Data Layer (Optional)                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   MongoDB    │  │  Prometheus  │  │    Loki      │          │
│  │  (Storage)   │  │  (Metrics)   │  │   (Logs)     │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, Tailwind CSS, Recharts, Radix UI |
| Backend | FastAPI (Python), Pydantic |
| Database | MongoDB (optional) |
| Styling | Custom Grafana-style dark theme |
| Fonts | Chivo (headings), JetBrains Mono (data) |

## Project Structure

```
├── backend/
│   ├── server.py           # FastAPI application & mock data generators
│   ├── requirements.txt    # Python dependencies
│   └── .env               # Environment configuration
│
├── frontend/
│   ├── public/
│   │   └── index.html     # HTML template with branding
│   ├── src/
│   │   ├── App.js         # Main application component
│   │   ├── App.css        # Dashboard-specific styles
│   │   ├── index.css      # Global styles & theme variables
│   │   ├── lib/
│   │   │   └── api.js     # API client
│   │   └── components/
│   │       └── dashboard/
│   │           ├── StatCard.jsx
│   │           ├── StatusBadge.jsx
│   │           ├── ChartContainer.jsx
│   │           ├── UsageBar.jsx
│   │           ├── ClusterSelector.jsx
│   │           ├── TimeRangeSelector.jsx
│   │           ├── AlertsPanel.jsx
│   │           └── sections/
│   │               ├── GlobalOverview.jsx
│   │               ├── ControlPlaneHealth.jsx
│   │               ├── NodeInfrastructure.jsx
│   │               ├── WorkloadsNamespaces.jsx
│   │               ├── ApplicationPerformance.jsx
│   │               └── CapacityTrends.jsx
│   ├── package.json
│   └── tailwind.config.js
│
└── README.md
```

## Simulated Clusters

| Cluster ID | Name | Region | Nodes |
|------------|------|--------|-------|
| `ocp-prod-infra` | OCP Production | us-east-1 | 12 |
| `ocp-nonprod-infra` | OCP Non-Production | us-west-2 | 8 |
| `ocp-dev-infra` | OCP Development | eu-west-1 | 5 |

## Alert Types

| Alert Name | Severity | Description |
|------------|----------|-------------|
| NodeNotReady | Critical | Node is not in Ready state |
| PodCrashLooping | Warning | Pod restarting frequently |
| HighCPUUsage | Warning | CPU usage above 85% |
| HighMemoryUsage | Warning | Memory usage above 90% |
| DiskPressure | Critical | Disk pressure detected |
| APIServerLatencyHigh | Warning | API server P95 latency > 100ms |
| EtcdHighFsyncDuration | Warning | etcd fsync duration is high |
| PodPending | Info | Pod pending for > 5 minutes |

## Roadmap

- [ ] Real Prometheus integration
- [ ] Log correlation (Loki/Elasticsearch)
- [ ] Distributed tracing (Jaeger/OpenTelemetry)
- [ ] SLO dashboards with error budget tracking
- [ ] Cost monitoring per namespace
- [ ] Export to Grafana JSON format
- [ ] User authentication (LDAP/SSO/OAuth)
- [ ] Custom alert rules editor

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Built with ❤️ by <strong>DEVOPS Lab</strong>
</p>
