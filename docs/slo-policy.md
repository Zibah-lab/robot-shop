# Service Level Objective (SLO) & Error Budget Policy

**Service:** Stan's Robot Shop (`web`, `catalogue`, `cart`, `payment`)  
**Owner:** Zibah-lab SRE Team  
**Namespace:** `robot-shop`

## 1. Service Level Indicator (SLI)

We measure **Availability** as the proportion of valid HTTP requests served without server-side errors (`HTTP Status < 500`):

$$\text{Availability SLI} = \frac{\sum \text{HTTP Requests (status} \notin 5xx\text{)}}{\sum \text{Total HTTP Requests}} \times 100$$

## 2. Service Level Objective (SLO)

* **Target:** `99.5%` successful non-5xx requests across `web`, `catalogue`, `cart`, and `payment`.
* **Compliance Window:** Rolling 7-day period.
* **Alert Threshold:** `RobotShopAvailabilitySLOBreach` fires when 5-minute rolling availability drops below `99.5%`.

## 3. Error Budget

* **Allowed Failure Rate:** `0.5%` of total requests per 7-day window.
* **Time Equivalent:** Up to `50.4 minutes` of total downtime (or equivalent partial 5xx degradation) per 7-day window.

## 4. Error Budget Policy & Operational Actions

* **Budget > 50% Remaining (Normal Operations):** Feature deployments and normal release velocity continue.
* **Budget < 25% Remaining (Warning):** Alert fires to Slack (`#devops-alerts`). Require peer review on all Helm, dependency, and infrastructure changes.
* **Budget Exhausted (0% Remaining):**
  1. Freeze all non-reliability deployments immediately.
  2. Roll back the latest faulty release via `helm rollback robot-shop <PREVIOUS_REVISION> -n robot-shop`.
  3. Dedicate 100% of engineering time to stability fixes and completing the [Blameless Postmortem](postmortem.md).
