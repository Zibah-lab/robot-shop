# Runbook: `RobotShopAvailabilitySLOBreach`

**Alert Name:** `RobotShopAvailabilitySLOBreach`  
**Severity:** Critical (Page / Slack Alert)  
**Target Response Time:** < 5 minutes  

---

## Step 1: Acknowledge & Assess Blast Radius (Minute 0–2)

1. Open the **Grafana RED Dashboard** (`Robot Shop - RED Metrics` from `observability/dashboards/robot-shop-red.json`).
2. Identify which of the 4 core services (`web`, `catalogue`, `cart`, `payment`) shows a drop in **Request Rate (RPS)** or a spike in **Error Rate (5xx %)** / **p95 Latency**.
3. Check pod health and recent cluster events:
   ```bash
   kubectl get pods -n robot-shop
   kubectl get events -n robot-shop --sort-by='.lastTimestamp' | tail -n 20
   ```

---

## Step 2: Mitigate First (Minute 2–5)

*Rule: Restore service availability before deep-diving into root cause.*

* **Scenario A: Bad Helm Deployment / Config Change (`CrashLoopBackOff`, `ImagePullBackOff`, `Error`)**
  Roll back immediately to the last known good revision:
  ```bash
  helm history robot-shop -n robot-shop
  helm rollback robot-shop <PREVIOUS_REVISION> -n robot-shop
  ```
* **Scenario B: Hung Process / Memory Leak (`OOMKilled` or High Latency)**
  Restart the affected deployment and scale replicas:
  ```bash
  kubectl rollout restart deployment/<service-name> -n robot-shop
  kubectl scale deployment/<service-name> -n robot-shop --replicas=3
  ```
* **Scenario C: Missing/Corrupted Environment Variable or Broken Dependency**
  Restore chart defaults:
  ```bash
  helm upgrade robot-shop ./K8s/helm -n robot-shop --reset-values
  ```

---

## Step 3: Pinpoint Root Cause via Logs & Traces (Post-Mitigation)

1. **Query Loki in Grafana Explore (`http://loki:3100`):**
   ```logql
   {namespace="robot-shop", app="<failing-service>"} |~ "(?i)error|exception|fatal|timeout"
   ```
   Or check all 4 core services together:
   ```logql
   {namespace="robot-shop", app=~"web|catalogue|cart|payment"} |~ "(?i)error|exception|fail"
   ```

2. **Query Jaeger UI:**
   ```bash
   kubectl port-forward svc/jaeger-query -n monitoring 16686:16686
   ```
   - Open `http://localhost:16686`
   - Select Service: `payment` (or `<failing-service>`)
   - Filter by Tag: `error=true`
   - Inspect the failing span to see which downstream dependency (`mysql`, `mongodb`, `redis`, `rabbitmq`, or external `PAYMENT_GATEWAY`) or code path failed.

---

## Step 4: Follow-Up

Once service availability is stable above `99.5%`, fill out and commit [`docs/postmortem.md`](postmortem.md).
