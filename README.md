# AI Employee Performance Predictor

### An AI-Driven Employee Performance Risk Analysis Project

An academic team project exploring the use of Machine Learning to identify employees who may be at risk of low performance and support proactive, data-driven HR decision-making.

The project combines Machine Learning, business feasibility analysis, technical validation, and Responsible AI principles to investigate the potential of predictive analytics in Human Resource Management.

**Project Type:** Academic Team Project  
**Institution:** University of Jeddah  
**Course:** AI and Future Markets (CCAI611)  
**Academic Year:** 2026

---

## 1. Project Overview

Traditional employee performance evaluations often rely on periodic reviews and manual assessments, making it difficult for HR teams to identify potential performance issues early.

This project explores an AI-driven approach to employee performance risk analysis, aiming to help organizations identify employees who may need additional support before their next performance review.

The proposed solution uses employee-related indicators to investigate patterns associated with performance and evaluate whether Machine Learning can provide meaningful predictive insights.

### Project Objectives

- Explore the potential of AI in employee performance management.
- Identify factors associated with employee performance.
- Develop and evaluate Machine Learning classification models.
- Investigate data quality, predictive reliability, and data leakage.
- Assess technical and business feasibility.
- Evaluate fairness, privacy, and Responsible AI considerations.
- Propose a practical validation and implementation strategy.

## 2. Target Market & Business Opportunity

**Target Market:** Small and Medium-sized Enterprises (SMEs) in Saudi Arabia, initially focusing on Jeddah and Makkah.

**Target Users:**
- HR Managers
- HR Specialists
- Department Managers
- Workforce Management Teams

**Proposed Business Model:** Business-to-Business Software as a Service (B2B SaaS).

The proposed pricing assumption is SAR 15 per employee per month, with annual organizational subscriptions.

The solution is intended to complement existing HR systems rather than replace them.

## 3. Dataset & Data Sources

### Primary Dataset

- **Source:** Kaggle
- **Dataset:** Employee Performance & Productivity
- **Records:** 100,000 employee records
- **Structure:** 20 columns
- **Data Type:** Synthetic employee data
- **Purpose:** Initial Machine Learning prototype and performance risk analysis.

The dataset was audited for data quality, missing values, duplicate records, and potential data leakage.

### Future Data Sources

The project also investigated the feasibility of using:
- Saudi HR & Workforce Dataset (monthly synthetic records).
- Authorized real-world HR data from Saudi SMEs.

These sources were considered for future temporal validation rather than treated as completed model experiments.

## 4. Machine Learning Methodology

The project explored employee performance risk classification.

The target category was defined as:

- **At-Risk:** Performance rating of 2 or lower.
- **Not-At-Risk:** Performance rating above 2.

### Data Preparation

- Data inspection and quality assessment.
- Data cleaning and preprocessing.
- Exploratory Data Analysis (EDA).
- Feature engineering.
- Categorical feature encoding.
- Feature scaling.
- Data leakage investigation.
- Stratified train-test splitting.
- Cross-validation.

### Classification Models

Four classification approaches were evaluated:

1. Logistic Regression
2. Random Forest
3. Gradient Boosting
4. Dummy Classifier (baseline)

### Model Evaluation

Models were assessed using:

- Accuracy
- ROC-AUC
- Recall
- Precision
- F1-score
- Top-10% Lift

Hyperparameter optimization and comparative evaluation were also considered in the experimental workflow.

## 5. Technical Feasibility & Key Findings

A major part of this project involved investigating whether the available employee data contained sufficient predictive information.

### Data Leakage Investigation

An important issue was identified with the salary feature.

Salary was strongly associated with job title and performance rating, resulting in an artificially high predictive score when included in the model.

The investigation found:
- Combined salary and job title produced an ROC-AUC of 1.000.
- Salary alone produced an ROC-AUC of 0.745.
- Salary was excluded to avoid misleading model performance.

### Predictive Performance

After removing problematic features, the original dataset showed near-chance predictive performance.

The re-evaluated results included:

| Model | ROC-AUC |
|---|---:|
| Logistic Regression | 0.504 |
| Random Forest | 0.498 |
| Gradient Boosting | 0.504 |
| No-Skill Baseline | 0.500 |

The best observed Top-10% Lift was approximately 1.032, indicating very limited improvement over random selection.

### Key Technical Conclusion

The findings demonstrated that the available synthetic dataset did not provide sufficient predictive signal for reliable employee performance risk prediction.

This highlighted the importance of:
- Data quality and feature relevance.
- Preventing target leakage.
- Using longitudinal employee records.
- Validating predictions against future performance reviews.
- Evaluating models against appropriate baseline methods.

**Feasibility Decision:**

NO-GO for deployment using the current dataset, but GO for further data investigation and validation using suitable longitudinal HR data.

## 6. Future Data Validation Strategy

The technical feasibility investigation proposed a future validation framework based on:

- Monthly employee records.
- Historical performance indicators.
- Previous and subsequent performance review ratings.
- Time-based training and testing.
- Leakage prevention.
- Model comparison against rule-based alternatives.

The proposed acceptance criteria include:

- ROC-AUC of at least 0.70.
- Top-10% Lift of at least 1.5x.
- Fairness validation.
- Verified data access and privacy safeguards.

These are proposed future validation targets, not achieved results.

## 7. Responsible AI & Data Privacy

Since employee information is sensitive, the proposed solution incorporates Responsible AI principles.

Key considerations include:

- **Fairness:** Evaluating potential bias across employee groups.
- **Privacy:** Minimizing the collection of personal information.
- **Transparency:** Providing understandable explanations of predictions.
- **Human Oversight:** Ensuring HR managers review all risk flags.
- **Accountability:** Monitoring model performance and addressing incorrect predictions.

The proposed system is intended as a decision-support tool, not an automated employee evaluation or disciplinary system.

The project also considers compliance with Saudi Arabia's Personal Data Protection Law (PDPL).

## 8. Business & Financial Feasibility

The project investigated the commercial potential of an AI-powered HR performance analytics solution.

The proposed B2B SaaS pricing model is SAR 15 per employee per month.

Illustrative annual subscription revenue:

| Employees | Annual Revenue |
|---:|---:|
| 50 | SAR 9,000 |
| 100 | SAR 18,000 |
| 200 | SAR 36,000 |

These figures represent proposed revenue assumptions before operating costs, not actual commercial results.

The feasibility analysis considered:
- Software development and maintenance.
- Cloud infrastructure.
- HR system integration.
- Data preparation.
- Security and privacy.
- Customer acquisition and support.

## 9. Tools & Technologies

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Processing | Scikit-learn |
| Machine Learning | Logistic Regression, Random Forest, Gradient Boosting |
| Model Evaluation | ROC-AUC, Recall, Accuracy, Lift |
| Development | Jupyter Notebook |
| Data Storage | Excel |
| Business Analysis | Technical & Business Feasibility Analysis |

## 10. Repository Structure

```text
AI-Employee-Performance-Predictor/
│
├── data/
│   ├── employee_performance.xlsx
│   └── README.md
│
├── notebooks/
│   ├── AI Employee Performance Predictor.ipynb
│   └── README.md
│
├── reports/
│   ├── Technical Feasibility Investigation
│   ├── Employee Performance Project Proposal
│   └── README.md
│
└── README.md
```

## 11. My Contribution

**Role: Machine Learning, Business Feasibility & Risk Analysis**

My contributions included:

- Participating in the development and evaluation of the Machine Learning prototype.
- Preparing and processing employee data.
- Applying feature encoding and scaling.
- Investigating data leakage and predictive reliability.
- Training and comparing classification models.
- Evaluating model performance using classification metrics.
- Assessing technical and business feasibility.
- Investigating data readiness and identifying limitations affecting predictive performance.
- Contributing to Responsible AI considerations and future implementation recommendations.

## 12. Key Takeaways

This project provided practical experience in evaluating an AI-based business solution beyond model development alone.

It highlighted the importance of data quality, feature validity, predictive reliability, technical feasibility, and responsible implementation.

One of the most important findings was that a high model score does not necessarily indicate a reliable prediction system, particularly when data leakage or unsuitable datasets are involved.

The project reinforced the importance of validating AI solutions against real-world requirements before considering deployment.

---

**Project Status:** Academic Research & Prototype  
**Deployment Status:** Not approved for deployment; further data validation required.  
**Institution:** University of Jeddah  
**Course:** AI and Future Markets (CCAI611)
