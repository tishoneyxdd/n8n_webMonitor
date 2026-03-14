# AI-Powered Incident Monitoring System

> Automatically detects website failures, diagnoses them with Google Gemini AI, creates GitHub issues, sends Telegram alerts, and logs everything to Google Sheets — fully automated, zero manual intervention.

![n8n](https://img.shields.io/badge/Built%20with-n8n-orange?style=flat-square)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Free](https://img.shields.io/badge/Cost-100%25%20Free-brightgreen?style=flat-square)

---

## What It Does

Most teams rely on engineers manually checking dashboards or waiting for user complaints to discover incidents. This system eliminates that entirely.

Every 5 minutes it:

1. **Pings your website** — checks HTTP status and response
2. **Detects failures** — any non-200 response triggers the pipeline
3. **Diagnoses with AI** — sends incident data to Google Gemini, gets back severity, root cause, impact, and fix steps
4. **Creates a GitHub issue** — auto-titled, fully documented incident ticket with AI diagnosis inside
5. **Alerts via Telegram** — instant message to your phone with the full diagnosis
6. **Logs to Google Sheets** — permanent incident record for reporting and trend analysis

---

## System Architecture

```
Schedule Trigger (every 5 min)
        ↓
HTTP Request → checks target website
        ↓
IF node → status != 200?
        ↓ (true)
Edit Fields → packages incident data
        ↓
Google Gemini AI → diagnoses the incident
        ↓
Merge Data → combines incident + AI diagnosis
        ↓
Code node → strips markdown from AI response
        ↓
    ┌───┴───┐
    ↓       ↓
GitHub    Telegram
Issue     Alert
    ↓
Google Sheets
   Log
```

---

## Tech Stack

| Tool | Purpose | Cost |
|------|---------|------|
| [n8n](https://n8n.io) | Workflow automation engine | Free (self-hosted) |
| [Google Gemini 2.5 Flash](https://aistudio.google.com) | AI incident diagnosis | Free tier |
| [GitHub Issues API](https://github.com) | Incident ticketing | Free |
| [Telegram Bot API](https://core.telegram.org/bots) | Real-time alerts | Free |
| [Google Sheets API](https://sheets.google.com) | Incident logging | Free |

**Total running cost: $0**

---

## Prerequisites

- Node.js v18+ installed
- A Google account (for Gemini API + Google Sheets)
- A GitHub account
- A Telegram account

---

## Setup Guide

### 1. Install n8n

```bash
npm install -g n8n
n8n start
```

Open `http://localhost:5678` in your browser and create a local account.

### 2. Get your free Gemini API key

1. Go to [https://aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Click **Create API key**
3. Copy the key — no credit card required

### 3. Create a Telegram bot

1. Open Telegram → search `@BotFather`
2. Send `/newbot` and follow the prompts
3. Copy your bot token
4. Get your Chat ID by opening:
   ```
   https://api.telegram.org/botYOUR_TOKEN/getUpdates
   ```
   Send your bot a message first, then look for `"chat": {"id": ...}` in the response

### 4. Create a GitHub repo for incident tracking

1. Go to [https://github.com/new](https://github.com/new)
2. Name it `incident-tracker`, set to Public
3. Go to [https://github.com/settings/tokens/new](https://github.com/settings/tokens/new)
4. Create a token with `repo` scope
5. Copy the `ghp_...` token

### 5. Create a Google Sheet

1. Go to [https://sheets.google.com](https://sheets.google.com)
2. Create a new sheet named `Incident Log`
3. Add these headers in Row 1:
   ```
   Timestamp | URL | Status Code | Error Type | Error Message | AI Diagnosis
   ```

### 6. Import the workflow

1. In n8n, click **Workflows** → **Import from file**
2. Upload `WebMonitor.json` from this repo
3. Add your credentials for each node:
   - **Google Gemini node** → paste Gemini API key
   - **GitHub node** → paste GitHub personal access token
   - **Telegram node** → paste bot token
   - **Google Sheets node** → connect via OAuth2
4. Update the target URL in the HTTP Request node to your website
5. Click **Activate** (top right toggle)

---

## Workflow Nodes Explained

### Schedule Trigger
Fires every 5 minutes automatically. Configurable to any interval.

### HTTP Request
Sends a GET request to the target URL with a 10-second timeout. Configured with `continueErrorOutput` so connection failures (DNS errors, timeouts) are also caught and processed.

### IF Node
Checks if `error.status != 200`. Routes to the failure pipeline on any non-200 response.

### Edit Fields
Packages clean incident data into a structured object:
- URL, status code, error type, error message, timestamp

### Google Gemini (Message a Model)
Sends the incident details to `gemini-2.5-flash` with an SRE-style prompt requesting:
- Severity (P1/P2/P3)
- Likely cause
- Impact assessment
- Recommended fix steps
- Estimated resolution time

### Merge Data
Combines the original incident fields from Edit Fields with Gemini's AI diagnosis into one unified object passed downstream.

### Code (JavaScript)
Strips markdown formatting (`**bold**`, `_italic_`, backticks) from Gemini's response so Telegram renders it cleanly as plain text.

### Create GitHub Issue
Creates a new issue in `incident-tracker` repo with:
- Auto-generated title: `[Error Type] URL is down`
- Full incident report in the body
- Complete AI diagnosis

### Telegram Alert
Sends an instant message with incident summary and AI diagnosis to your phone.

### Google Sheets Log
Appends one row per incident to the Incident Log spreadsheet for historical tracking and reporting.

---

## Sample Output

### Telegram Alert
```
🚨 INCIDENT DETECTED

URL: https://yoursite.com
Status: 503
Error Type: Server Error
Time: 2026-03-14T10:30:00.000Z

🤖 AI DIAGNOSIS:
1. SEVERITY: P1
2. LIKELY CAUSE: The origin server is unavailable, likely due to resource exhaustion or a crashed application process.
3. IMPACT: All users are unable to access the service, resulting in complete outage.
4. RECOMMENDED FIX:
   - Check server process status and restart if needed
   - Review server logs for OOM or crash errors
   - Scale up server resources if traffic spike is the cause
5. ESTIMATED RESOLUTION TIME: 15-30 minutes

🎫 GitHub Ticket: https://github.com/youruser/incident-tracker/issues
```

### GitHub Issue
```markdown
## Incident Report

**URL:** https://yoursite.com
**Status Code:** 503
**Error Type:** Server Error
**Error Message:** Status 503 - AxiosError: Server returned error response.
**Detected At:** 2026-03-14T10:30:00.000Z

## AI Diagnosis
1. SEVERITY: P1
2. LIKELY CAUSE: ...
...

---
*Auto-generated by n8n monitoring system*
```

---

## Customization

### Monitor multiple websites
Duplicate the HTTP Request + IF + Edit Fields nodes for each URL, then merge all failure paths into a single Gemini node.

### Change check frequency
Click the Schedule Trigger node → change the interval (minimum 1 minute recommended).

### Add more alert channels
After the Code node, add parallel branches for:
- Email (use Gmail node)
- Slack (use Slack node)
- Discord (use HTTP Request to webhook URL)

### Change the AI model
In the Google Gemini node, switch from `gemini-2.5-flash` to `gemini-1.5-pro` for more detailed diagnoses (still free tier).

---

## Skills Demonstrated

- **Workflow automation** with n8n
- **AI API integration** (Google Gemini)
- **REST API usage** (GitHub, Telegram, Google Sheets)
- **Error handling** in automated pipelines
- **SRE / DevOps practices** — incident detection, triage, ticketing
- **JavaScript** — data transformation in Code nodes
- **OAuth2 authentication** setup
- **Free-tier cloud services** architecture

---

## License

MIT — free to use, modify, and distribute.

---

## Author

Built by [@tishoneyxdd](https://github.com/tishoneyxdd)
