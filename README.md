# Wk5
PART ONE
1. 
Hypothetical AI Problem
Predicting Equipment Failure in Manufacturing Plants

Objectives
Minimize Unplanned Downtime: Use AI to predict when machines are likely to fail so maintenance can be scheduled proactively.
Optimize Maintenance Costs: Reduce unnecessary maintenance by targeting only equipment at risk.
Improve Production Efficiency: Ensure smoother operations by preventing disruptions due to equipment failure.
Stakeholders
Plant Operations Manager – Responsible for ensuring continuous production and minimizing downtime.
Maintenance Team – Uses AI insights to plan and execute timely repairs and servicing.
Key Performance Indicator (KPI)
Mean Time Between Failures (MTBF) – A higher MTBF indicates better predictive maintenance and fewer unexpected breakdowns.

2.  Data Collection & Preprocessing 
Data Sources
Sensor Data from Machines
Includes temperature, vibration, pressure, and operational hours collected via IoT devices.

Maintenance Logs
Historical records of repairs, servicing dates, parts replaced, and technician notes.

Potential Bias in the Data
Underreporting of Minor Failures
Some small or quickly resolved issues may not be logged in maintenance records, leading to a bias where only major failures are represented. This can skew the model toward predicting only severe breakdowns and missing early warning signs.

Preprocessing Steps
Handling Missing Data

Impute missing sensor readings using interpolation or mean values.
Fill gaps in maintenance logs with domain-informed assumptions or flag them for exclusion.
Normalization

Scale sensor values (e.g., temperature, vibration) to a standard range to ensure uniformity across features.
Feature Engineering

Create derived features like “time since last maintenance” or “rate of temperature change” to improve predictive power.

3. Model Development
Model Choice
Random Forest

Justification:
Handles mixed data types well (numerical sensor data + categorical maintenance logs).
Robust to noise and missing values, which are common in industrial datasets.
Provides feature importance, helping identify which factors most influence equipment failure.
Data Splitting Strategy
Training Set (70%): Used to train the model.
Validation Set (15%): Used for hyperparameter tuning and model selection.
Test Set (15%): Used to evaluate final model performance on unseen data.
Note: Stratified sampling can be used if failure events are rare to ensure balanced representation across sets.

Hyperparameters to Tune
Number of Trees (n_estimators)

Controls the number of decision trees in the forest. More trees can improve accuracy but increase computation time.
Maximum Depth (max_depth)

Limits how deep each tree can grow. Helps prevent overfitting by controlling model complexity.

4. Evaluation
Evaluation Metrics
Precision

Measures the proportion of predicted failures that were actual failures.
Relevant because false alarms can lead to unnecessary maintenance, increasing costs.
Recall

Measures the proportion of actual failures that were correctly predicted.
Important for safety and operational continuity—missing a failure can be costly and dangerous.
Concept Drift
Definition:
Concept drift occurs when the statistical properties of the target variable change over time, making the model less accurate. For example, equipment may age or be upgraded, changing failure patterns.

Monitoring Strategy:

Continuously track model performance metrics (e.g., precision, recall) over time.
Use drift detection algorithms like DDM (Drift Detection Method) or ADWIN to identify shifts.
Retrain the model periodically using recent data to adapt to new patterns.
Technical Challenge During Deployment
Scalability

Challenge: Real-time prediction across hundreds of machines with high-frequency sensor data can strain computational resources.
Solution: Use distributed computing frameworks (e.g., Apache Spark) and edge computing to process data locally before sending summaries to the cloud.

PART 2
AI Case Study Report: Predicting Patient Readmission Risk
This project aims to develop an AI model that predicts the likelihood of patient readmission within 30 days of discharge. The goal is to enhance patient care, reduce hospital costs, and support clinical decision-making. Key stakeholders include hospital administrators, who are focused on cost efficiency and compliance, and clinicians, who rely on accurate predictions to guide patient follow-up and treatment plans.
Data for this model will be sourced from Electronic Health Records (EHRs), which include diagnoses, medications, lab results, and discharge summaries, as well as demographic data such as age, gender, and socioeconomic status. Ethical concerns include the risk of exposing sensitive patient data and the need for informed consent when using personal health information for model training.
The preprocessing pipeline involves cleaning the data to remove duplicates and handle missing values through imputation. Numerical features such as lab values and vitals are normalized to ensure consistency. Feature engineering includes creating variables like the number of prior admissions, time since last discharge, and a comorbidity index to improve predictive power.
A Gradient Boosting model (e.g., XGBoost) is selected for its high accuracy and ability to handle tabular data. It also provides interpretability through feature importance scores. Using hypothetical data, the confusion matrix shows 80 true negatives, 20 false positives, 10 false negatives, and 90 true positives. This results in a precision of 0.82 and a recall of 0.90, indicating strong performance in identifying actual readmissions.
Deployment involves wrapping the model in a secure REST API, integrating it with the hospital’s EHR system for real-time predictions, and creating clinician-facing dashboards. To ensure compliance with healthcare regulations such as HIPAA, the system must encrypt patient data, implement role-based access controls, maintain audit logs, and operate on HIPAA-compliant infrastructure. Business Associate Agreements (BAAs) must be signed with any third-party AI vendors.
To address overfitting, the model will use k-fold cross-validation and regularization techniques, tuning parameters such as lambda and alpha to balance complexity and generalization.
Biased training data can negatively impact patient outcomes by underrepresenting certain groups, leading to inaccurate predictions and unequal care. This bias can be mitigated by using fairness-aware algorithms, reweighting techniques, and auditing model outputs across demographic groups.
In healthcare, there is a trade-off between model interpretability and accuracy. Highly interpretable models like decision trees help clinicians trust and act on predictions, while more accurate models like neural networks may lack transparency. If the hospital has limited computational resources, it may need to prioritize lightweight models such as logistic regression or decision trees and opt for batch inference instead of real-time processing.

PART 3
Biased training data can significantly affect patient outcomes. If the model is trained on data that underrepresents certain populations uch as low-income groups, ethnic minorities, or patients with rare conditions, it may produce inaccurate predictions for these groups. This can lead to unequal access to preventive care, misclassification of risk, and ultimately poorer health outcomes for affected individuals. To mitigate this bias, one effective strategy is to implement fairness-aware algorithms that adjust for imbalances in the training data. This can include techniques like reweighting samples, stratified sampling, or post-processing model outputs to ensure equitable performance across demographic groups. Regular audits of model predictions by subgroup can also help identify and correct disparities.
In healthcare, there is a critical trade-off between model interpretability and accuracy. Highly interpretable models, such as decision trees or logistic regression, allow clinicians to understand and trust the reasoning behind predictions. This transparency is essential in clinical settings where decisions impact patient lives. However, more complex models like neural networks or ensemble methods often achieve higher accuracy but lack interpretability, which can hinder adoption and raise ethical concerns. If the hospital has limited computational resources, this constraint will influence model choice. Lightweight models that require less memory and processing power—such as logistic regression or decision trees—may be preferred over deep learning models. Additionally, batch processing or edge computing can be used to reduce the load on central systems, ensuring the model remains usable within the hospital’s infrastructure.

PART 4
The most challenging part of the workflow was data preprocessing, particularly handling missing and inconsistent entries in Electronic Health Records (EHRs). These records often vary in format and completeness, making it difficult to ensure clean, reliable input for the model. Additionally, engineering meaningful features from raw clinical data required domain expertise and careful validation.

With more time and resources, the approach could be improved by incorporating real-time data pipelines, expanding the dataset to include more diverse patient populations, and collaborating with clinicians to refine feature selection. Advanced tools for automated data cleaning and explainable AI frameworks could also enhance model transparency and trust.

Below is a flowchart illustrating the AI development workflow:

1.Problem Definition
2. Data Collection and Pre-rocessing
3. Model Development
4. Model Evaluation
5. Deployment















