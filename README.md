# Loom → SOP Automation with AI Transcription & Structuring
### Record It Once. Get a Formatted SOP. Automatically.

<div align="center">

![Type](https://img.shields.io/badge/Type-Delivered%20Client%20System-%233A7CFF?style=for-the-badge)
&nbsp;
![Speed](https://img.shields.io/badge/80%20min%20→%205%20min-94%25%20Faster-%2300C853?style=for-the-badge)
&nbsp;
![Effort](https://img.shields.io/badge/Manual%20Effort-Zero-%23FF6B35?style=for-the-badge)

</div>

<br/>

---

## What This Is

A fully automated SOP generation pipeline built for **Reprise AI** — a Loom recording lands in Google Drive and within minutes a clean, structured Standard Operating Procedure exists in Google Docs, ready for review.

AssemblyAI transcribes the audio. Claude AI strips the conversational language and rebuilds it as a proper document. Slack notifies the team. The file moves itself to the right folder.

No transcription. No editing. No formatting. No bottleneck.

<br/>

---

## Why This Matters

> The person with the most process knowledge is usually the worst at writing it down.

SOPs don't get written because writing them is slow and painful. The expert records a Loom because it's fast — but then that recording sits in a folder, unwatched, while the knowledge stays locked in one person's head.

```
  Average SOP documentation time (manual):
  ├── Watch recording back: 15 min
  ├── Transcribe or take notes: 25 min
  ├── Clean up conversational language: 15 min
  ├── Structure into proper sections: 15 min
  └── Format in Google Docs: 10 min
  = 80 minutes per SOP

  A team with 20 undocumented processes:
  = 26+ hours of documentation work sitting in a backlog

  Every week that backlog isn't cleared:
  = New hires onboarding without proper documentation
  = Processes done differently by different people
  = Knowledge walking out the door when someone leaves
```

This system clears the backlog — and keeps it clear.

<br/>

---

## Before vs. After

```
╔══════════════════════════════════════════════════════════════════╗
║                        BEFORE                                    ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║  Expert records Loom                                             ║
║       │                                                          ║
║       ▼                                                          ║
║  Loom sits in folder              ← (days pass)                  ║
║       │                                                          ║
║       ▼                                                          ║
║  Someone watches it back           ← 15 min                      ║
║       │                                                          ║
║       ▼                                                          ║
║  Manually transcribes / takes notes ← 25 min                     ║
║       │                                                          ║
║       ▼                                                          ║
║  Cleans up "um", "so", "like"      ← 15 min                      ║
║       │                                                          ║
║       ▼                                                          ║
║  Structures into SOP format        ← 15 min                      ║
║       │                                                          ║
║       ▼                                                          ║
║  Formats in Google Docs            ← 10 min                      ║
║                                                                  ║
║  TOTAL: 80 minutes    CONSISTENCY: Whoever wrote it    BACKLOG: Growing ║
╚══════════════════════════════════════════════════════════════════╝


╔══════════════════════════════════════════════════════════════════╗
║                         AFTER                                    ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║  Expert records Loom                                             ║
║       │                                                          ║
║       ▼                                                          ║
║  File lands in Google Drive                                      ║
║       │                                                          ║
║       ├──► AssemblyAI transcribes audio        ← 60–90 sec       ║
║       ├──► Claude AI structures into SOP       ← 15 sec          ║
║       ├──► Google Doc auto-generated           ← 5 sec           ║
║       ├──► File moved to SOP folder            ← 1 sec           ║
║       └──► Slack notification sent to team     ← 1 sec           ║
║                                                                  ║
║  TOTAL: ~5 minutes    CONSISTENCY: Always identical    BACKLOG: Zero ║
╚══════════════════════════════════════════════════════════════════╝
```

<br/>

---

## How It Works

```
┌──────────────────────────────────────────────────────────────────┐
│         LOOM RECORDING UPLOADED TO GOOGLE DRIVE FOLDER           │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
              Google Drive trigger detects new file
              Downloads audio/video file
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│                   ASSEMBLYAI TRANSCRIPTION                       │
│                                                                  │
│   Submits file to AssemblyAI                                     │
│   Polls for completion                                           │
│   Returns full raw transcript with timestamps                    │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│                  CLAUDE AI STRUCTURING                           │
│                                                                  │
│   INPUT:  Raw conversational transcript                          │
│                                                                  │
│   OUTPUT: Structured SOP with:                                   │
│   ├── Title                                                      │
│   ├── Purpose                                                    │
│   ├── Prerequisites                                              │
│   ├── Step-by-step instructions (numbered)                       │
│   └── Notes / edge cases                                         │
│                                                                  │
│   Removes: filler words, repetition,                             │
│             conversational asides, "um / uh / so"               │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
              Google Docs API creates formatted document
              with proper headings and numbered steps
                           │
                    ┌──────┴──────┐
                    ▼             ▼
             Move original    Send Slack
             file to SOP      notification
             folder           with Doc link
```

<br/>

---

## SOP Output Structure

Every generated SOP follows an identical, consistent format:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[SOP TITLE — extracted from recording context]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PURPOSE
Brief description of what this process achieves and why it exists.

PREREQUISITES
• What the user needs before starting
• Any access, tools, or context required

STEP-BY-STEP INSTRUCTIONS

  Step 1 — [Action]
  Clear instruction. What to do, where to find it, what it looks like.

  Step 2 — [Action]
  ...

  Step N — [Final action / confirmation]

NOTES
Any edge cases, warnings, or exceptions called out in the recording.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Auto-generated from Loom recording · Reprise AI SOP System
```

<br/>

---

## Results

| Metric | Before | After |
|---|---|---|
| Time per SOP | **80 minutes** | **5 minutes** |
| Manual effort | High | **Zero** |
| SOP consistency | Depends on author | **Identical structure every time** |
| Documentation backlog | Growing | **Cleared automatically** |
| Onboarding readiness | Delayed | **Immediate** |
| Filler words in docs | Present | **None — Claude removes them** |

<br/>

---

## Tech Stack

| Layer | Tool | Purpose |
|---|---|---|
| **Orchestration** | n8n | Workflow automation and file monitoring |
| **Trigger** | Google Drive API | New Loom file detection |
| **Transcription** | AssemblyAI | Audio-to-text with high accuracy |
| **AI Structuring** | Claude AI | Raw transcript → formatted SOP |
| **Document Output** | Google Docs API | Auto-generated formatted document |
| **File Management** | Google Drive | Move to SOP folder on completion |
| **Notification** | Slack | Team alert with direct Doc link |

<br/>

---

## Repository Structure

```
📁 loom-to-sop-ai-automation/
├── 📄 README.md
├── 📁 workflow/
│   └── loom-to-sop.json               ← n8n workflow export
├── 📁 prompts/
│   └── claude-sop-prompt.md           ← Claude structuring prompt
└── 📁 docs/
    └── setup-guide.md                 ← Configuration instructions
```

<br/>

---

## Built by Trilles AI

This system was designed and delivered by **[Awais Ali](https://www.linkedin.com/in/awais-ali-tillesai)**, CEO & Co-Founder of **[Trilles AI](https://www.trillesai.com)**.

If your team's process knowledge lives in Loom recordings and people's heads instead of documentation — this is exactly what we build.

<div align="center">

[![Connect on LinkedIn](https://img.shields.io/badge/Connect%20on%20LinkedIn-%230A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/awais-ali-tillesai)
&nbsp;
[![Visit Trilles AI](https://img.shields.io/badge/Visit%20Trilles%20AI-%233A7CFF?style=for-the-badge&logoColor=white)](https://www.trillesai.com)
&nbsp;
[![Email](https://img.shields.io/badge/Email%20Me-%23EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:letsautomatewithawais@gmail.com)

</div>

<br/>

---

<div align="center">
<sub>Built with precision · Powered by Trilles AI · <code>www.trillesai.com</code></sub>
</div>
