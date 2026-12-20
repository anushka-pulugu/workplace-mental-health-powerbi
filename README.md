# workplace-mental-health-powerbi


**Workplace Mental Health, Stigma & Gender Equity Analysis (Power BI)**

An interactive Power BI dashboard examining how traditional workplace norms, employer privacy protections, and organizational support shape mental health prevalence, treatment-seeking behavior, and career-harm fear across genders (Female, Male, and Non-Binary/Other).

**Tech Stack:** Power BI Desktop | Power Query | DAX | Data Visualization

**ETL & Data Modeling (Power Query & DAX)**

* Data Hygiene & Transformation (Power Query): Filtered 63 raw survey columns down to 12 core analytical dimensions, renamed long survey questions into clean schema headers, removed age outliers (< 18 or > 75), and normalized 60+ free-text gender responses into standardized categories (Female, Male, Non-Binary/Other).
* Custom DAX Measures: Built dynamic KPIs using COUNTROWS, CALCULATE, and DIVIDE for Total Respondents (1,127 organizational employees), Disorder Prevalence Rate (39.04%), Treatment Seeking Rate (57.32%), and Career Harm Fear Rate (46.14%).

Key Analytical Findings

* The Gender Double-Bind: Female and Non-Binary/Other respondents report substantially higher mental health prevalence and career-penalty anxiety, whereas Male respondents show the lowest treatment-seeking rate relative to career-harm fear—reflecting persistent masculine stigma around seeking professional help.
* Privacy & Confidentiality Drive Help-Seeking: When employer anonymity is explicitly not protected (No), career-harm fear spikes (65%), whereas when anonymity is protected (Yes), career-harm fear drops sharply (37%).
* Supervisor Stigma Across Cohorts: Only a minority of employees across all genders feel fully comfortable discussing mental health directly with their supervisors (Yes), highlighting the need for confidential Employee Assistance Programs (EAPs).
