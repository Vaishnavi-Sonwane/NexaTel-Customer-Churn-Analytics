# NexaTel Customer Churn Analytics

Public, privacy-sanitized version of the NexaTel telecom analytics dashboard. It explores churn, customer segments, service, network experience, retention campaigns and recurring revenue.

## Run locally

```bash
python -m pip install -r requirements-dashboard.txt
streamlit run app.py
```

The app loads only the dashboard tables in `data/clean/`. The public release omits raw source files and direct customer identifiers. Customer IDs have been replaced with random IDs so the dashboard can still join customer-level records.

## Sections

- Executive overview
- Customer and segments
- Service and support
- Network and regions
- Campaigns and revenue

The Dockerfile is included for container hosting. Metric definitions and limitations appear in the dashboard's Metric definitions & data notes section.

#Live Dashboard

Explore the interactive NexaTel Customer Churn Analytics Dashboard:

"View Live Dashboard" (https://nexatel-customer-churn-analytics-izbq76lanahuqzwgi5liae.streamlit.app/)

Key Features

- Executive overview of customer churn.
- Customer segmentation analysis.
- Churn trends and timeline.
- Regional and city-tier filters.
- Active subscribers and revenue exposure analysis.

Technology Stack: Python, Streamlit, Pandas, Plotly, Data Analytics.
