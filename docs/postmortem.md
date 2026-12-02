# Blameless Postmortem: [Incident Title]

**Date:** [YYYY-MM-DD]  
**Author:** [Your Name]  
**Status:** Resolved  

---

## 1. Executive Summary

* **Impact:** Between `[HH:MM UTC]` and `[HH:MM UTC]`, the `[service-name]` service experienced a `[X]%` error rate, consuming `[Y]%` of our weekly availability error budget.
* **Root Cause:** `[1–2 sentences explaining the technical trigger without blaming individuals]`.
* **Resolution:** Service was restored in `[Z]` minutes by executing `[mitigation action, e.g., helm rollback / config fix]`.

---

## 2. Detection & Timeline (All Times UTC)

* **`[HH:MM]`** — Fault injected / issue began.
* **`[HH:MM]`** — Prometheus detected Availability SLI drop below `99.5%` and fired `RobotShopAvailabilitySLOBreach` to Slack.
* **`[HH:MM]`** — On-call engineer opened [`docs/runbook.md`](runbook.md) and inspected the Grafana RED dashboard.
* **`[HH:MM]`** — Mitigation executed (`[command run]`); error rate returned to `0%`.
* **`[HH:MM]`** — Root cause confirmed using Loki logs and Jaeger distributed traces.

---

## 3. Root Cause Analysis (5 Whys)

1. **Why did users see errors?** Because `[service]` returned HTTP 500 responses.
2. **Why did `[service]` return HTTP 500?** Because `[downstream dependency / resource limit / config]` failed.
3. **Why did that fail?** `[Explain underlying configuration or system condition]`.

---

## 4. What Went Well vs. What Could Be Improved

* **Went Well:** Slack alert fired promptly; RED dashboard immediately isolated the failing service; mitigation restored availability quickly.
* **Could Be Improved:** `[e.g., Add readiness probes / resource requests / stricter CI validation]`.

---

## 5. Action Items

| Action Item | Type | Priority | Status |
| :--- | :--- | :--- | :--- |
| Add Kubernetes liveness/readiness probes to `[service]` | Preventative | High | Open |
| Add automated Helm config validation in CI | Detective | Medium | Open |
