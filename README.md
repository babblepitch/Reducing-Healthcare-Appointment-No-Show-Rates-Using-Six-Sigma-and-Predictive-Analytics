# Reducing-Healthcare-Appointment-No-Show-Rates-Using-Six-Sigma-and-Predictive-Analytics

Outpatient appointment no-shows reduce hospital efficiency, waste clinical capacity, and increase waiting times. This project applies the Six Sigma DMAIC framework combined with predictive modeling to identify drivers of no-shows and simulate operational interventions.

Using 110,521 appointment records, the analysis demonstrates how risk-based scheduling can improve attendance rates and generate measurable financial impact.

**Business Problem**

Baseline no-show rate: 20.19%
Missed appointments create:
•	Idle clinician time
•	Longer waiting lists
•	Reduced service accessibility
•	Revenue leakage

**Objective:**

Develop a validated, data-driven strategy to reduce no-show rates through predictive risk modeling and process redesign.

**Data Source**: 

Kaggle Medical Appointment No-Show Dataset
Records analyzed: 110,521
Key features used:
•	Waiting days between booking and appointment
•	SMS reminder status
•	Patient age
•	Weekend flag
•	High-wait indicator

**Methodology**

1. **Define & Measure**
•	Calculated baseline no-show rate
•	Computed waiting-time distribution
•	Identified operational KPIs

3. **Analyze**
•	Logistic regression modeling
•	Train-test split validation
•	5-fold cross-validation
•	ROC-AUC evaluation
•	Threshold sensitivity analysis

**Model Performance**
•	**Test AUC: 0.678**
•	**Cross-validation AUC: 0.673 ± 0.017**
**Random Forest comparison yielded similar performance (AUC 0.675). Logistic regression was selected due to interpretability and deployment simplicity.**

**Key Insights**

•	Patients with above-median waiting times had 3.29x higher odds of missing appointments.
•	Waiting time is the strongest controllable operational driver.
•	Model is effective for risk prioritization, not perfect binary prediction.

**Improvement Simulation**

Scenario testing using the validated model:
Scenario	Predicted No-Show Rate	Improvement
**Baseline	20.18%	—
Wait ≤ 7 days	19.28%	0.90 pp
SMS to all	19.43%	0.75 pp
Combined strategy	18.54%	1.64 pp**

Estimated Annual Impact
**Assuming 120,000 annual appointments:
•	Recovered slots: ~1,085
•	Estimated revenue recovery: ~₹16 lakh annually**

**Control Strategy**

To sustain improvements:
•	Risk-based scheduling at booking stage
•	Cap waiting window for high-risk patients
•	Automated reminder prioritization
•	Monthly no-show control chart monitoring

**Limitations**
•	Dataset lacks behavioral and socioeconomic variables
•	Moderate predictive ceiling (AUC ~0.67)
•	Designed for risk prioritization rather than deterministic classification

**Conclusion**
This project demonstrates how integrating Six Sigma methodology with predictive analytics enables measurable operational improvements in healthcare systems.
The primary value lies in combining validated statistical modeling with implementable process redesign and economic simulation.

## Scenario Simulation
![Scenario Comparison](images/scenario_comparison.png)

## Feature Impact (Odds Ratios)
![Odds Ratio Chart](images/odds_ratio_bar.png)

## Model ROC Curve
![ROC Curve](images/roc_curve.png)

Tools Used
•	Python
•	Pandas
•	Scikit-learn
•	Matplotlib / Seaborn
•	Six Sigma DMAIC Framework
