# 📊 CFPB Consumer Complaints Analysis
### (Filtered Dataset: Money Transfer, Virtual Currency, Money Service, Student Loan, Debt/Credit Management)

This repository contains an exploratory analysis of consumer financial complaints using a filtered subset of the publicly available Consumer Financial Protection Bureau (CFPB) Consumer Complaint Database.  
To reduce the dataset size, I exported only the following product categories:

- Money Transfer / Virtual Currency / Money Service  
- Student Loan  
- Debt or Credit Management

The CFPB publishes complaint data daily and includes fields such as product, issue, company, response type, timeliness, state, ZIP code (with privacy masking), narrative text (if consumers opt in), and more. [1](https://www.thebricks.com/resources/best-free-ai-tools-for-excel)[2](https://digitrendz.blog/newswire/artificial-intelligence/85601/microsoft-office-adds-new-free-ai-features/)

---


## 🔍 Project Overview

The goal of this project was to analyze real consumer financial complaint data focusing on categories with high fraud, servicing, and repayment-related issues.  
I used Powerdrill Bloom, an AI-powered analysis tool, to automatically:

- Explore and clean the data  
- Identify trends, correlations, and anomalies  
- Generate visual summaries  
- Export insights directly to a PowerPoint report  

Powerdrill Bloom automatically analyzes Excel files, detects key patterns, and produces presentation-ready visuals. [3](https://catalog.data.gov/dataset/consumer-complaint-database)

The result is a professional, insight-driven report summarizing complaint patterns across several high-impact financial categories.

---

## 🧹 Data Source and Filtering Method

### Source  
CFPB Consumer Complaint Database  
https://www.consumerfinance.gov/data-research/consumer-complaints/

The CFPB complaint data is published only after the company responds or after 15 days and updates daily. [1](https://www.thebricks.com/resources/best-free-ai-tools-for-excel)  
ZIP codes may be partially masked for privacy based on population thresholds. [2](https://digitrendz.blog/newswire/artificial-intelligence/85601/microsoft-office-adds-new-free-ai-features/)

### Filtering  
To make the dataset manageable, I extracted only rows where Product was:

- Money transfer, virtual currency, or money service  
- Student loan  
- Debt or credit management

This results in a focused dataset highlighting:

- Fraud and authorization issues  
- Student loan servicing problems  
- Debt management dissatisfaction  
- Geographic hot spots  
- Company-level performance in response timeliness  

---

## 📈 Summary of Key Findings

All results come from the analysis and visualizations inside `customer-complaint report.pptx`.

### Dataset Overview
- Covers Nov 2025 through Feb 2026 with 13,609 total records and zero duplicates. [4](https://kennesawedu-my.sharepoint.com/personal/mwhit294_students_kennesaw_edu/_layouts/15/Doc.aspx?sourcedoc=%7B4DBDE55D-947B-4BF7-85AC-FC0C6A6C68BB%7D&file=customer-complaint%20report.pptx&action=edit&mobileredirect=true)  
- December 2025 recorded the highest complaint count at 5,228, a 47 percent increase from November. [4](https://kennesawedu-my.sharepoint.com/personal/mwhit294_students_kennesaw_edu/_layouts/15/Doc.aspx?sourcedoc=%7B4DBDE55D-947B-4BF7-85AC-FC0C6A6C68BB%7D&file=customer-complaint%20report.pptx&action=edit&mobileredirect=true)  

### Product-Level Insights
- Money transfer and virtual currency complaints were dominated by fraud or scam (2,376 complaints) and unauthorized transaction issues (1,592). [4](https://kennesawedu-my.sharepoint.com/personal/mwhit294_students_kennesaw_edu/_layouts/15/Doc.aspx?sourcedoc=%7B4DBDE55D-947B-4BF7-85AC-FC0C6A6C68BB%7D&file=customer-complaint%20report.pptx&action=edit&mobileredirect=true)  
- Student loan complaints were driven by lender or servicer problems (2,389 complaints). [4](https://kennesawedu-my.sharepoint.com/personal/mwhit294_students_kennesaw_edu/_layouts/15/Doc.aspx?sourcedoc=%7B4DBDE55D-947B-4BF7-85AC-FC0C6A6C68BB%7D&file=customer-complaint%20report.pptx&action=edit&mobileredirect=true)  

### Company-Level Performance
- Block Inc. had the highest number of complaints with 2,492 cases. [4](https://kennesawedu-my.sharepoint.com/personal/mwhit294_students_kennesaw_edu/_layouts/15/Doc.aspx?sourcedoc=%7B4DBDE55D-947B-4BF7-85AC-FC0C6A6C68BB%7D&file=customer-complaint%20report.pptx&action=edit&mobileredirect=true)  
- MOHELA showed a roughly 0.80 timely response rate, significantly underperforming peers. [4](https://kennesawedu-my.sharepoint.com/personal/mwhit294_students_kennesaw_edu/_layouts/15/Doc.aspx?sourcedoc=%7B4DBDE55D-947B-4BF7-85AC-FC0C6A6C68BB%7D&file=customer-complaint%20report.pptx&action=edit&mobileredirect=true)  
- A federal student loan servicer recorded 242 untimely responses, suggesting systemic issues. [4](https://kennesawedu-my.sharepoint.com/personal/mwhit294_students_kennesaw_edu/_layouts/15/Doc.aspx?sourcedoc=%7B4DBDE55D-947B-4BF7-85AC-FC0C6A6C68BB%7D&file=customer-complaint%20report.pptx&action=edit&mobileredirect=true)  

### Geographic Insights
- CA, TX, FL, NY, and GA accounted for about 42 percent of all complaints in this filtered dataset. [4](https://kennesawedu-my.sharepoint.com/personal/mwhit294_students_kennesaw_edu/_layouts/15/Doc.aspx?sourcedoc=%7B4DBDE55D-947B-4BF7-85AC-FC0C6A6C68BB%7D&file=customer-complaint%20report.pptx&action=edit&mobileredirect=true)  
- Data quality was strong with approximately 98 percent complete state data after standardization. [4](https://kennesawedu-my.sharepoint.com/personal/mwhit294_students_kennesaw_edu/_layouts/15/Doc.aspx?sourcedoc=%7B4DBDE55D-947B-4BF7-85AC-FC0C6A6C68BB%7D&file=customer-complaint%20report.pptx&action=edit&mobileredirect=true)  

---

## 🛠 Tools Used

### Powerdrill Bloom  
Used for automated data analysis, key metric detection, visualization, and slide export.  
Bloom automatically analyzes Excel files and generates insights and visual reports. [3](https://catalog.data.gov/dataset/consumer-complaint-database)  

### Microsoft Excel  
Used for loading, reviewing, and managing the filtered CSV.

### Microsoft PowerPoint  
Used to build the final stakeholder-ready report.

---

## 🎯 Purpose of This Project

This project demonstrates:

- Effective use of AI-powered analytics for real-world datasets  
- Ability to interpret regulatory-grade financial complaint data  
- Skills in presenting findings clearly through a professional slide deck  
- Familiarity with industry data sources and complaint taxonomies  

Although the cleaning and exploration were automated by Bloom, the focus of this project is on interpreting insights, building a compelling narrative, and understanding real consumer financial issues.

---
