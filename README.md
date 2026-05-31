# Supply Chain Automation Pipeline

Automated data ingestion and KPI reporting 
system built with n8n, Microsoft SQL Server, 
and OpenRouter AI.

## Workflows

### 1. Data Ingestion Pipeline
- Trigger: Gmail (CSV attachment)
- Extracts and routes CSV files by filename
- Inserts into SQL Server automatically

### 2. Daily KPI Report
- Trigger: Schedule (every day 9am)
- Compares today vs yesterday KPIs
- AI generates HTML dashboard email

## Tech Stack
- n8n (automation)
- Microsoft SQL Server (Docker)
- OpenRouter AI
- Gmail API
- Azure Data Studio

## KPIs Tracked
- Total Revenue
- Products Sold
- Stock Levels
- Shipping Performance
- Defect Rates
- Manufacturing Costs
