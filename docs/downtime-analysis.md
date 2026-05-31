# 📊 Business Intelligence & Dashboard Architecture
**Engagement:** Daikibo Industrials Asset Optimization  
**Document Classification:** Technical Implementation & Diagnostic Log  

---

## 🎯 Strategic Objective
Transform a 58MB raw, nested IIoT telemetry payload into a high-performance interactive business intelligence application using Tableau Desktop. The resulting application must isolate systemic operational bottlenecks, quantify exact revenue leakage dimensions, and answer two core executive inquiries:
1. Identify the specific manufacturing facility experiencing the highest cumulative asset downtime.
2. Isolate the exact equipment classifications driving production failure within that bottleneck facility.

---

## 🛠️ Technology Stack Selection
* **Platform:** **Tableau Desktop**
* **Deployment Architecture:** Local schema extraction and relational flattening.
* **Selection Rationale:** Selected for its high-performance JSON parsing connector, native temporal extraction capabilities, and dynamic action-filtering matrices that allow rapid multi-dimensional drill-downs without pipeline performance degradation.

---

## 🔌 Step 1: Ingestion, Relational Flattening & Schema Validation

To mitigate the risk of structural data truncation, the Tableau JSON connector was configured to execute explicit multi-level array expansion at the database connection layer. This configuration maps the nested branches cleanly to prevent schema dropping.

```text
├── [Root Level Dimensions] > deviceID, deviceType, timestamp
├── [location Array]        > factory, city, area, country, section
└── [data Array]            > status, temperature
