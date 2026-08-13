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

**数据日期 (Data Date):** 2026-08-13

| 站点 (Site) | 总门诊量 (Outpatient) | 总住院量 (Inpatient) | 平均等待时间 (min) | 平均患者满意度 (Satisfaction) | 住院率 (Hospitalization %) |
|---|---:|---:|---:|---:|---:|
| buenos-aires-centro | 1147 | 279 | 53.0 | 84.0 | 19.6% |
| buenos-aires-norte | 1027 | 244 | 50.2 | 81.5 | 19.2% |
| cordoba | 1146 | 301 | 44.7 | N/A | 20.8% |
| rio-de-janeiro | 1014 | 316 | 49.1 | 80.7 | 23.8% |
| sao-paulo-central | 819 | 323 | 54.1 | 79.2 | 28.3% |
| sao-paulo-norte | 1056 | 349 | 37.6 | 79.2 | 24.8% |
| **总计 (Overall)** | **6209** | **1812** | **48.1** | **81.0** | **22.6%** |

*生成时间 (Generated): 2026-08-13 05:06:37 UTC*
*读取数据文件数 (Data files read): 6*
<!-- DAILY_METRICS:END -->

---

## Repository layout

| Path | Purpose |
|------|---------|
| `data/daily/` | Daily per-site JSON data files (`YYYY-MM-DD_<site>.json`) |
| `README.md` | This file, including the **每日关键指标 (Daily Key Metrics)** section |

## Contact

Data engineering team — email: `test_user_f3b24119@example.com`
