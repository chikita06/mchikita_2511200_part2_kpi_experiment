# Part 2: KPI Experiment Analysis

This project analyzes an A/B experiment comparing an existing onboarding experience (Control) with a new onboarding experience (Treatment). The objective is to determine whether the Treatment should be deployed to all users based on business KPIs, statistical evidence, and guardrail metrics.

---

# Task 1: Business Problem Statement

## Decision to be Made

Determine whether the new onboarding and activation campaign (Treatment group) should be launched to all users based on its performance compared to the existing onboarding experience (Control group).

## Who It Impacts

The decision impacts:

* Product Team
* Marketing Team
* Customer Support Team
* Business Leadership
* All new users joining the platform

## Primary Success Metric

**Primary KPI**

* Paid Conversion Rate (the percentage of users who convert to a paid subscription within 30 days)

**Supporting KPIs**

* Trial Start Rate
* Onboarding Completion Rate
* 30-Day Revenue
* User Engagement Score

## Risks to Monitor (Guardrail Metrics)

The following guardrail metrics should be monitored before recommending a full rollout:

* Support Ticket Rate
* Refund Request Rate
* Average Revenue per Converted User
* Segment-level performance declines
* User Engagement and customer experience

## Evidence Required Before Making a Recommendation

A recommendation should only be made if the experiment results show:

* A statistically significant improvement in the Paid Conversion Rate.
* No significant increase in support tickets or refund requests.
* No major decline in revenue, engagement, or segment performance.
* Overall positive business impact compared to the Control group.

---

# Dataset Description

The experiment dataset contains user-level information collected from an A/B test comparing a Control onboarding experience with a new Treatment onboarding experience.

The dataset contains **1,408 users** and includes:

* User ID
* Experiment Group
* Region
* Device Type
* Plan Type
* Landing Page Visit
* Trial Start
* Onboarding Completion
* Paid Conversion
* Revenue (30 Days)
* Refund Requests
* Support Tickets
* User Engagement Score
* Days to Convert

The dataset was validated and cleaned before KPI analysis.

---

# Task 2: North Star Metric

## Selected North Star Metric

**Paid Conversion Rate**

### Why this is the main success metric

Paid Conversion Rate directly measures the percentage of users who become paying customers after experiencing the onboarding campaign. Since the company's primary objective is to increase subscriptions, improving this metric directly contributes to revenue growth and business success.

### Why other metrics are supporting metrics

The following metrics help explain user behavior but do not directly represent business growth:

* Trial Start Rate
* Onboarding Completion Rate
* Revenue in the first 30 days
* User Engagement Score
* Support Ticket Rate
* Refund Request Rate

These metrics support the analysis but are not the primary measure of success.

### How this metric connects to business growth

A higher Paid Conversion Rate means more users become paying customers, leading to increased subscription revenue, improved customer acquisition efficiency, and sustainable business growth.

### What could go wrong if this metric is optimized blindly?

Focusing only on Paid Conversion Rate could negatively affect user experience. Users might convert initially but later request refunds, raise more support tickets, or become less engaged. Therefore, guardrail metrics such as Refund Rate, Support Ticket Rate, Engagement Score, and Revenue should also be monitored before making a rollout decision.

---

# KPI Tree Summary

## North Star Metric

* Paid Conversion Rate

## Supporting Funnel Metrics

* Landing Page Visit Rate
* Trial Start Rate
* Onboarding Completion Rate

## Business Metrics

* Average Revenue per User
* Average Revenue per Converted User

## Guardrail Metrics

* Refund Rate
* Support Ticket Rate
* Average Days to Convert
* User Engagement Score

---

# Task 4: Clean and Prepare Experiment Data

## Overview

The experiment dataset was examined for data quality before performing KPI analysis. Multiple validation checks were completed to ensure the dataset was suitable for business analysis and decision-making.

## 4.1 Missing Values

All columns were checked for missing values.

### Findings

| Column           | Missing Values |
| ---------------- | -------------: |
| device_type      |             18 |
| traffic_source   |             24 |
| engagement_score |             14 |
| days_to_convert  |           1336 |

### Handling

* Missing values in **device_type**, **traffic_source**, and **engagement_score** were identified for review.
* Missing values in **days_to_convert** are expected because most users did not convert.
* No missing values were found in the remaining columns.

---

## 4.2 Group Counts

| Group     | Users | Percentage |
| --------- | ----: | ---------: |
| Control   |   693 |     49.22% |
| Treatment |   715 |     50.78% |

### Observation

The Control and Treatment groups are well balanced and suitable for comparison.

---

## 4.3 Duplicate User IDs

### Findings

* 8 duplicate User IDs were detected.
* These represent 16 duplicate records.

### Handling

The duplicate records were documented before analysis.

---

## 4.4 Binary Value Validation

Validated columns:

* visited_landing_page
* started_trial
* completed_onboarding
* converted_to_paid
* refund_requested

### Findings

All binary columns contained only valid values (0 or 1).

---

## 4.5 Revenue Outlier Analysis

### Findings

* Q1 = 0
* Q3 = 0
* IQR = 0
* Outlier Count = 72

### Observation

Positive revenue values represent genuine paying customers rather than data quality issues, so they were retained.

---

## 4.6 Segment Distribution Across Groups

Plan Type was used as the segmentation variable.

| Plan Type | Control | Treatment |
| --------- | ------: | --------: |
| Basic     |  32.18% |    32.87% |
| Free      |  52.09% |    51.47% |
| Premium   |  15.73% |    15.66% |

### Observation

Both experiment groups have very similar Plan Type distributions.

---

## Task 4 Summary

The dataset was validated by checking:

* Missing Values
* Group Counts
* Duplicate User IDs
* Binary Values
* Revenue Outliers
* Segment Distribution

The dataset is suitable for KPI analysis.

---

# Experiment Analysis Approach

The experiment analysis was performed using Microsoft Excel.

The analysis included:

* Data validation and cleaning
* KPI calculations
* Segment-level analysis by Region, Device Type, and Plan Type
* Statistical hypothesis testing using a one-tailed two-proportion Z-test
* Guardrail metric evaluation
* Final business recommendation

---

# Hypothesis Test Summary

A one-tailed two-proportion Z-test was performed using Paid Conversion Rate.

**Results**

* Z Statistic = **3.25**
* P-value = **0.00057**
* Significance Level = **0.05**

Since the p-value is less than 0.05, the null hypothesis was rejected.

The Treatment group achieved a statistically significant improvement in Paid Conversion Rate.

---

# Task 8: Guardrail Metrics Evaluation

Although the Treatment group significantly improved the Paid Conversion Rate, additional guardrail metrics were evaluated before making a recommendation.

## Refund Rate

* Control: **0.00%**
* Treatment: **0.42%**

Refund requests increased slightly but remain relatively low.

## Support Ticket Rate

* Control: **14.72%**
* Treatment: **24.76%**

Support tickets increased noticeably, indicating that some users may require additional assistance. This represents the primary operational risk.

## Average Days to Convert

* Control: **8.86 days**
* Treatment: **6.40 days**

Users converted approximately **2.46 days faster**, representing a positive business outcome.

## Additional Positive Signals

* Average Revenue per User increased from **51.75** to **53.88**.
* Average Engagement Score increased from **57.03** to **62.93**.

## Overall Guardrail Assessment

Although Support Ticket Rate and Refund Rate increased, the Treatment group demonstrated stronger conversion performance, higher engagement, slightly higher revenue per user, and faster conversion. The identified risks should continue to be monitored after deployment.

---

# Final Recommendation

Based on KPI analysis, hypothesis testing, segment analysis, and guardrail evaluation, the **Treatment experience is recommended for deployment**.

The Treatment group achieved:

* Higher Paid Conversion Rate
* Higher Landing Page Visit Rate
* Higher Trial Start Rate
* Higher Onboarding Completion Rate
* Higher Average Revenue per User
* Higher Engagement Score
* Faster Conversion Time

Although Support Ticket Rate increased, the overall business benefits outweigh the identified risks. Continued monitoring of Support Ticket Rate and Refund Rate is recommended after launch.

---

# Assumptions and Limitations

* Users were assumed to be randomly assigned to experiment groups.
* The analysis covers a single experiment period.
* Long-term customer retention was not evaluated.
* Refund Rate and Support Ticket Rate should continue to be monitored after deployment.
* Future experiments may produce different results.

---

# Screenshots Included

The repository includes the following screenshots:

* `summary_metrics.png`
* `hypothesis_test_output.png`
* `kpi_tree_preview.png`
