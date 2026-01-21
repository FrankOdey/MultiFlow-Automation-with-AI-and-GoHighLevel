# Credentials Configuration Guide

Complete guide for setting up all required API credentials in n8n.

---

## GoHighLevel (Required)

### OAuth2 Setup
1. Go to GoHighLevel → Settings → API Keys
2. Create a new API key or use OAuth2
3. In n8n, create credential: **GoHighLevel OAuth2**
   - Client ID: (from GHL)
   - Client Secret: (from GHL)
   - Scope: `contacts.readonly contacts.write`

### Finding Your Location ID
1. Log into GoHighLevel
2. Select your sub-account
3. The URL will contain: `.../location/LOCATION_ID/...`
4. Copy this ID and set as environment variable `GHL_LOCATION_ID`

---

## OpenAI (Required)

### API Key Setup
1. Go to [platform.openai.com](https://platform.openai.com)
2. Navigate to API Keys
3. Create new secret key
4. In n8n, create credential: **OpenAI API**
   - API Key: `sk-...`

### Recommended Settings
- Model: `gpt-4o` or `gpt-4o-mini`
- Keep usage limits to control costs

---

## Airtable (Required for CRM Sync & Reminders)

### Personal Access Token
1. Go to [airtable.com/create/tokens](https://airtable.com/create/tokens)
2. Create new token with scopes:
   - `data.records:read`
   - `data.records:write`
   - `schema.bases:read`
3. Add your base to the token's access
4. In n8n, create credential: **Airtable Personal Access Token**

### Finding Base ID
1. Open your Airtable base
2. Go to Help → API documentation
3. Base ID starts with `app...`

---

## Google Sheets (Required for Logging)

### OAuth2 Setup
1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create or select a project
3. Enable Google Sheets API
4. Create OAuth2 credentials (Web application)
5. Add redirect URI: `https://your-n8n.com/rest/oauth2-credential/callback`
6. In n8n, create credential: **Google Sheets OAuth2**

### Finding Sheet ID
The Sheet ID is in the URL:
```
https://docs.google.com/spreadsheets/d/SHEET_ID_HERE/edit
```

---

## Notion (Required for Content & SOPs)

### Integration Setup
1. Go to [notion.so/my-integrations](https://www.notion.so/my-integrations)
2. Create new integration
3. Copy the Internal Integration Token
4. In n8n, create credential: **Notion API**

### Share Databases with Integration
1. Open each database you'll use (Content, Meeting Notes, SOPs)
2. Click Share → Invite → Select your integration

### Finding Database ID
Open database in Notion, the ID is in the URL:
```
https://notion.so/workspace/DATABASE_ID_HERE?v=...
```

---

## Fireflies.ai (Required for Meeting Summaries)

### API Key Setup
1. Go to Fireflies → Settings → Developer
2. Generate API key
3. In n8n, create credential: **HTTP Header Auth**
   - Name: `Authorization`
   - Value: `Bearer YOUR_API_KEY`

### Webhook Configuration
1. In Fireflies → Settings → Integrations → Webhooks
2. Add URL: `https://your-n8n.com/webhook/fireflies-webhook`
3. Select events: Transcription Complete

---

## SMTP (Optional - for email notifications)

### Generic SMTP
1. Get SMTP credentials from your email provider
2. In n8n, create credential: **SMTP**
   - Host: `smtp.yourprovider.com`
   - Port: `587` (TLS) or `465` (SSL)
   - User: Your email
   - Password: App password or API key

### Common Providers
| Provider | Host | Port |
|----------|------|------|
| Gmail | smtp.gmail.com | 587 |
| SendGrid | smtp.sendgrid.net | 587 |
| Mailgun | smtp.mailgun.org | 587 |

---

## Slack (Optional - for notifications)

### OAuth2 Setup
1. Go to [api.slack.com/apps](https://api.slack.com/apps)
2. Create new app → From scratch
3. Add OAuth scopes: `chat:write`, `channels:read`
4. Install to workspace
5. In n8n, create credential: **Slack OAuth2**

---

## ClickUp (Alternative to Notion for tasks)

### API Token Setup
1. Go to ClickUp → Settings → Apps
2. Generate API Token
3. In n8n, create credential: **ClickUp API**

### Finding List ID
1. Open your list in ClickUp
2. Click the three dots → Copy Link
3. List ID is in the URL

---

## Credential ID Mapping

After creating credentials, update the workflow JSON files:

| Placeholder | Replace With |
|-------------|--------------|
| `OPENAI_CREDENTIAL_ID` | Your OpenAI credential ID |
| `GHL_CREDENTIAL_ID` | Your GoHighLevel credential ID |
| `AIRTABLE_CREDENTIAL_ID` | Your Airtable credential ID |
| `GOOGLE_SHEETS_CREDENTIAL_ID` | Your Google Sheets credential ID |
| `NOTION_CREDENTIAL_ID` | Your Notion credential ID |
| `FIREFLIES_CREDENTIAL_ID` | Your Fireflies credential ID |
| `SMTP_CREDENTIAL_ID` | Your SMTP credential ID |
| `SLACK_CREDENTIAL_ID` | Your Slack credential ID |
| `CLICKUP_CREDENTIAL_ID` | Your ClickUp credential ID |

To find credential IDs in n8n:
1. Go to Credentials
2. Click on a credential
3. The ID is in the URL: `/credentials/CREDENTIAL_ID`
