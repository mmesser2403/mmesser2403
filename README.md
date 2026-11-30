# Hi, I'm Michelle 👋

I'm finishing my **M.S. in Data Science at UNC Wilmington** (Analytics & Machine Learning, Dec 2026). My background is in psychology research, and I'm most interested in **healthcare data science** and **risk modeling**: finding the signal in messy, real-world data and explaining it in a way people can act on.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-michellemesser-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/michellemesser)
[![Email](https://img.shields.io/badge/Email-m.messer.1243%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:m.messer.1243@gmail.com)
![Location](https://img.shields.io/badge/Wilmington%2C%20NC-555?style=flat&logo=googlemaps&logoColor=white)

---

## ⭐ Featured: Finding Unusual Medicare Prescribers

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

`Python` `Databricks` `scikit-learn` `SHAP` `Tableau` `CMS Part D` `OIG LEIE`

**[Repo](https://github.com/medicare-anomaly-lab/medicare-prescriber-anomaly-detection)** · **[Live dashboard](https://public.tableau.com/app/profile/michelle.messer2966/viz/MedicarePartDPrescriberAnomalyDetection/Results)** · **[Final report](https://github.com/medicare-anomaly-lab/medicare-prescriber-anomaly-detection/blob/main/report/Final_Report.pdf)** · built with Jacob Woodard

---

## 📌 More projects

| Project | What it does | Stack |
|---|---|---|
| [Alzheimer's MRI Classifier](https://github.com/mmesser2403/CNN-Dementia-Classification) | CNN that classifies brain MRIs as healthy vs. mild dementia. **89% test accuracy, 0.96 AUC** | TensorFlow · Keras · CNNs |
| [ExperimentAI: Research Design Agent](https://github.com/mmesser2403/Research-Design-Agent) | Turns a plain-English hypothesis into a full experiment design: variables, statistical test, power analysis, confounds, and live PubMed citations | Python · Azure OpenAI (GPT-4o) · Streamlit · NCBI API |
| [App Review Sentiment Pipeline](https://github.com/mmesser2403/app-review-sentiment-pipeline) | Team project classifying 22K app store reviews by sentiment. **92.7% accuracy**, plus a stakeholder dashboard ([live site](https://mmesser2403.github.io/app-review-sentiment-pipeline/)) | Azure ML · Python · GitHub Pages |
| [Graduation Rate Regression (SAS)](https://github.com/mmesser2403/SAS-regression-project) | Linear and logistic models predicting graduation outcomes for 1,252 U.S. colleges. **Adj R² = 0.70, c-statistic = 0.91** | SAS · IPEDS |
| [Fatigue & Gait Honors Thesis](https://github.com/mmesser2403/Honors-Thesis---The-Impact-of-Physical-Fatigue-on-Gait-Metrics) | My own IRB-approved study on how workout fatigue changes gait, aimed at separating fatigue from concussion signs. Presented at APS 2024 | SPSS · Jamovi · study design |

---

## 💼 Experience

- **Live Oak Bank**, Graduate Practicum: SBA loan portfolio risk analytics
- **Predicate AI Labs**, ML Intern: machine learning on de-identified medical data
- **UNC Wilmington**, Graduate Assistant, AI Software Engineering: planning a research collaboration platform for a 13-university alliance
- **UNC Wilmington Graduate School**, Graduate Assistant, Marketing

---

## 🛠 Skills

**Languages:** Python (pandas, NumPy, Matplotlib, Seaborn) · SQL · SAS · R · SPSS  
**ML / AI:** scikit-learn · TensorFlow · PyTorch · CNNs · NLP · anomaly detection (Isolation Forest, LOF) · SHAP · survival analysis · LLM agents  
**Tools:** Tableau · Databricks · Azure ML · MLflow · Streamlit · Jupyter · Git/GitHub  
**Spoken:** English (native) · German (native) · Spanish (working)

---

## 🎓 Education

- **M.S. Data Science**, UNC Wilmington, *Expected Dec 2026* · GPA 4.0
- **B.A. Psychology, Summa Cum Laude**, UNC Wilmington, *Dec 2024* · GPA 3.92
