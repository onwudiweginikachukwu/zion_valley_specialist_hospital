
# Zion Valley Specialist Hospital: Operational Performance Review

**A Power BI analysis of 6,140 hospital encounters to identify patient waiting-time challenges, evaluate departmental performance against approved targets, and assess the reliability of operational data.**

**Tools:** Power BI Desktop | Power Query | DAX

**Project Type:** Healthcare Data Analytics | Business Intelligence | Hospital Operations

**Programme:** Healthcare BI and Data Storytelling – Zion Tech Hub

**Dataset:** Simulated hospital data. No real patient information is included.

---

## 📊 Dashboard Preview

![Zion Valley Hospital Dashboard](https://github.com/onwudiweginikachukwu/zion_valley_specialist_hospital/blob/main/Zion%20valley%20dashboard.png)

Hospital operational performance dashboard developed using Power BI.

---

## 1. Project Overview

Hospital management needs reliable operational information to understand how efficiently patients move through different departments.

For this project, I analysed 6,140 hospital encounters across eight departments to investigate patient volumes, waiting times, departmental performance, and inpatient length of stay.

The analysis focused on a key management question:

Are patients being attended to within approved waiting-time targets, and which departments require management attention?

Rather than focusing solely on visualising data, I approached the project as an operational performance review, combining data preparation, analytical validation, dashboard development, and management recommendations.

## 2. Business Problem and Stakeholder Requirements

Hospital management wanted a clearer understanding of patient flow and operational performance.

*Different stakeholders had different information needs:*

- Stakeholder| Information Required
- Operations Manager| Overview of patient activity, waiting times, and operational trends
- Patient Experience Manager| Comparison of departmental waiting times against approved targets
- Clinical Services Manager| Inpatient length of stay and departmental patterns requiring clinical review
- Head of Business Intelligence| A validated dashboard and management presentation

The analysis was designed to translate these requirements into measurable performance indicators and actionable findings.

## 3. Key Findings

### A. Patient Volume and Activity

- Outpatient Clinic recorded the highest number of encounters, with 1,334 visits.
- Emergency recorded 1,056 encounters.
- Monthly encounters ranged from 466 in February to 553 in July.
- Of the 2,600 registered patients, 2,355 had at least one recorded encounter.
- The average was approximately 2.6 encounters per patient with at least one encounter.

### B. Waiting Time Performance

The analysis identified two departments with particularly large differences between their average waiting times and approved targets.

|Department| Approved Target| Actual Average Waiting Time|
|:---|---:|---:|
Emergency| 5 minutes| 52.65 minutes
Outpatient Clinic| 15 minutes| 51.69 minutes
Other six departments| 25 minutes*| 28.36–30.25 minutes

The 25-minute target is a provisional Specialist Clinic target applied to the other six departments pending confirmation.

**Target achievement ratio:**

- Emergency: 9.50%
- Outpatient Clinic: 29.02%
- Other six departments: 82.65%–88.14%

The ratio represents the approved target divided by the actual average waiting time. It is not the percentage of individual patients attended to within the target.

**Management implication:**

Emergency and Outpatient Clinic require closer investigation of their patient journeys, waiting-time processes, and operational capacity.

### C. Inpatient Length of Stay

The analysis also examined completed inpatient stays to understand differences in departmental length of stay.

- Orthopaedics and General Surgery recorded the longest average stays.
- These patterns require further clinical review before conclusions can be drawn about operational efficiency.

Average completed inpatient length of stay: 3.19 days.

Longer hospital stays do not automatically indicate inefficiency, as patient conditions, treatment requirements, and recovery periods may influence admission duration.

## 4. Data Cleaning and Preparation

Before developing the dashboard, I examined the underlying data to identify quality issues that could affect the reliability of the analysis.

The project used the following tables:

|Table| Records / Description|
|:---|---:|
Encounters| 6,140 records after duplicate removal
Patients| 2,600 registered patients
Departments| 8 departments
Date| Calendar table

**Data Quality Issues Identified**

### 1. Duplicate encounters

The original dataset contained 6,154 encounter records. Fourteen duplicate rows were identified and removed using Power Query, leaving 6,140 records.

### 2. Suspected date inconsistencies

Three records produced unusually high waiting times ranging from 41,874 to 85,012 minutes.

An examination of their timestamps suggested possible day/month reversals. For example, two timestamps appeared to be approximately 52 minutes apart if the dates were interpreted differently.

However, the suspected date reversal could not be confirmed from the available source data.

These records were retained in the encounter dataset but excluded from the reviewed waiting-time calculations.

### 3. Negative and missing waiting times

Negative and missing waiting-time values were not manually corrected or replaced with estimated values. They were excluded from the relevant average calculations.

### 4. Unmatched department records

Fourteen encounters contained the department identifier D99, which had no matching record in the department table.

These encounters remained part of the hospital-wide encounter count but were excluded from comparisons involving named departments.

### 5. Missing admission and discharge dates

Admission and discharge dates were missing for patients who were not admitted.

Length-of-stay calculations therefore focused on completed inpatient stays with valid admission and discharge timestamps.

Impact of Data Cleaning on Waiting-Time Analysis

The three suspected date inconsistencies significantly affected the original waiting-time averages.

|Measure| Original Average| Reviewed Average|
|:---|---:|:---|
Hospital Average Waiting Time| 73.14 minutes |38.30 minutes
Paediatrics| 184.04 minutes| 29.81 minutes
Orthopaedics| 173.55 minutes| 30.25 minutes
Outpatient Clinic| 83.37 minutes| 51.69 minutes
Emergency| 52.65 minutes| 52.65 minutes

The review reduced the hospital-wide average waiting time from 73.14 minutes to 38.30 minutes.

This demonstrated how a small number of anomalous records can distort operational performance indicators and potentially lead to misleading management conclusions.

The reviewed average remains provisional until the original timestamps are verified.

## 5. Data Modelling

The project used a relational data model to support analysis across patients, encounters, departments, and dates.

**Model Relationships**

- Departments → Encounters (DepartmentID)
- Patients → Encounters (PatientID)
- Date → Encounters (Registration Date)

Each relationship was designed as a one-to-many relationship, subject to verification in Power BI Model View.

![Power BI Data Model](https://github.com/onwudiweginikachukwu/zion_valley_specialist_hospital/blob/main/Data%20Model.png)

Power BI data model showing the relationships between the project tables.

## 6. DAX Measures and Calculations

DAX was used to create calculated measures for waiting-time analysis, operational performance, and length of stay.

### A. Waiting Time in Minutes

Waiting Time Minutes =
VAR W =
    DATEDIFF(
        'Encounters'[RegistrationDateTime],
        'Encounters'[ServiceStartDateTime],
        MINUTE
    )
RETURN
    IF(
        W < 0 || W > 1440,
        BLANK(),
        W
    )

This calculation measures the time between patient registration and service commencement.

Negative waiting times and values exceeding 24 hours are excluded from the reviewed waiting-time measure.

### B. Average Waiting Time

Average Waiting Time Minutes =
AVERAGE('Encounters'[Waiting Time Minutes])

This measure calculates the average waiting time across the encounters included in the current filter context.

### C. Target Versus Actual Waiting Time

Target vs Actual Wait % =
VAR AvgWait =
    AVERAGE('Encounters'[Waiting Time Minutes])

VAR TargetMin =
    SWITCH(
        SELECTEDVALUE('Departments'[Category]),
        "Emergency", 5,
        "Outpatient", 15,
        "Specialist Clinic", 25
    )

RETURN
    IF(
        ISBLANK(TargetMin) || ISBLANK(AvgWait),
        BLANK(),
        MIN(1, DIVIDE(TargetMin, AvgWait))
    )

This measure compares departmental average waiting times with their approved or provisionally assigned targets.

It is a target-to-actual ratio, not a patient-level waiting-time compliance measure.

### D. Length of Stay

LOS Days =
VAR Mins =
    DATEDIFF(
        'Encounters'[AdmissionDateTime],
        'Encounters'[DischargeDateTime],
        MINUTE
    )

RETURN
    IF(
        ISBLANK('Encounters'[AdmissionDateTime])
            || ISBLANK('Encounters'[DischargeDateTime])
            || Mins < 0,
        BLANK(),
        Mins / 1440
    )

Length of stay is calculated in days while preserving fractional days.

Only completed inpatient stays with valid admission and discharge timestamps are included.

## 7. Dashboard Design and Development

The Power BI dashboard was designed to give hospital management a clear overview of operational performance.

The design prioritised:

- **KPI cards:** To provide an immediate overview of hospital activity and performance.
- **Departmental comparisons:** To identify departments with longer waiting times.
- **Trend analysis:** To examine changes in patient activity and waiting times over time.
- **Interactive filtering:** To allow users to explore departmental and monthly performance.
- **Management story page:** To communicate the main findings, supporting evidence, limitations, and recommended areas for investigation.

**Dashboard Screenshots**

![Dashboard Overview] (images/dashboard.png)

![Management Story Page] (images/management_story.png)

## 8. Data Validation and Quality Checks

I performed validation checks to ensure that the dashboard figures were consistent with the underlying data.

Validation Check| Method| Result
Hospital-wide encounter count| Compared KPI cards with encounter records| 6,140 encounters
Patient count| Compared dashboard figures with patient records| 2,355 patients with encounters
Emergency department filter| Checked departmental averages and target measures| 52.65-minute average; 5-minute target
Monthly activity| Checked selected month filters| February: 466 encounters; July: 553 encounters
Waiting-time review| Compared original and reviewed averages| 73.14 minutes reduced to approximately 38 minutes
Duplicate reconciliation| Compared original and cleaned record counts| 6,154 reduced to 6,140
Unmatched department records| Reviewed department identifiers| 14 D99 encounters retained in hospital totals

Validation also included checking that clearing slicers restored the hospital-wide figures and that selected filters updated the relevant dashboard visuals.

9. Key Management Recommendations

Based on the findings, I identified the following areas for management attention:

1. Review Emergency Department patient flow

The average waiting time of 52.65 minutes is substantially higher than the approved five-minute target.

Management should investigate the patient journey, registration process, triage workflow, and service commencement process.

2. Investigate Outpatient Clinic waiting times

With an average waiting time of 51.69 minutes against a 15-minute target, the Outpatient Clinic requires a review of appointment scheduling and patient flow.

3. Validate departmental performance targets

The provisional 25-minute target applied to six departments should be confirmed before it is used for formal performance evaluation.

4. Improve data quality at source

The suspected date inconsistencies highlight the importance of accurate timestamp recording and validation at the point of data entry.

5. Investigate inpatient length-of-stay patterns

Orthopaedics and General Surgery should be reviewed in clinical context to understand the factors contributing to longer completed inpatient stays.

10. Limitations of the Analysis

This project has several limitations that should be considered when interpreting the results.

- The dataset is simulated and does not represent actual hospital operations.
- Three records with suspected date inconsistencies were excluded from reviewed waiting-time calculations pending source verification.
- The 25-minute target applied to six departments is provisional.
- The analysis identifies where waiting times are longer but does not establish the underlying causes.
- Departmental differences do not independently prove staffing problems, poor quality of care, or operational inefficiency.
- Target versus actual waiting time is a ratio of averages, not the percentage of patients seen within the approved target.
- Length-of-stay analysis covers completed inpatient stays only.

11. What I Would Do Next

Further analysis could strengthen the operational insights from this project.

My proposed next steps include:

- Verify and correct the three suspected date inconsistencies at source.
- Calculate the percentage of patients attended to within their respective waiting-time targets.
- Confirm the approved waiting-time targets for all departments.
- Investigate factors contributing to departmental waiting-time differences.
- Extend the analysis to 30-day readmissions when reliable data and appropriate definitions are available.

12. Repository Structure

zion-valley-hospital-operations-analysis/
│
├── dashboard/
│   └── Zion_Valley_Operations.pbix
│
├── docs/
│   ├── Project_Report.pdf
│   └── Management_Presentation.pdf
│
├── images/
│   ├── dashboard.png
│   ├── management_story.png
│   └── data_model.png
│
└── README.md


13. How to View the Project

1. Install Microsoft Power BI Desktop.
2. Clone or download this repository.
3. Open the ".pbix" file in the dashboard folder.
4. If prompted, configure the data source to point to your local copy of the dataset.

14. About Me

I am Onwudiwe Ginikachukwu, a healthcare data analyst focused on using data analytics and business intelligence to understand healthcare operations and support evidence-based decision-making.

My interests include healthcare analytics, hospital operational performance, patient flow, and clinical data analysis.

Technical Skills: SQL | Power BI | Excel | Python

Connect with me:

- LinkedIn: https://www.linkedin.com/in/onwudiwe-ginikachukwu
- GitHub: https://github.com/onwudiweginikachukwu
- Email: onwudiweginikachukwu2020@gmail.com 

---

This project was completed as part of the Healthcare BI and Data Storytelling programme at Zion Tech Hub.
