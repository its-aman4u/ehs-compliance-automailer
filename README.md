<div align="center">
  <h1>🚨 EHS Compliance Automailer Engine</h1>
  <p><strong>Safety Analytics, Anomaly Detection, and HTML Report Rendering</strong></p>

  ![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2Fits-aman4u%2Fehs-compliance-automailer&count_bg=%2379C83D&title_bg=%23555555&icon=&icon_color=%23E7E7E7&title=repository+views&edge_flat=false)
  ![License](https://img.shields.io/badge/License-Proprietary-blue)
  ![Python](https://img.shields.io/badge/Language-Python%203.12-3776AB?logo=python&logoColor=white)
  ![HTML5](https://img.shields.io/badge/Rendering-HTML5%20%7C%20Jinja2-E34F26?logo=html5&logoColor=white)

  <br />
</div>

## 📖 Executive Summary
Environment, Health, and Safety (EHS) compliance across dozens of industrial sites requires constant monitoring. Relying on manual Excel reporting leads to delayed interventions and potential safety hazards.

This repository contains the core **Python Analytical Engine and HTML Rendering Logic** for a fully automated EHS reporting system. The script calculates site-by-site safety scores, detects anomalies (e.g., missed fire extinguisher checks), and compiles the findings into beautifully formatted HTML emails for regional directors.

*(Note: All sensitive database connection strings, employee PII, and internal server credentials have been stripped from this codebase. Only the analytical parsing logic and HTML templating structures remain.)*

---

## ⚙️ Core Technical Features

### 1. The Anomaly Detection Engine
Located in `src/analyse/anomaly.py`, the engine calculates deviations from safety baselines. It flags missing daily safety checks and highlights fulfillment centers (FCs) that are dropping below acceptable compliance thresholds.

### 2. The HTML/Jinja Rendering Pipeline
Located in `src/report/renderer.py`, the system doesn't just send raw `.csv` dumps. It uses Python to dynamically render dataframes into stylized HTML templates. 
- **Dynamic CSS:** Cells containing severe safety violations are automatically styled with red backgrounds.
- **Responsive Tables:** The HTML emails render perfectly on both desktop Outlook clients and mobile devices, ensuring Directors can review safety metrics on the go.

### 3. Automated Dispatch
Located in `src/report/mailer.py`, the dispatch system connects directly to corporate SMTP servers, routing specific facility reports to the correct regional safety officers without manual intervention.

---

## 📂 Codebase Structure
- **`/src/analyse`**: Contains the logic for aggregating scores and detecting compliance anomalies.
- **`/src/report`**: Contains the HTML rendering logic, email templating, and SMTP dispatchers.

---

## ⚖️ License & Usage (Strictly Non-Commercial)

This analytical codebase is provided for **educational and portfolio evaluation purposes only**. 

**Commercial use, redistribution, or reproduction of this automation logic is strictly prohibited** without explicit, written approval from the author. 

Please see the [LICENSE](LICENSE) file for complete details.

---
<div align="center">
  <i>Analytics Engine by <b>Aman Singh</b> (Data Engineer & Python Automation Specialist)</i>
</div>
