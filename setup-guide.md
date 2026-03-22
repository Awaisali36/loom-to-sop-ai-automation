# Setup Guide

## Prerequisites

- n8n instance (self-hosted or cloud)
- Google Workspace account (Drive + Docs API enabled)
- AssemblyAI account (free tier works for testing)
- Anthropic API key (Claude AI)
- Slack workspace with incoming webhook or bot token

---

## Step 1 — Google Drive Setup

Create two folders in Google Drive:

1. **Loom Recordings** — where team members drop new Loom files
2. **SOPs** — where completed Google Docs are moved after processing

Copy both folder IDs from the URL:
```
https://drive.google.com/drive/folders/{FOLDER_ID}
```

---

## Step 2 — n8n Credentials

Add the following credentials in n8n:

**Google Drive OAuth2**
- Enable Drive API in Google Cloud Console
- Add OAuth2 credentials with scope: `drive.file`, `drive.readonly`

**Google Docs OAuth2**
- Enable Docs API in Google Cloud Console
- Same OAuth2 app as Drive — add scope: `documents`

**AssemblyAI API**
- API Key from: app.assemblyai.com/account

**Anthropic API (Claude)**
- API Key from: console.anthropic.com

**Slack**
- Create an incoming webhook at: api.slack.com/apps
- Or use a Slack bot token with `chat:write` scope

---

## Step 3 — Import Workflow

1. In n8n → Workflows → Import
2. Upload `workflow/loom-to-sop.json`
3. Update the following nodes with your values:

| Node | Field to update |
|---|---|
| Google Drive Trigger | Folder ID → your Loom Recordings folder |
| Move File | Destination Folder ID → your SOPs folder |
| Slack | Channel → your team's review channel |

---

## Step 4 — Configure Claude Prompt

The Claude prompt is in `prompts/claude-sop-prompt.md`.

If you want to customize the SOP structure:
- Edit the section order in the system prompt
- Add company-specific formatting rules
- Update the example transformation to match your style

Paste the updated system prompt into the Claude node in n8n.

---

## Step 5 — Test

1. Record a short 2–3 minute Loom (any process)
2. Download the MP4 or upload the Loom share link
3. Drop the file into your Loom Recordings Google Drive folder
4. Watch the workflow trigger in n8n
5. Check Slack for the notification with Google Doc link
6. Review the generated SOP in Google Docs

---

## Supported File Types

| Format | Supported |
|---|---|
| MP4 | ✅ |
| MOV | ✅ |
| WebM | ✅ |
| MP3 / M4A (audio only) | ✅ |
| Loom share URL | ⚠️ Requires download step first |

---

## Troubleshooting

| Issue | Fix |
|---|---|
| Workflow not triggering | Check Google Drive polling interval in trigger node |
| AssemblyAI timeout | Large files (>1hr) may need increased wait time in polling node |
| Claude output malformed | Check prompt is pasted correctly with no truncation |
| Google Doc not created | Verify Docs API is enabled in Google Cloud Console |
| Slack not notifying | Re-check webhook URL or bot token scope |
