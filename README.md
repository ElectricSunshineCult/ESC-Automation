# ESC Music Release Automation

Complete automation system for Electric Sunshine Cult music release workflow.

## Files Included

```
ESC_Automation_v4_Optimized.gs    - Main Google Apps Script (paste into Apps Script editor)
ESC_Automation_Test_Guide.md      - Testing instructions
README.md                         - This file
```

## Quick Setup

### 1. Google Apps Script Setup

1. Open your Google Sheet
2. Go to **Extensions → Apps Script**
3. Create new project
4. Copy/paste `ESC_Automation_v4_Optimized.gs` code
5. Update CONFIG section with your API keys:
   - `DISCORD_WEBHOOK_URL`
   - `OPENAI_API_KEY`
6. Run `setupOptimized()` function

### 2. Required API Keys

- **Discord Webhook**: Server Settings → Integrations → Webhooks → New Webhook
- **OpenAI API Key**: https://platform.openai.com/api-keys

### 3. Google Drive

- Folder ID: `120tM90lfHYKjiTfnBIf9Xjy4s0BLDzYU` (Track Submissions)

## Features

- ✅ Auto folder creation (10 subfolders)
- ✅ AI content generation (SoundCloud, YouTube, Social, Vizzy)
- ✅ Discord notifications
- ✅ Status tracking (16 stages)
- ✅ Asset validation
- ✅ Performance analytics
- ✅ Catalog ID system
- ✅ Multi-track release support (EPs, LPs)

## Workflow

1. Artist submits via Wix Form → Goes to Google Sheet
2. A&R reviews → Changes status to "Approved"
3. Automation creates folder → Generates AI content
4. Upload assets → Update status
5. Distribution → Pre-save → Release
6. Post-release content auto-generated

## Support

For issues/questions, contact the development team.

---

**Version:** 4.0 (Optimized)  
**Date:** March 2026  
**Author:** MiniMax Agent
