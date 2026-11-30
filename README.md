<h1 align="center">Michelle Messer</h1>

<p align="center">
  <b>Data Science</b> · M.S. Data Science, UNC Wilmington (Dec 2026) · Wilmington, NC
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/michellemesser"><img src="https://img.shields.io/badge/LinkedIn-michellemesser-0F4C5C?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:m.messer.1243@gmail.com"><img src="https://img.shields.io/badge/Email-m.messer.1243@gmail.com-1A7F8E?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/SAS-0766D1" alt="SAS">
  <img src="https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white" alt="R">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white" alt="Databricks">
  <img src="https://img.shields.io/badge/Tableau-E97627?logo=tableau&logoColor=white" alt="Tableau">
  <img src="https://img.shields.io/badge/Azure_ML-0078D4?logo=microsoftazure&logoColor=white" alt="Azure ML">
</p>

I'm finishing my M.S. in Data Science at UNC Wilmington, with a background in psychology research. I'm most interested in **healthcare data science** and **risk modeling**: finding the signal in messy, real-world data and explaining it in a way people can act on.

---

## Featured project: Finding Unusual Medicare Prescribers

<a href="https://github.com/medicare-anomaly-lab/medicare-prescriber-anomaly-detection"><img src="https://raw.githubusercontent.com/medicare-anomaly-lab/medicare-prescriber-anomaly-detection/main/assets/banner.png" alt="Finding Unusual Medicare Prescribers" width="100%"></a>

**Can public Medicare prescribing data point to prescribers who later get banned from Medicare?** We trained an unsupervised model on North Carolina Medicare Part D data (2019 to 2021, 31K prescribers) with no fraud labels, then tested it against OIG exclusions issued from 2022 on, which the model never saw.

| | Result |
|---|---|
| AUC, all later exclusions | **0.633** (p = 0.015) |
| AUC, fraud and drug convictions | **0.673** (p = 0.019) |
| Lift in the model's top 10% | **2.3x** more likely to be excluded later |

- Peer-adjusted features: each prescriber is compared only to the same specialty and year, with Huber regression removing patient mix (risk score, age, rural)
- Isolation Forest flags the most unusual 1%, and SHAP explains why each one was flagged
- Automated Databricks job reruns the validation every month as OIG adds exclusions, feeding a live Tableau dashboard
- No prescriber names, NPIs, or locations published

<p>
  <a href="https://github.com/medicare-anomaly-lab/medicare-prescriber-anomaly-detection"><img src="https://img.shields.io/badge/Repository-GitHub-0F4C5C?style=for-the-badge&logo=github&logoColor=white" alt="Repository"></a>
  <a href="https://public.tableau.com/app/profile/michelle.messer2966/viz/MedicarePartDPrescriberAnomalyDetection/Results"><img src="https://img.shields.io/badge/Live_dashboard-Tableau_Public-1A7F8E?style=for-the-badge&logo=tableau&logoColor=white" alt="Live dashboard"></a>
  <a href="https://github.com/medicare-anomaly-lab/medicare-prescriber-anomaly-detection/blob/main/report/Final_Report.pdf"><img src="https://img.shields.io/badge/Final_report-PDF-E76F51?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Final report"></a>
</p>

Built with Jacob Woodard.

---

## Other projects

| Project | What it does | Stack |
|---|---|---|
| [Alzheimer's MRI Classifier](https://github.com/mmesser2403/CNN-Dementia-Classification) | CNN that classifies brain MRIs as healthy vs. mild dementia. **89% test accuracy, 0.96 AUC** | TensorFlow · Keras · CNNs |
| [ExperimentAI: Research Design Agent](https://github.com/mmesser2403/Research-Design-Agent) | Turns a plain-English hypothesis into a full experiment design: variables, statistical test, power analysis, confounds, and live PubMed citations | Python · Azure OpenAI (GPT-4o) · Streamlit · NCBI API |
| [App Review Sentiment Pipeline](https://github.com/mmesser2403/app-review-sentiment-pipeline) | Team project classifying 22K app store reviews by sentiment. **92.7% accuracy**, plus a stakeholder dashboard ([live site](https://mmesser2403.github.io/app-review-sentiment-pipeline/)) | Azure ML · Python · GitHub Pages |
| [Graduation Rate Regression (SAS)](https://github.com/mmesser2403/SAS-regression-project) | Linear and logistic models predicting graduation outcomes for 1,252 U.S. colleges. **Adj R² = 0.70, c-statistic = 0.91** | SAS · IPEDS |
| [Fatigue & Gait Honors Thesis](https://github.com/mmesser2403/Honors-Thesis---The-Impact-of-Physical-Fatigue-on-Gait-Metrics) | My own IRB-approved study on how workout fatigue changes gait, aimed at separating fatigue from concussion signs. Presented at APS 2024 | SPSS · Jamovi · study design |

---

## Experience

- **Live Oak Bank**, Graduate Practicum: SBA loan portfolio risk analytics
- **Predicate AI Labs**, ML Intern: machine learning on de-identified medical data
- **UNC Wilmington**, Graduate Assistant, AI Software Engineering: planning a research collaboration platform for a 13-university alliance
- **UNC Wilmington Graduate School**, Graduate Assistant, Marketing

---

## Skills

**Languages:** Python (pandas, NumPy, Matplotlib, Seaborn) · SQL · SAS · R · SPSS  
**ML / AI:** scikit-learn · TensorFlow · PyTorch · CNNs · NLP · anomaly detection (Isolation Forest, LOF) · SHAP · survival analysis · LLM agents  
**Tools:** Tableau · Databricks · Azure ML · MLflow · Streamlit · Jupyter · Git/GitHub  
**Spoken:** English (native) · German (native) · Spanish (working)

---

## Education

- **M.S. Data Science**, UNC Wilmington, *Expected Dec 2026* · GPA 4.0
- **B.A. Psychology, Summa Cum Laude**, UNC Wilmington, *Dec 2024* · GPA 3.92
