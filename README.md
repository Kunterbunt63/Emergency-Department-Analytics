# Emergency Department Analytics

### Interactive Power BI Dashboard | Data Analytics Portfolio Project

An end-to-end Business Intelligence project exploring emergency department visits, patient demographics, waiting times, admission patterns, and department referrals.

The project demonstrates practical skills in data preparation, data quality assessment, DAX calculations, interactive dashboard development, and analytical reporting.

The analysis covers **9,216 emergency department visit records**.

---

## 1. Project Overview

Emergency departments require reliable information about patient volumes, waiting times, admissions, and referral patterns.

This project explores these topics through an interactive Power BI report.

The main objective is to demonstrate a structured Business Intelligence workflow:

**Raw Data → Data Cleaning → Data Modeling → DAX → Visualization → Analytical Insights**

The report contains four interactive dashboard pages.

---

## 2. Business Objectives

The analysis addresses the following questions:

- How many emergency department visits are recorded?
- What is the average waiting time?
- How satisfied are patients?
- What proportion of visits results in admission?
- How are visits distributed across demographic groups?
- How does patient volume vary by hour and weekday?
- Which departments receive the most referrals?
- How do admission patterns differ across patient groups?

---

## 3. Tools & Technologies

| Technology | Purpose |
|------------|---------|
| Power BI Desktop | Dashboard development and reporting |
| Power Query | Data cleaning and transformation |
| DAX | KPI measures and calculations |
| CSV | Original data source |
| GitHub | Version control and portfolio presentation |

---

## 4. Data Source

### Dataset Used

**Hospital Emergency Room Data.csv**

The dataset was obtained from the following public GitHub repository:

[rs841456 – Hospital Emergency Room Dashboard](https://github.com/rs841456/Hospital-Emergency-Room-Dashboard)

The repository includes an MIT license.

### Related Kaggle Dataset

A closely related version is available on Kaggle:

**Hospital Emergency Dataset – Xavier Berge**

[Kaggle Dataset](https://www.kaggle.com/datasets/xavierberge/hospital-emergency-dataset)

The Kaggle dataset page identifies its license as:

**CC0: Public Domain**

### Dataset Comparison

A comparison of the GitHub and Kaggle datasets identified:

- Both datasets contain 9,216 visit records.
- Both contain 12 columns.
- The two datasets share the same number of visit records and show substantial similarities in their analytical fields.
- Differences were identified in some gender values.
- The final column differs between the two datasets.

The GitHub dataset contains a duplicate admission flag column.

The Kaggle dataset contains an additional field named `Patients CM`.

The exact relationship between the two published versions has not been independently established.

The Power BI analysis uses the GitHub version.

### Licensing Considerations

The GitHub repository includes an MIT license.

The related Kaggle dataset is labeled CC0: Public Domain.

However, the original provenance and redistribution rights of the underlying patient-level data have not been independently verified.

Therefore, the original CSV file is not redistributed in this portfolio repository.

---

## 5. Data Preparation

The original CSV file was preserved without modification.

All transformations were performed using Power Query within Power BI.

### Data Cleaning

The following steps were completed:

- Removed patient identification fields.
- Removed the duplicate admission flag column.
- Standardized gender values to `M` and `F`.
- Verified numerical and Boolean data types.
- Reviewed missing satisfaction scores.
- Checked data distributions and potential anomalies.

Missing satisfaction scores were preserved as missing values rather than replaced with zero.

### Data Transformation

Additional analytical fields were created:

- Admission Date
- Admission Time
- Hour of Day
- Day of Week
- Month
- Year
- Age Group

### Age Groups

The following categories were defined:

| Age Group | Description |
|-----------|-------------|
| 0–17 | Children and adolescents |
| 18–39 | Young adults |
| 40–64 | Adults |
| 65+ | Older adults |

The resulting analytical table is named:

`EmergencyVisits`

---

## 6. Key Performance Indicators

The report includes the following KPIs:

| KPI | Result |
|-----|--------|
| Total Patients | 9,216 |
| Average Wait Time | 35.3 minutes |
| Average Satisfaction | 5.0 / 10 |
| Admission Rate | 50.0% |
| Admitted Patients | 4,612 |
| Non-Admitted Patients | 4,604 |

**Note:** Total Patients represents emergency department
visit records rather than necessarily unique individuals.

Average Satisfaction is calculated using available satisfaction scores and excludes missing responses.

---

## 7. Dashboard Pages

The Power BI report contains four interactive pages.

### 7.1 Executive Summary


A management-level overview of:

- Patient volume
- Average waiting time
- Patient satisfaction
- Admission rate
- Age-group distribution
- Department referrals

![Executive Summary Dashboard](screenshots/01_Executive_Summary.png)

### 7.2 Patient Demographics

Analysis of the patient population by:

- Age group
- Gender
- Race
- Age group and gender

The page includes interactive demographic filtering.

![Patient Demographics Dashboard](screenshots/02_Patient_Demographics.png)

### 7.3 Operations & Wait Times

Operational analysis covering:

- Patient visits by hour
- Average waiting time by hour
- Patient visits by weekday
- Average waiting time by department referral
- Admission rate by department referral

Interactive slicers support filtering by gender, age group, and department referral.

![Operations and Wait Times Dashboard](screenshots/03_Operations_Wait_Times.png)

### 7.4 Admissions & Referrals

Analysis of admission patterns:

- Admitted versus non-admitted visits
- Admissions by age group
- Admissions by gender
- Admissions by race
- Admissions by department referral

![Admissions and Referrals Dashboard](screenshots/04_Admissions_Referrals.png)

---

## 8. Key Findings

### Patient Volume

The dataset contains 9,216 emergency department visit records.

The 40–64 age group represents the largest age category.

### Waiting Times

The average recorded waiting time is approximately 35.3 minutes.

Waiting times show relatively limited variation across hours and departments.

### Patient Satisfaction

The average satisfaction score is approximately 5.0 out of 10.

The available satisfaction scores are broadly distributed across the rating scale.

### Admissions

Approximately half of all recorded visits resulted in admission.

- Admitted: 4,612
- Not admitted: 4,604

### Department Referrals

The category `None` represents the largest group in the Department Referral field.

This indicates that no department referral is recorded for those visits.

It does not necessarily mean that the patient was discharged.

---

## 9. Data Limitations

The dataset exhibits characteristics consistent with synthetic or simulated data.

However, its original clinical provenance has not been independently verified.

Several limitations should be considered:

- Patient visits are distributed relatively evenly across hours and weekdays.
- Waiting times show limited variation.
- Admission rates are relatively similar across several patient groups.
- Some satisfaction scores are missing.
- Small filtered subgroups may produce unstable percentages.
- The dataset may not reflect actual emergency department operations.

Therefore, the findings should not be interpreted as representative of real hospital performance.

This project is intended to demonstrate data analytics methods and Business Intelligence reporting skills.

It should not be used for clinical or operational decision-making.

---

## 10. Data Privacy

The source dataset includes patient-like identifiers and names.

These fields were removed during Power Query transformation because they were not required for the analytical objectives.

The original CSV is not included in the public portfolio deliverables.

The Power BI project file is retained locally pending a separate review of embedded data and redistribution permissions.

---

## 11. Project Status

| Project Component | Status |
|-------------------|--------|
| Data preparation | Completed |
| Data quality assessment | Completed |
| DAX measures | Completed |
| Dashboard development | Completed |
| Dashboard validation | Completed |
| Dashboard screenshots | Completed |
| README documentation | Final review |
| Source and licensing review | Completed with limitations |
| Public release | Pending |

---

## 12. Project Author

**Ursula**

Independent Data Analytics & Business Intelligence Portfolio Project

Developed with assistance from Microsoft Copilot.