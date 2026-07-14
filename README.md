## Quick Overview

This workflow collects income, savings, investment, and expense data through an n8n Form, calculates a financial health score, generates personalized financial advice using Groq, stores the results in Google Sheets, and posts a formatted summary and expense alert to Slack.

## How It Works

1. Receives financial inputs (monthly income, savings, investments, and expenses) through an n8n Form submission.
2. Normalizes the submitted values and calculates savings and investment ratios.
3. Validates that all required numeric inputs are present and greater than zero before continuing.
4. Computes savings, investment, and expense scores, derives an overall financial health score, and assigns a status (**Excellent**, **Good**, or **Needs Improvement**).
5. Uses the Groq Chat Model to generate 1–2 lines of personalized financial advice based on the calculated financial health score.
6. Evaluates expense levels against income to create an expense alert, then appends the results to Google Sheets and posts a formatted summary to a Slack channel.

## Requirements to Use This Workflow

- **[n8n account (Self-hosted or Cloud)](https://n8n.partnerlinks.io/om1efg2qgvwi)**
- **Groq API** credentials for AI-generated financial advice
- **Google Sheets** account for storing financial assessment records
- **Slack** workspace for automated notifications
- An **n8n Form Trigger** to collect financial information from users

## Setup

1. Configure the **n8n Form Trigger** fields as required and share the form URL with users who will submit their financial information.
2. Add a **Groq API** credential and select the model used for generating personalized financial advice.
3. Add **Google Sheets OAuth2** credentials, select the target spreadsheet and worksheet, and ensure it contains columns for **income**, **saved**, **invested**, **expenses**, **scores**, **status**, and **date**.
4. Add **Slack** credentials, choose the target channel, and customize the notification message format if required.

## Need Help?

Need assistance implementing or customizing this workflow? **WeblineIndia** specializes in building AI-powered financial automation workflows with n8n.

Our experts can help you:

- Customize this workflow for personal finance, wealth management, or financial advisory platforms.
- Integrate banking APIs, CRMs, spreadsheets, and other financial systems.
- Build AI-powered financial planning, reporting, and analytics workflows.
- Automate notifications, dashboards, and operational processes.
- Develop scalable, enterprise-grade n8n automations tailored to your business requirements.

**Helpful Resources:**

- **Contact Us:** https://www.weblineindia.com/contact-us.html
- **n8n Automation Services:** https://www.weblineindia.com/n8n-automation/
- **Process Automation Solutions:** https://www.weblineindia.com/process-automation-solutions.html
- **Hire n8n Developers:** https://www.weblineindia.com/hire-n8n-developers/
