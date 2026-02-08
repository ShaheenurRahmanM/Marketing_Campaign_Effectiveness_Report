# Marketing Campaign Effectiveness Analysis (Power BI)

### Problem Statement

The marketing team runs campaigns across Email, Social Media, TV, Search Ads, and Influencer channels.
Although marketing spend is increasing, management is unsure whether these campaigns are generating sufficient return on investment (ROI).

This project uses Power BI to analyze campaign performance and support data-driven marketing decisions.

### 🎯 Business Objectives

Identify high-performing and underperforming marketing channels
Measure ROI at channel and campaign level
Analyze conversion efficiency across channels
Optimize marketing spend allocation

### 🧰 Tools & Technologies

Power BI
DAX
Data Modeling
Marketing Analytics

### 📌 Key KPIs

Total Spend: $2.50B
Total Revenue: $15.02B
ROI: 500.52%
Total Clicks: 110M
Total Conversions: 8.80M
Conversion Rate: 8.01%

### 📈 Dashboard Overview

A one-page interactive dashboard designed for leadership decision-making.

<img src="screenshots/dashboard_overview.png" width="800"/>

#### ❓ Question 1: Identify Missing or Inconsistent Marketing Data

#### Insight:

Revenue inconsistencies were observed across Search and Email campaigns, indicating potential data quality or tracking issues.

<img src="screenshots/campaign_diagnostics.png" width="800"/>

#### ❓ Question 2: Which Marketing Channels Generate the Highest Revenue?

#### Insight

Email generates the highest revenue
Google Ads and TV follow closely
Facebook shows the lowest revenue contribution

<img src="screenshots/total_revenue_by_channel.png" width="800"/>

#### ❓ Question 3: Calculate ROI for Each Campaign (DAX)

#### DAX Formula Used

ROI = (SUM(Revenue) - SUM(Spend)) / SUM(Spend)

#### Insight

Influencer and Search campaigns show the highest ROI
Social Media has the lowest ROI

<img src="screenshots/roi_by_campaign_type.png" width="800"/>

#### ❓ Question 4: Analyze Conversion Rates Across Channels

#### Insight

Email has the highest conversion rate
YouTube and Instagram show lower conversion efficiency

<img src="screenshots/conversion_rate_by_channel.png" width="800"/>

#### ❓ Question 5: Univariate Analysis on Campaign Spend

#### Insight

Spend is evenly distributed across campaign types
High spend does not always result in higher ROI

<img src="screenshots/spend_by_campaign_type.png" width="800"/>

#### ❓ Question 6: Identify Underperforming Campaigns

#### Criteria

Low ROI

High spend with low revenue

Insight

Social Media campaigns underperform compared to others

<img src="screenshots/roi_by_campaign_type.png" width="800"/>

#### ❓ Question 7: Dashboard Design

#### Features

KPI Cards

Channel-wise analysis

Campaign-level drilldown

Interactive filters (Date, Channel, Campaign Type)

<img src="screenshots/dashboard_overview.png" width="800"/>

#### ❓ Question 8: Which Channels Should Receive Increased Investment?

#### Recommendation

Increase investment in Email and Search Ads

Optimize Social Media campaigns

Re-evaluate low-performing Facebook campaigns

<img src="screenshots/roi_by_channel.png" width="800"/>

#### ❓ Question 9: How Can Insights Improve Future Marketing Strategy?

Shift focus from spend-based to ROI-based decisions

Prioritize conversion efficiency

Continuously monitor performance using dashboards

#### 📂 Files Included

Power BI Dashboard (.pbix)

PDF Report

Dashboard Screenshots

#### 🚀 Outcome

This project demonstrates how Power BI can convert raw marketing data into actionable business insights, helping leadership maximize ROI and optimize marketing investments.
