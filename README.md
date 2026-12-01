# Automate AI Upwork proposal generation with Apify, Google Gemini & Sheets

Scrape matching Upwork job listings with Apify, draft a personalized proposal for each using Google Gemini, and store the drafts in Google Sheets for review.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/8015-automate-ai-upwork-proposal-generation-with-apify-google-gemini-and-sheets/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Automate AI Upwork proposal generation with Apify, Google Gemini & Sheets workflow in the n8n editor](workflow-canvas.png)

This n8n template from Intuz provides a complete and automated solution for finding relevant Upwork jobs and generating highly-personalized, knowledge-base-driven proposals using AI.

This workflow acts as an autonomous agent, handling everything from job discovery to drafting the final proposal text, ready for you to review and submit.

## Who's this workflow for?

* Freelancers & Consultants
* Digital Agencies
* Business Development Teams
* Sales Professionals

## How it works

### 1. Scrape Upwork for New Jobs

The workflow starts by running an Apify actor to scrape Upwork based on your defined criteria, including keywords, categories, payment verification, and more.

### 2. Log Jobs to Google Sheets

The newly found job opportunities are automatically saved as new rows in a Google Sheet, creating a central dashboard for tracking. A notification is sent confirming the new jobs found.

### 3. Trigger AI Proposal Generation

The workflow then reads the new jobs from the sheet and, for each one that hasn't been applied for, triggers the AI.

### 4. Craft a Knowledge-Based Proposal

It sends the job details to a Google Gemini AI model. The AI uses a detailed, built-in **"Company Knowledge Base"** which you can customize to write a comprehensive and relevant proposal. It addresses client questions, highlights relevant experience, and suggests a timeline.

### 5. Save the Proposal Draft

The AI-generated proposal is saved back into the Google Sheet in the corresponding job row.

### 6. Final Notification

A final email is sent to notify you that the proposals are ready, including a link to the sheet for final review and submission on Upwork.

## Setup Instructions

### 1. Apify Configuration

* In the **"Run Upwork Actor..."** node, connect your Apify account.
* We have used this Apify scraper — [Upwork Extractor](https://apify.com/jupri/upwork).
* In the **Custom Body** field, customize the search parameters, such as category and `search.any` keywords, to match the jobs you are looking for.

### 2. Google Gemini AI Configuration

* In the **Google Gemini Chat Model** node, connect your Google Gemini (PaLM) API account.
* Crucially: In the **Proposal Crafting** node, edit the prompt to replace the **"Company Knowledge Base"** with your own company's details, services, and project examples. This is essential for personalizing the proposals.

### 3. Google Sheets Setup

* Connect your Google Sheets account.
* In all three Google Sheets nodes, select your credentials and update the Document ID and Sheet Name to point to your Upwork tracking sheet.

### 4. Gmail Configuration

* In both Gmail nodes, connect your account and update the `sendTo` email address to your own.

### 5. Execute the Workflow

Click **"Execute workflow"** to run the entire job scraping and proposal generation process.

## Key Requirements to Use This Template

* **n8n Instance:** An active n8n account (Cloud or self-hosted).
* **Apify Account:** An active Apify account with an API key and sufficient credits/subscription to run the **"Upwork Extractor"** actor.
* **Google Account & Sheet:** A pre-made Google Sheet with columns for Title, URL, Description, Skills, Questions, Applied, and Proposal Template.
* **Google Gemini AI Account:** A Google Cloud account with the Vertex AI API (for Gemini models) enabled and an associated API Key.
* **Gmail Account:** A Gmail account to send and receive notifications about the workflow's progress.

## FAQ

**Is this template free to use?**
Yes. It's an open-source n8n workflow published by Intuz — copy the workflow JSON from this repo and import it into your own n8n instance at no cost.

**Do I need a paid n8n plan to run this?**
No. It runs on n8n's free self-hosted Community Edition or on n8n Cloud. You'll need your own credentials for the services this workflow connects to, not a specific n8n pricing tier.

**Does it submit proposals automatically?**
No — it scrapes matching Upwork job listings via Apify, uses Google Gemini to draft a personalized proposal for each, and stores the drafts in Google Sheets for you to review and submit yourself.

## Related n8n templates from Intuz

- [Automate cold outreach with email personalization using Gemini and Google Sheets](https://github.com/Intuz-production/Personalized-Sales-Outreach-Automation-with-AI)
- [Hyper-personalize email outreach with AI, Gmail, and Google Sheets](https://github.com/Intuz-production/Cold-Email-Personalization-Automation)
- [Sync new subscribers from Google Sheets to MailerLite without duplicates](https://github.com/Intuz-production/Sync-subscribers-to-MailerLite)

See all of Intuz's free n8n templates: https://www.intuz.com/n8n-workflow-automation-templates/

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
