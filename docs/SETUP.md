# Setup Guide

Step-by-step instructions for deploying the MultiFlow Automation Suite.

## Prerequisites

- Self-hosted n8n instance (Docker or npm)
- Admin access to configure credentials
- API access to required services

## Step 1: Import Workflows

1. Open your n8n instance
2. Go to **Settings** → **Import from File**
3. Import each workflow from the `workflows/` folder:
   - `01-lead-intake-routing.json`
   - `02-crm-sync.json`
   - `03-ai-content-creation.json`
   - `04-meeting-summaries.json`
   - `05-marketing-automations.json`
   - `06-followups-reminders.json`
   - `07-sop-generation.json`
   - `08-data-cleanup-sync.json`

## Step 2: Configure Credentials

See [CREDENTIALS.md](./CREDENTIALS.md) for detailed instructions on setting up:
- GoHighLevel OAuth2
- OpenAI API
- Airtable Token
- Google Sheets OAuth2
- Notion Integration
- Fireflies API
- SMTP (optional)
- Slack (optional)

## Step 3: Set Environment Variables

In n8n, go to **Settings** → **Variables** and add:

```
GHL_LOCATION_ID = your-ghl-location-id
CONTENT_REVIEW_EMAIL = content-team@yourcompany.com
SOP_REVIEW_EMAIL = operations@yourcompany.com
DATA_ADMIN_EMAIL = admin@yourcompany.com
```

## Step 4: Update Workflow Settings

Each workflow has placeholder IDs that need to be replaced:

### Google Sheets
Replace `YOUR_GOOGLE_SHEET_ID` with your actual Sheet IDs:
- Create a Google Sheet with tabs: `Leads`, `Sync Log`, `Campaign Log`, `SOP Log`, `Duplicate Report`, `Cleanup Reports`

### Airtable
Replace `YOUR_AIRTABLE_BASE_ID` with your base ID:
- Create tables: `Contacts`, `Reminders`

### Notion
Replace `YOUR_NOTION_DATABASE_ID` with your database IDs:
- Create databases for: Content, Meeting Notes, SOPs

### ClickUp (if using instead of Notion)
Replace `YOUR_CLICKUP_LIST_ID` with your list ID

## Step 5: Configure External Services

### Fireflies.ai
1. Go to Fireflies → Settings → Integrations → Webhooks
2. Add webhook URL: `https://your-n8n.com/webhook/fireflies-webhook`
3. Select trigger: "Transcription Complete"

### GoHighLevel
1. Ensure your sub-account has API access enabled
2. Note your Location ID from the URL when in your sub-account

## Step 6: Test Each Workflow

Before activating, test with sample data:

### Test Lead Intake
```bash
curl -X POST https://your-n8n.com/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","firstName":"Test","company":"TestCorp"}'
```

### Test Content Creation
```bash
curl -X POST https://your-n8n.com/webhook/content-brief \
  -H "Content-Type: application/json" \
  -d '{"topic":"Test Blog Post","contentType":"blog","tone":"professional"}'
```

## Step 7: Activate Workflows

1. Open each workflow
2. Toggle the **Active** switch
3. Verify webhook URLs are generated

## Troubleshooting

### Credential Errors
- Ensure all credential IDs in workflows match your configured credentials
- Check API key permissions and scopes

### Webhook Not Responding
- Verify n8n is publicly accessible (or use ngrok for testing)
- Check firewall rules for incoming webhooks

### Rate Limits
- OpenAI: Add delays between requests if processing many items
- GoHighLevel: Respect API rate limits (check GHL documentation)

## Support

For issues with specific integrations, refer to:
- [n8n Documentation](https://docs.n8n.io)
- [GoHighLevel API Docs](https://highlevel.stoplight.io)
- [OpenAI API Reference](https://platform.openai.com/docs)
