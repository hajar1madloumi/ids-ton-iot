[README.md](https://github.com/user-attachments/files/35560140/README.md)
# Intelligent Intrusion Detection System (IDS) on ToN-IoT

A machine-learning-based network intrusion detection system for Cloud/IoT environments, trained and evaluated on the **ToN-IoT Network** dataset. The project covers the full pipeline: data cleaning, exploratory analysis, feature selection, class-imbalance handling, model comparison, hyperparameter tuning, and a working IDS simulator that logs alerts with severity levels.

> Mini-project for the *Cloud Computing* module, Master in Artificial Intelligence and Cybersecurity (IAC), Sultan Moulay Slimane University, Béni Mellal (2025/2026).

## Results at a glance

| Metric (final model: tuned LightGBM, 38,095 test flows) | Score |
| --- | --- |
| Accuracy | 0.99 |
| F1-score (macro) | 0.97 |
| F1-score (weighted) | 0.99 |

The hardest class is **mitm** (man-in-the-middle, ~0.5% of the data): recall 0.89, precision 0.66.

## Dataset

- **ToN-IoT Network** subset (UNSW Canberra): 211,043 network flows, 44 features.
- 10 classes: `normal` + 9 attacks (`ddos`, `dos`, `injection`, `ransomware`, `scanning`, `xss`, `backdoor`, `password`, `mitm`).
- The dataset is **not included** in this repository because of its size. Download it from the [official ToN-IoT page](https://research.unsw.edu.au/projects/toniot-datasets) and place the CSV next to the notebook (update the path in the first cells if needed).

## Methodology

1. **Cleaning**: `-` placeholders (Zeek/Bro) converted to NaN; near-empty columns (SSL, HTTP MIME, DNS flags) dropped; `dns_query` turned into a binary `has_dns`; IP addresses dropped to avoid non-generalizable identifiers.
2. **Preprocessing**: one-hot encoding (`proto`, `conn_state`, `service`), `LabelEncoder` on the target, stratified 80/20 split, `StandardScaler` fitted on the training set only.
3. **Feature selection**: Random Forest importance, Mutual Information, SelectKBest and PCA compared. The **Random Forest top-20** won (macro F1 0.9683).
4. **Class imbalance**: SMOTE vs. random under-sampling vs. class weights. SMOTE was kept (applied to the training set only, after the split).
5. **Models compared**: Decision Tree, Random Forest, XGBoost, LightGBM, MLP (light deep learning) and SVM.
6. **Tuning**: `RandomizedSearchCV` on Random Forest, XGBoost and LightGBM. **LightGBM** was selected as the final model (macro F1 0.9664 after tuning, much faster to train than Random Forest).
7. **Validation fix**: cross-validation initially ran on SMOTE-resampled data and gave an inflated score due to leakage between folds. It was corrected with an `imblearn` pipeline that applies SMOTE only to the training part of each fold.

| Configuration | Macro F1 |
| --- | --- |
| All features + SMOTE (baseline) | 0.9683 |
| Selected features + SMOTE | 0.9663 |
| Selected features + under-sampling | 0.9361 |
| Selected features + class weights | 0.9695 |
| MLP | 0.9033 |
| Tuned LightGBM (final) | 0.9664 |

## IDS prototype

The trained pipeline is saved with `joblib` and reused by an IDS simulator:

```
raw flow -> cleaning / encoding / scaling -> model prediction -> normal: pass | attack: alert logged
```

Each alert records the timestamp, source/destination IP, predicted attack type, confidence probability, and a severity level (Critical / High / Medium / Low). On a simulated batch of 20 flows, 15 alerts were generated. The notebook also builds a supervision dashboard (alerts by attack type, by severity, and confidence distribution).

## Repository content

| File | Description |
| --- | --- |
| `mini_projet_ids.ipynb` | Full notebook (EDA, modeling, evaluation, IDS simulation, dashboard) |
| `best_model.pkl` | Final tuned LightGBM model |
| `scaler.pkl` | Fitted `StandardScaler` |
| `label_encoder.pkl` | Fitted `LabelEncoder` for the attack types |
| `selected_features.pkl` | The 20 selected features |
| `alerts.xls` | Example alert log produced by the simulator |
| `madloumi_repport_project.docx` | Full project report (in French) |

## Getting started

```bash
git clone https://github.com/hajar1madloumi/ids-ton-iot.git
cd ids-ton-iot
pip install -r requirements.txt
jupyter notebook mini_projet_ids.ipynb
```

## Limitations and future work

- The `mitm` class remains difficult (confusion mostly with `injection`).
- The simulator replays flows offline; real-time processing is not implemented.
- Planned directions: SIEM integration, deeper deep-learning models, and deployment on an OpenStack infrastructure.

## Author

**Hajar Madloumi**: Master's student in AI and Cybersecurity.
