# Architecture Diagram — Stan's Robot Shop & Observability Stack (Capstone 2)

```mermaid
flowchart TB
    subgraph LoadGen["Traffic & Application (Namespace: robot-shop)"]
        Load["load-gen (Locust)"] -->|HTTP Traffic| Web["web (NGINX :8080)"]
        Web --> Catalogue["catalogue (Node.js :8080)"]
        Web --> Cart["cart (Node.js :8080)"]
        Web --> User["user (Node.js :8080)"]
        Web --> Shipping["shipping (Java :8080)"]
        Web --> Payment["payment (Python :8080)"]
        Web --> Ratings["ratings (PHP :80)"]
        Catalogue --> Mongo[("mongodb")]
        User --> Mongo
        Cart --> Redis[("redis")]
        Shipping --> MySQL[("mysql")]
        Ratings --> MySQL
        Payment --> RabbitMQ[("rabbitmq")]
        RabbitMQ --> Dispatch["dispatch (Go)"]
    end

    subgraph ObsNS["Observability & Alerting (Namespace: monitoring)"]
        Prom["Prometheus"] -->|Scrapes /metrics| Web
        Prom -->|Scrapes /metrics| Catalogue
        Prom -->|Scrapes /metrics| Cart
        Prom -->|Scrapes /metrics| Payment
        FB["Fluent Bit DaemonSet"] -->|Ships Container Logs| Loki["Loki"]
        Payment -->|OTLP gRPC :4317| OTel["OTel Collector"]
        OTel -->|OTLP Traces| Jaeger["Jaeger UI (:16686)"]
        Prom --> Grafana["Grafana (RED Dashboard)"]
        Loki --> Grafana
        Prom -->|PrometheusRule: RobotShopAvailabilitySLOBreach| AM["Alertmanager"]
        AM -->|Slack Webhook via K8s Secret + Runbook Link| Slack["Slack (#devops-alerts)"]
    end
```
