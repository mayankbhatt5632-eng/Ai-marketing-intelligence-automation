# AI Marketing Intelligence Automation System

An automated marketing intelligence workflow built with **n8n, JavaScript, Google Sheets, and Gmail** to transform campaign performance data into actionable marketing recommendations.

## 🎯 Problem

Marketing teams often spend time manually reviewing campaign performance, calculating key metrics, identifying campaign performance, and preparing reports.

This project automates that workflow so that campaign data can be processed and reported automatically.

## 💡 Solution

The system retrieves marketing campaign data from Google Sheets, calculates performance metrics using JavaScript, generates a recommendation based on ROI, stores the processed insight, and sends an automated report through Gmail.

### Workflow

```text
Schedule Trigger
       ↓
Get Campaign Data
       ↓
JavaScript Analytics
       ↓
Campaign Insights → Google Sheets
       ↓
Automated Gmail Report
```

## ⚙️ How It Works

### 1. Schedule Trigger

Starts the workflow automatically according to the configured schedule.

### 2. Google Sheets — Marketing Data

The workflow retrieves campaign-level data including:

* Campaign
* Channel
* Spend
* Clicks
* Conversions
* Revenue

### 3. JavaScript Analytics

The JavaScript node processes each campaign and calculates:

* CTR
* Conversion Rate
* CAC
* ROI

It also generates a recommendation using ROI-based business rules:

* ROI > 1.5 → **Increase budget**
* ROI > 1 → **Optimize creatives**
* Otherwise → **Reduce spend**

### 4. Google Sheets — Campaign Insights

The processed campaign, ROI, and recommendation are appended to an insights sheet.

### 5. Gmail Reporting

The workflow automatically generates and sends a marketing intelligence report containing campaign performance and recommendations.

## 🛠️ Technology Stack

| Technology    | Purpose                                  |
| ------------- | ---------------------------------------- |
| n8n           | Workflow automation and orchestration    |
| Google Sheets | Marketing data input and insight storage |
| JavaScript    | Analytics and recommendation logic       |
| Gmail         | Automated report delivery                |

## 📊 Example Business Flow

```text
Marketing Data
      ↓
Performance Metrics
      ↓
ROI Analysis
      ↓
Business Recommendation
      ↓
Automated Report
```

The goal is to move from **raw marketing data → actionable insight → automated communication**.

## 🤖 Why an LLM Was Not Used in Version 1

The initial version intentionally uses deterministic JavaScript logic rather than an LLM.

The core calculations and ROI-based recommendations can be handled reliably using straightforward business rules. Introducing an LLM for these calculations would add unnecessary complexity.

An LLM could be added in a future version for:

* Natural-language campaign analysis
* Explaining why a campaign is performing well or poorly
* Generating executive-level summaries
* Producing richer marketing recommendations

## 🚀 Future Improvements

* Add an LLM for qualitative campaign analysis
* Add dashboards for campaign trends
* Add anomaly detection for unusual performance
* Add more advanced budget allocation recommendations
* Integrate additional marketing data sources
* Add campaign-level alerts for significant performance changes

## 🎓 Product Perspective

This project was approached as an automation and decision-support problem rather than simply a technical workflow.

The objective was to reduce repetitive marketing reporting work and convert campaign performance data into information that can support marketing decisions.

## 📁 Repository Contents

* `AI-Marketing-Intelligence-Automation-GitHub-Safe.json` — sanitized n8n workflow export

## 🔐 Security

The workflow export in this repository has been sanitized to remove personal credentials, private connection details, and account-specific information.

## 👤 Project

**AI Marketing Intelligence Automation System**

Built using n8n, JavaScript, Google Sheets and Gmail.
