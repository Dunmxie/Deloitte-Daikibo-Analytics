# ⚖️ Forensic Compensation Equity Analysis
**Engagement:** Daikibo Industrials Corporate Governance Review  
**Document Classification:** Regulatory Compliance & Payroll Audit Log  

---

## 🎯 Strategic Objective
Execute a rigorous forensic compensation audit over global workforce payroll distributions across four international manufacturing facilities. By implementing a standardized risk-classification framework over raw equity metrics, this stream isolates systemic compensation disparities, quantifies statutory compliance exposure, and provides executive leadership with an actionable roadmap to mitigate severe cultural and litigation liabilities.

---

## 📋 Context & Methodology
Following internal employee escalations regarding structural gender-based salary disparities, corporate governance teams deployed a forensic algorithm to map compensation variance across every job tier. 

* **The Variance Index:** The algorithm outputs an equity metric ranging from **-100 to +100**. 
* **Metric Vector Direction:** A score of **0** represents absolute gender pay parity. Negative values isolate female under-compensation relative to male peers in identical roles; positive values indicate female over-compensation.

---

## 📊 Audit Dataset Inventory

| Structural Property | Audit Specification |
| :--- | :--- |
| **Data Origin Layer** | Daikibo Forensic Technology & Compensation Committee Core |
| **File Format / Architecture** | Microsoft Excel Worksheets (`.xlsx`) |
| **Data Columns** | `Factory`, `Job Role`, `Equality Score`, `Equality Class` |
| **Audit Coverage** | 4 Geographic Operating Hubs |
| **Granularity Depth** | Up to 11 Professional Hierarchy Tiers per Facility |
| **Statistical Range** | Continuous integer index from -100 to +100 |

---

## 🛠️ Risk-Classification Framework

To prevent compilation faults or index fragmentation when evaluating negative variance parameters, a nested conditional execution architecture was deployed.

| Risk Classification | Index Boundary Condition | Regulatory & Operational Meaning |
| :--- | :---: | :--- |
| 🟢 **Fair** | `Score > -10 AND < +10` | Statistically acceptable pay parity; baseline compliance achieved. |
| 🟡 **Unfair** | `Score ≤ -10 AND > -20`<br>—OR—<br>`Score ≥ +10 AND < +20` | Meaningful financial disparity; targeted remediation required. |
| 🔴 **Highly Discriminative** | `Score ≤ -20 OR ≥ +20` | Severe compliance deviation; immediate litigation liability and exposure. |

> 🧠 **Boundary Logic Validation:** Case constraints confirm that boundary thresholds are exclusive. A metric tracking at exactly `-10` fails acceptable parity and registers as `Unfair`. 

### Excel Audit Formula Applied to Population:
```excel
=IF(AND(C2>-10, C2<10), "Fair", IF(OR(C2<=-20, C2>=20), "Highly Discriminative", "Unfair"))
