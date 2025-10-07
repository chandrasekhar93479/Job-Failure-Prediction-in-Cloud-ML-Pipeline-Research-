# Job-Failure-Prediction-in-Cloud-ML-Pipeline-Research-

---

## 🤖 **Project 2 — Cloud Job Failure Prediction (ML Pipeline + Research)**  
📁 *Folder:* `Job-Failure-Prediction/`  

Save this file as **README.md**

```markdown
# 🤖 Cloud Job Failure Prediction using Machine Learning

## 📘 Overview
This project builds a **predictive machine learning model** to forecast **job failures in cloud environments** before they occur.  
It uses historical job logs, cleans and engineers features, and trains classification models (Random Forest, XGBoost) to achieve early-warning failure prediction for cloud systems.

---

## 🏭 Industry Context
In cloud computing, applications like data processing and ML training run as scheduled jobs.  
Failures due to resource limits, software bugs, or network issues cause:
- SLA violations  
- Resource wastage  
- Downtime and business loss  

The goal → **predict failures before they happen** for proactive mitigation.

---

## 🎯 Objectives
- Clean and prepare job logs (dataset with 26 columns).  
- Engineer failure-relevant features (retention time, duration, throughput, server type).  
- Train and evaluate ML models (Random Forest, Logistic Regression).  
- Analyze feature importance for explainability.  
- Compare results with state-of-the-art research (Bi-LSTM vs RF).  

---

## 📂 Dataset & Cleaning Process
**Files:** `Joblogs.csv`, `Joblogs_balanced.csv`, `Cleaned_Joblogs__26__columns.csv`  

Refer to 📄 *Dataset Cleaning Report.pdf* for details.

✅ **Kept Columns (Examples):**
- `valuesdurationsecondavg`, `valuessuccess_countsum`, `valuesfailure_countsum`  
- `properties_server`, `properties_client`, `properties_status`  
- `properties_workflow`, `properties_policy`, `properties_plugin_name`

❌ **Removed Columns:** High missing values / no predictive power (e.g., `job_id`, `proxy`, `workflow_job_id`)

---

## ⚙️ ML Pipeline
1. 📊 EDA → Outliers, Missing Values, Distributions  
2. ⚙️ Feature Engineering → Derived metrics (duration, throughput, retention)  
3. 🧮 Encoding → Label/One-Hot for categorical features  
4. 📏 Scaling → Standard Scaler for uniform feature distribution  
5. 🤖 Model Training → Random Forest Classifier  
6. 📈 Model Evaluation → Confusion Matrix, Classification Report  

---

## 📊 Model Performance
| Metric | Score |
|:--|--:|
| Accuracy | 92 – 95 % |
| Precision | 0.96 |
| Recall | 0.94 |
| F1 Score | 0.95 |

**Confusion Matrix**
| | Pred: Success | Pred: Fail |
|--|--|--|
| Actual Success | TN = 870 | FP = 55 |
| Actual Fail | FN = 60 | TP = 1015 |

---

## 💡 Insights from Feature Importance
Top predictors of failures:
1. `valuesdurationsecondavg` (very long duration → likely failure)  
2. `valuesretentionsecondavg` (abnormal retention)  
3. `valuessize_bmax` (high I/O stress)  
4. `properties_plugin_name` (specific plugins error-prone)  
5. `properties_server` (server-specific pattern failures)

---

## 🧠 Research Comparison
| Aspect | Paper 1 (Bi-LSTM) | Paper 2 (Random Forest + Scheduler) | This Project |
|:--|:--|:--|:--|
| Dataset | Google Cluster Trace | Google + Amazon EMR | Internal Joblogs |
| Method | Bi-LSTM (Deep Learning) | Random Forest (Stat+ML) | Random Forest with Feature Importance |
| Accuracy | 93 % (task), 87 % (job) | 97.4 % | 94 % |
| Advantage | Sequence awareness | Scheduler integration | Balanced ML pipeline + Explainability |
| Novelty | Real-time prediction | Scheduler feedback loop | Explainable feature importance + EDA pipeline |

---

## 🧰 Tools Used
- **Python:** Pandas, NumPy, Scikit-learn, Matplotlib  
- **Jupyter Notebook:** Model Training & Visualization  
- **Excel / PDF Reports:** Dataset summary & cleaning report  

---

## 🚀 How to Run
```bash
git clone https://github.com/<your-username>/Job-Failure-Prediction.git
cd Job-Failure-Prediction
pip install -r requirements.txt
