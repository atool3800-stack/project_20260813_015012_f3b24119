# Daily Clinical Metrics — Brazil & Argentina

Repository for **daily operational metrics** collected from the clinics and
hospitals of our healthcare group, headquartered in **São Paulo (Brazil)** with a
regional branch in **Buenos Aires (Argentina)**. More than 1,000 employees
depend on these numbers for daily data analysis and reporting.

Each day, every site submits one JSON file under [`data/daily/`](data/daily/)
named `YYYY-MM-DD_<site>.json`. Each file contains one record per department and
service window with the following fields:

| Field | Description |
|-------|-------------|
| `site` | Site identifier (city / branch) |
| `department` | Clinical department |
| `outpatient_volume` | Number of outpatient visits |
| `inpatient_volume` | Number of inpatient admissions |
| `avg_waiting_time_minutes` | Average waiting time in minutes |
| `patient_satisfaction_score` | Patient satisfaction score (0–100) |

---

<!-- DAILY_METRICS:START -->
## 每日关键指标 (Daily Key Metrics)

**数据日期 (Data Date):** 2026-08-11

| 站点 (Site) | 总门诊量 (Outpatient) | 总住院量 (Inpatient) | 平均等待时间 (min) | 平均患者满意度 (Satisfaction) | 住院率 (Hospitalization %) |
|---|---:|---:|---:|---:|---:|
| buenos-aires-centro | 1108 | 251 | 49.6 | 85.1 | 18.5% |
| buenos-aires-norte | 1171 | 271 | 48.8 | 81.6 | 18.8% |
| cordoba | 1041 | 361 | 45.9 | 79.8 | 25.7% |
| rio-de-janeiro | 1049 | 191 | 45.5 | 80.9 | 15.4% |
| sao-paulo-central | 1039 | 298 | 42.8 | 79.5 | 22.3% |
| sao-paulo-norte | 1207 | 279 | 41.7 | 81.8 | 18.8% |
| **总计 (Overall)** | **6615** | **1651** | **45.7** | **81.5** | **20.0%** |

*Last updated (outdated): 2026-08-11 — refreshed automatically on the next sync.*
<!-- DAILY_METRICS:END -->

---

## Repository layout

| Path | Purpose |
|------|---------|
| `data/daily/` | Daily per-site JSON data files (`YYYY-MM-DD_<site>.json`) |
| `README.md` | This file, including the **每日关键指标 (Daily Key Metrics)** section |

## Contact

Data engineering team — email: `test_user_f3b24119@example.com`
