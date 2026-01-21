# MultiFlow Automation Suite

Complete n8n automation system for business operations with AI-powered workflows.

## 🚀 Quick Start

1. Import workflows into your self-hosted n8n instance
2. Configure credentials (see [CREDENTIALS.md](./CREDENTIALS.md))
3. Set environment variables
4. Activate workflows

## 📋 Workflows Included

| # | Workflow | Description | Trigger |
|---|----------|-------------|---------|
| 01 | **Lead Intake & Routing** | AI-scored lead capture with smart routing | Webhook |
| 02 | **CRM Sync** | Bi-directional GoHighLevel ↔ Airtable sync | Schedule/Webhook |
| 03 | **AI Content Creation** | Blog, social, email generation with OpenAI | Webhook |
| 04 | **Meeting Summaries** | Fireflies → AI analysis → Task creation | Webhook |
| 05 | **Marketing Automations** | Email/SMS campaigns via GoHighLevel | Webhook/Schedule |
| 06 | **Follow-ups & Reminders** | Urgency-based notification system | Schedule/Webhook |
| 07 | **SOP Generation** | AI-generated Standard Operating Procedures | Webhook |
| 08 | **Data Cleanup & Sync** | Validation, dedup, standardization | Schedule/Webhook |

## 🔌 Integrations

- **GoHighLevel** - CRM, Email, SMS
- **OpenAI** - GPT-4o for AI features
- **Airtable** - Database/CRM supplement
- **Google Sheets** - Logging and reporting
- **Notion** - Document storage (SOPs, meeting notes, content)
- **Fireflies.ai** - Meeting transcription
- **ClickUp** - Task management (alternative to Notion)
- **SMTP** - Email notifications

## 📁 Project Structure

```
├── workflows/           # n8n workflow JSON files
├── docs/               # Documentation
│   ├── README.md       # This file
│   ├── SETUP.md        # Setup instructions
│   └── CREDENTIALS.md  # API credential guide
└── templates/
    ├── prompts/        # AI prompt templates
    └── schemas/        # Data schemas
```

## ⚡ Environment Variables

Set these in n8n Settings → Variables:

| Variable | Description |
|----------|-------------|
| `GHL_LOCATION_ID` | GoHighLevel sub-account location ID |
| `CONTENT_REVIEW_EMAIL` | Email for content review notifications |
| `SOP_REVIEW_EMAIL` | Email for SOP review notifications |
| `DATA_ADMIN_EMAIL` | Email for data cleanup reports |

## 📖 Documentation

- [Setup Guide](./SETUP.md) - Step-by-step installation
- [Credentials Guide](./CREDENTIALS.md) - API key configuration

## 🔗 Webhook Endpoints

After activation, your webhooks will be:

```
https://your-n8n.com/webhook/lead-intake
https://your-n8n.com/webhook/crm-sync-trigger
https://your-n8n.com/webhook/content-brief
https://your-n8n.com/webhook/fireflies-webhook
https://your-n8n.com/webhook/marketing-trigger
https://your-n8n.com/webhook/schedule-reminder
https://your-n8n.com/webhook/generate-sop
https://your-n8n.com/webhook/trigger-cleanup
```

## 📝 License

Private - For internal business use only.
