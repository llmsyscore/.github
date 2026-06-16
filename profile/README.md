<div align="center">

<img src="assets/logo-badge.svg" width="116" alt="LLM Systems Manager logo" />

# LLM Systems Manager

### Observability &amp; control for self-hosted LLM inference fleets

<p>
  <img src="https://img.shields.io/badge/Python-3.11+-5b7cfa?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-backend-4257b0?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/InfluxDB-metrics-2f3d80?style=flat-square&logo=influxdb&logoColor=white" alt="InfluxDB" />
  <img src="https://img.shields.io/badge/SQLite-state-2f3d80?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/systemd-services-4257b0?style=flat-square&logo=linux&logoColor=white" alt="systemd" />
</p>

</div>

---

**LLM Systems Manager** is a self-hosted control plane for the machines that run your models. It watches every inference host in real time, raises alarms before small problems become outages, and gives operators a single dashboard to start, stop, upgrade, and tune the stack — without SSH-ing into a fleet of boxes.

## What it does

- **Live observability** — per-host metrics (CPU, memory, GPU, throughput, inference state) streamed to a real-time dashboard over SSE.
- **Alarm engine** — threshold, rate-of-change, z-score, moving-average and percentile rules with auto-resolve, quiet hours, and multi-channel notifications.
- **Fleet control** — manage inference backends (llama.cpp, LM Studio) and system services from one place: status, restarts, model loads, and guided upgrades.
- **Agent-based** — a lightweight agent on each host reports telemetry and executes authorized control actions; the manager keeps the source of truth.
- **History that lasts** — metrics persist to InfluxDB with tiered downsampling, so a 30-day chart is as fast as the last hour.

## Architecture

| Component | Role |
|-----------|------|
| **Manager** | Flask backend + dashboard. Auth, fleet state, control actions, live streams. |
| **Alarm Engine** | Independent service that evaluates rules against the metric stream and dispatches notifications. |
| **Agent** | Runs on each inference host. Collects metrics, reports state, performs authorized control. |

Metrics flow **Agent → Manager → InfluxDB**; rules run in the **Alarm Engine**; operators drive everything from the **dashboard**.

## Repositories

- **[llm-systems-manager](https://github.com/llmsyscore/llm-systems-manager)** — manager, alarm engine, and agent for the full observability &amp; control stack.

---

<div align="center">
<sub>Built for operators who run their own models. · <code>llmsyscore</code></sub>
</div>
