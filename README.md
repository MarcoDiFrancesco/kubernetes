# Kubernetes Cluster Architecture

Built a two-node **K3s** cluster (`pi5` control plane + `gray` worker) running 15+ services across isolated namespaces, managing stateful databases (PostgreSQL, Redis), resource limits, and Prometheus/Grafana monitoring.

---

## Cluster Overview Diagram

**Mermaid visualization**:
https://pele.run/playground

```mermaid
graph TD
    %% Color Definitions
    classDef cloudflare fill:#A0D18C,stroke:#70A65A,color:#000;
    classDef traefik fill:#24A1C1,stroke:#176E84,color:#FFF;
    classDef headlamp fill:#2E7D32,stroke:#1B5E20,color:#FFF;
    classDef grafana fill:#F29B38,stroke:#C87B2A,color:#000;
    classDef prometheus fill:#E6522C,stroke:#B0391A,color:#FFF;
    classDef telegraf fill:#2B7BB9,stroke:#1E5580,color:#FFF;
    classDef postgres fill:#336791,stroke:#234A69,color:#FFF;
    classDef redis fill:#DC382D,stroke:#9E241C,color:#FFF;
    classDef ai fill:#10A37F,stroke:#0B6B53,color:#FFF;
    classDef searxng fill:#06B6D4,stroke:#0891B2,color:#FFF;
    classDef streaming fill:#00A4DC,stroke:#00759E,color:#FFF;
    classDef api fill:#059669,stroke:#047857,color:#FFF;
    classDef litellm fill:#7C3AED,stroke:#5B21B6,color:#FFF;
    classDef photos fill:#4F46E5,stroke:#3730A3,color:#FFF;
    classDef registry fill:#2496ED,stroke:#1565C0,color:#FFF;
    classDef prowlarr fill:#EA580C,stroke:#C2410C,color:#FFF;
    classDef flaresolverr fill:#EC4899,stroke:#BE185D,color:#FFF;
    classDef radarr fill:#F59E0B,stroke:#D97706,color:#000;
    classDef qbittorrent fill:#3B82F6,stroke:#1D4ED8,color:#FFF;
    classDef cronjob fill:#C084FC,stroke:#9333EA,color:#000;

    User((User)) -->|"HTTPS (*.marcodifrancesco.com)"| CF_TUNNEL

    subgraph "Namespace: kube-system"
        CF_TUNNEL(["Deployment<br>[cloudflared]"])
        TRAEFIK_SVC{{"Service<br>[traefik]<br>(ClusterIP)"}}
        RESTARTER_CJ["CronJob<br>[pod-restarter]<br>(0 2 * * *)"]
        subgraph "Headlamp"
            HEADLAMP_SVC{{"Service<br>[headlamp]<br>(ClusterIP)"}}
            HEADLAMP_DEPLOY(["Deployment<br>[headlamp]"])

            HEADLAMP_SVC -.-> HEADLAMP_DEPLOY
        end
        subgraph "Docker Registry"
            REG_SVC{{"Service<br>[registry]<br>(ClusterIP)"}}
            REG_DEPLOY(["Deployment<br>[registry]"])

            REG_SVC -.-> REG_DEPLOY
        end
        CF_TUNNEL -->|HTTP| TRAEFIK_SVC
    end

    RESTARTER_CJ -. "rollout restart" .-> AI_DEPLOY
    RESTARTER_CJ -. "rollout restart" .-> LLM_DEPLOY

    %% Ingress Routing
    TRAEFIK_SVC -->|ai.marcodifrancesco.com| AI_SVC
    TRAEFIK_SVC -->|dashboard.marcodifrancesco.com| GRAF_SVC
    TRAEFIK_SVC -->|headlamp.marcodifrancesco.com| HEADLAMP_SVC
    TRAEFIK_SVC -->|streaming.marcodifrancesco.com| STREAMING_SVC
    TRAEFIK_SVC -->|api.marcodifrancesco.com/api| API_SVC
    TRAEFIK_SVC -->|litellm.marcodifrancesco.com| LLM_SVC
    TRAEFIK_SVC -->|photos.marcodifrancesco.com| PHOTO_SVC
    TRAEFIK_SVC -->|prowlarr.marcodifrancesco.com| TOR_PROW_SVC
    TRAEFIK_SVC -->|radarr.marcodifrancesco.com| TOR_RAD_SVC
    TRAEFIK_SVC -->|qbittorrent.marcodifrancesco.com| TOR_QBIT_SVC

    subgraph "Namespace: ai"
        subgraph "Open WebUI"
            AI_SVC{{"Service<br>[open-webui]<br>(ClusterIP)"}}
            AI_DEPLOY(["Deployment<br>[open-webui]"])

            AI_SVC -.-> AI_DEPLOY
        end

        subgraph "SearXNG"
            AI_SEARX_SVC{{"Service<br>[searxng]<br>(ClusterIP)"}}
            AI_SEARX_DEPLOY(["Deployment<br>[searxng]"])

            AI_SEARX_SVC -.-> AI_SEARX_DEPLOY
        end

        AI_DEPLOY -. "web search" .-> AI_SEARX_SVC
    end

    subgraph "Namespace: dashboard"
        subgraph "Grafana"
            GRAF_SVC{{"Service<br>[grafana]<br>(ClusterIP)"}}
            GRAF_DEPLOY(["Deployment<br>[grafana]"])

            GRAF_SVC -.-> GRAF_DEPLOY
        end

        subgraph "Prometheus"
            PROM_SVC{{"Service<br>[prometheus]<br>(ClusterIP)"}}
            PROM_DEPLOY(["Deployment<br>[prometheus]"])

            PROM_SVC -.-> PROM_DEPLOY
        end

        subgraph "Telegraf"
            TELE_SVC{{"Service<br>[telegraf]<br>(ClusterIP)"}}
            TELE_DEPLOY(["Deployment<br>[telegraf]"])

            TELE_SVC -.-> TELE_DEPLOY
        end

        GRAF_DEPLOY -. "queries" .-> PROM_SVC
        PROM_DEPLOY -. "scrapes" .-> TELE_SVC
    end

    subgraph "Namespace: streaming"
        subgraph "Jellyfin"
            STREAMING_SVC{{"Service<br>[jellyfin]<br>(ClusterIP)"}}
            STREAMING_DEPLOY(["Deployment<br>[jellyfin]"])

            STREAMING_SVC -.-> STREAMING_DEPLOY
        end
    end

    subgraph "Namespace: api"
        subgraph "API"
            API_SVC{{"Service<br>[api]<br>(ClusterIP)"}}
            API_DEPLOY(["Deployment<br>[api]"])

            API_SVC -.-> API_DEPLOY
        end
    end

    subgraph "Namespace: litellm"
        subgraph "LiteLLM Proxy"
            LLM_SVC{{"Service<br>[litellm]<br>(ClusterIP)"}}
            LLM_DEPLOY(["Deployment<br>[litellm]"])

            LLM_SVC -.-> LLM_DEPLOY
        end

        subgraph "LiteLLM PostgreSQL"
            LLM_PG_SVC{{"Service<br>[postgres]<br>(ClusterIP)"}}
            LLM_PG_DEPLOY(["Deployment<br>[postgres]"])

            LLM_PG_SVC -.-> LLM_PG_DEPLOY
        end

        LLM_DEPLOY -.-> LLM_PG_SVC
    end

    subgraph "Namespace: photos"
        subgraph "Immich Server"
            PHOTO_SVC{{"Service<br>[immich-server]<br>(ClusterIP)"}}
            PHOTO_DEPLOY(["Deployment<br>[immich-server]"])

            PHOTO_SVC -.-> PHOTO_DEPLOY
        end

        subgraph "Immich Machine Learning"
            PHOTO_ML_SVC{{"Service<br>[immich-machine-learning]<br>(ClusterIP)"}}
            PHOTO_ML_DEPLOY(["Deployment<br>[immich-machine-learning]"])

            PHOTO_ML_SVC -.-> PHOTO_ML_DEPLOY
        end

        subgraph "Immich PostgreSQL"
            PHOTO_PG_SVC{{"Service<br>[postgres]<br>(ClusterIP)"}}
            PHOTO_PG_DEPLOY(["Deployment<br>[postgres]"])

            PHOTO_PG_SVC -.-> PHOTO_PG_DEPLOY
        end

        subgraph "Immich Redis"
            PHOTO_REDIS_SVC{{"Service<br>[redis]<br>(ClusterIP)"}}
            PHOTO_REDIS_DEPLOY(["Deployment<br>[redis]"])

            PHOTO_REDIS_SVC -.-> PHOTO_REDIS_DEPLOY
        end

        PHOTO_DEPLOY -.-> PHOTO_PG_SVC
        PHOTO_DEPLOY -.-> PHOTO_REDIS_SVC
        PHOTO_DEPLOY -.-> PHOTO_ML_SVC
    end

    subgraph "Namespace: torrent"
        subgraph "Prowlarr"
            TOR_PROW_SVC{{"Service<br>[prowlarr]<br>(ClusterIP)"}}
            TOR_PROW_DEPLOY(["Deployment<br>[prowlarr]"])

            TOR_PROW_SVC -.-> TOR_PROW_DEPLOY
        end

        subgraph "FlareSolverr"
            TOR_FLARE_SVC{{"Service<br>[flaresolverr]<br>(ClusterIP)"}}
            TOR_FLARE_DEPLOY(["Deployment<br>[flaresolverr]"])

            TOR_FLARE_SVC -.-> TOR_FLARE_DEPLOY
        end

        subgraph "Radarr"
            TOR_RAD_SVC{{"Service<br>[radarr]<br>(ClusterIP)"}}
            TOR_RAD_DEPLOY(["Deployment<br>[radarr]"])

            TOR_RAD_SVC -.-> TOR_RAD_DEPLOY
        end

        subgraph "qBittorrent"
            TOR_QBIT_SVC{{"Service<br>[qbittorrent]<br>(ClusterIP)"}}
            TOR_QBIT_DEPLOY(["Deployment<br>[qbittorrent]"])

            TOR_QBIT_SVC -.-> TOR_QBIT_DEPLOY
        end

        TOR_PROW_DEPLOY -. "captchas" .-> TOR_FLARE_SVC
        TOR_PROW_DEPLOY -. "syncs" .-> TOR_RAD_SVC
        TOR_RAD_DEPLOY -. "downloads" .-> TOR_QBIT_SVC
    end

    %% Apply Colors
    class CF_TUNNEL cloudflare;
    class TRAEFIK_SVC traefik;
    class HEADLAMP_SVC,HEADLAMP_DEPLOY headlamp;
    class GRAF_SVC,GRAF_DEPLOY grafana;
    class PROM_SVC,PROM_DEPLOY prometheus;
    class TELE_SVC,TELE_DEPLOY telegraf;
    class AI_SVC,AI_DEPLOY ai;
    class AI_SEARX_SVC,AI_SEARX_DEPLOY searxng;
    class STREAMING_SVC,STREAMING_DEPLOY streaming;
    class API_SVC,API_DEPLOY api;
    class LLM_SVC,LLM_DEPLOY litellm;
    class LLM_PG_SVC,LLM_PG_DEPLOY,PHOTO_PG_SVC,PHOTO_PG_DEPLOY postgres;
    class PHOTO_SVC,PHOTO_DEPLOY,PHOTO_ML_SVC,PHOTO_ML_DEPLOY photos;
    class PHOTO_REDIS_SVC,PHOTO_REDIS_DEPLOY redis;
    class REG_SVC,REG_DEPLOY registry;
    class TOR_PROW_SVC,TOR_PROW_DEPLOY prowlarr;
    class TOR_FLARE_SVC,TOR_FLARE_DEPLOY flaresolverr;
    class TOR_RAD_SVC,TOR_RAD_DEPLOY radarr;
    class TOR_QBIT_SVC,TOR_QBIT_DEPLOY qbittorrent;
    class RESTARTER_CJ cronjob;
```

---

## Namespaces & Workloads

| Namespace | Service / Deployment | Ingress Host |
|---|---|---|
| **`kube-system`** | `cloudflared`<br>`traefik`<br>`traefik-metrics`<br>`pod-restarter`<br>`headlamp`<br>`registry` | `headlamp.marcodifrancesco.com` |
| **`ai`** | `open-webui`<br>`searxng` | `ai.marcodifrancesco.com` |
| **`dashboard`** | `grafana`<br>`prometheus`<br>`telegraf` | `dashboard.marcodifrancesco.com`<br>*(redirect: `grafana.`)* |
| **`streaming`** | `jellyfin` | `streaming.marcodifrancesco.com`<br>*(redirect: `film.`, `jellyfin.`)* |
| **`api`** | `api` | `api.marcodifrancesco.com/api`<br>*(backward compatibility: `finance.`)* |
| **`litellm`** | `litellm`<br>`postgres` | `litellm.marcodifrancesco.com` |
| **`photos`** | `immich-server`<br>`immich-machine-learning`<br>`postgres`<br>`redis` | `photos.marcodifrancesco.com`<br>*(redirect: `immich.`)* |
| **`torrent`** | `prowlarr`<br>`flaresolverr`<br>`radarr`<br>`qbittorrent` | `prowlarr.marcodifrancesco.com`<br>`radarr.marcodifrancesco.com`<br>`qbittorrent.marcodifrancesco.com` |

---

## Architecture Details

### Ingress & Network Flow
1. **Cloudflare Zero Trust**: Public requests to `*.marcodifrancesco.com` terminate on Cloudflare Edge and route through the in-cluster `cloudflared` tunnel deployment (`kube-system`) directly to the Traefik service (`http://traefik.kube-system.svc.cluster.local:80`).
2. **Traefik Ingress Controller**: Evaluates Kubernetes `Ingress` resources and routes traffic internally across namespace services.

### Nodes & Scheduling

| Node | Role | Arch | IP | Specs |
|---|---|---|---|---|
| **`pi5`** | Control plane | `arm64` | `192.168.1.101` | 4 cores, 8 GiB RAM, 64 GB SD + `/mnt/nvme` |
| **`gray`** | Worker | `amd64` | `192.168.1.102` | i7-6600U (4 threads), 32 GiB RAM, 1 TB SSD |

- **Pinned to `pi5`**: workloads using local storage and `cloudflared`.
- **Prefer `gray`, fall back to `pi5`**: stateless workloads (`searxng`, `redis`, `flaresolverr`, `pod-restarter`). Restart them to move back once `gray` returns.

### Persistent Storage
- Persistent volumes are backed by NVMe storage mounted on `/mnt/nvme` on `pi5`.
- Application configuration and runtime state reside in `/mnt/nvme/k8s/data/<namespace>/`.

### Resource Limits
- Every namespace enforces a baseline `LimitRange` standardizing default CPU/memory limits (`2 CPUs`, `2 GiB` RAM) and default requests (`100m CPU`, `128-256 MiB` RAM).

---

## Dashboards

### [Raspberry Dashboard](https://dashboard.marcodifrancesco.com/d/4DFTt9Wnk/raspberry)

<p align="center">
  <kbd>
    <a href="https://dashboard.marcodifrancesco.com/d/4DFTt9Wnk/raspberry">
      <img src="screenshot-dashboard-1.png" alt="Raspberry Dashboard" width="100%">
    </a>
  </kbd>
</p>

### [Uptime Monitor Dashboard](https://dashboard.marcodifrancesco.com/d/uptime-monitor/uptime-monitor)

<p align="center">
  <kbd>
    <a href="https://dashboard.marcodifrancesco.com/d/uptime-monitor/uptime-monitor">
      <img src="screenshot-dashboard-2.png" alt="Uptime Monitor Dashboard" width="100%">
    </a>
  </kbd>
</p>
