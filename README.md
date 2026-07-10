An end-to-end analytics project that identifies churn drivers in a healthcare patient dataset and visualizes them through an interactive Power BI dashboard, enabling data-driven retention strategies for hospital outreach teams.

Tech Stack

Python · SQL · Power BI (DAX)

Overview

This project analyzes patient behavior and demographic data to uncover the key factors driving patient churn. The goal was to move beyond a single churn number and identify which patient segments are most at risk, so outreach can be targeted rather than generic.

Data Cleaning & Feature Engineering

Using SQL, the raw healthcare dataset was cleaned and prepared for analysis:


Handled missing/null values and removed duplicate records
Engineered derived features for segment-level analysis: age groups, satisfaction categories, and missed appointment buckets


Dashboard & KPIs

An interactive Power BI dashboard was built with custom DAX measures tracking:


Overall churn rate: 24.8%
Average satisfaction score, tenure, and billing amount
All metrics sliceable across demographic and behavioral segments


Key Insight

The analysis identified a clear high-risk segment: dissatisfied patients with a chronic disease and 3+ missed appointments, who churn at a disproportionately high rate.

Recommendation: Prioritize this segment for targeted, proactive hospital outreach — such as personalized check-ins or care coordination — as an early retention intervention, rather than applying uniform outreach across the full patient base.

Skills Demonstrated

SQL data cleaning and feature engineering on real-world healthcare data, DAX measure design in Power BI, and translating dashboard findings into an actionable business recommendation.
