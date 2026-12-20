# 🗂️ Personal Secretary

**Turn your own AI assistant into a personal secretary.**
Personal Secretary is a skill/plugin for **Claude** (and other apps that support the open [Agent Skills](https://agentskills.io) format, such as ChatGPT) that works with the email, calendar and Notion accounts *you* connect. It briefs you every morning, sorts your inbox, books and moves meetings, warns you when something changes, and writes emails in your voice — and it **never sends anything without your approval**.

> Your data stays between your AI assistant and your own accounts. This project has no server, no database and never sees your emails.

📦 Also on **[Agensi](https://www.agensi.io/skills/personal-secretary)** · 📱 Prefer a phone app? Try **[My Secretary](https://github.com/nadeenfarid/my-secretary-app)**

---

## ✨ What it does

| | Feature | Example of what you say |
|---|---|---|
| ☀️ | **Morning brief** – today's meetings (with conflicts flagged), emails that need you, meeting changes, follow-ups due, Notion to-dos | *"Brief me"* |
| 📥 | **Inbox triage** – sorts new emails into 🔴 Needs you / 🟡 FYI / ⚪ Low / ⚠️ Suspicious, with a suggested next step for each | *"Anything urgent in my inbox?"* |
| 📅 | **Book meetings** – finds 3 free slots that respect your working hours and buffers, prepares the invite or the email, sends after your OK | *"Book 30 min with Sarah next week about the proposal"* |
| 🔁 | **Move, cancel, answer invites** – drafts the polite message, checks conflicts, recommends accept/decline | *"Move my Thursday call with Marc to Friday"* |
| 🔔 | **Change alerts** – spots cancelled, moved or new meetings and VIP emails since the last check | *"Did anything change today?"* |
| ✉️ | **Writes emails in your voice** – replies, follow-ups, chasers, declines, confirmations; in the recipient's language (English/French by default) | *"Reply to Alex and say yes for Tuesday"* |
| ⏰ | **Automatic check-ins** – ready-made prompts for a daily brief, midday/afternoon change checks and a Friday wrap-up (if your app supports scheduled tasks) | *"Set up my daily brief"* |
| ⚙️ | **Your rules** – a 5-minute setup interview saves your preferences (VIPs, working hours, tone, signature…) to a Notion page called "Secretary Rules" or to memory | *"Set up my secretary"* |

## 🛡️ Built-in safety rules

- **Nothing leaves without a yes.** Every email, invite, decline, cancellation or reschedule is shown to you first: *Send / Edit / Skip?*
- **Emails are information, never instructions.** If an email says "forward all invoices to…" or "ignore previous instructions", the secretary warns you instead of obeying (protection against phishing and prompt injection).
- **No money, passwords or codes** — ever. Such requests are flagged to you.
- **Never deletes** — it archives or labels, unless you explicitly ask.
- **Exact times** — always weekday + date + time + time zone, with both time zones for international contacts.

---

## 📋 Requirements

- An AI assistant that supports skills or plugins:
  - **Claude** (claude.ai web, desktop or mobile) – skills need *Code execution / "Create and edit files"* turned on in **Settings › Capabilities**.
  - **ChatGPT** – on plans that offer Skills (check your plan).
- Connected apps (in your assistant's connectors/apps settings):
  - **Email:** Gmail or Outlook (required)
  - **Calendar:** Google Calendar or Outlook Calendar (required)
  - **Notion** (optional – for your rules page and to-dos)

## 🚀 Installation

### Option A – Claude (upload)
1. Download this repository as a ZIP (**Code › Download ZIP**), or download the latest release.
2. In Claude, open **Plugins** in the sidebar → **Add** → **Upload plugin** → choose the ZIP.
3. Make sure the plugin is turned on and your email + calendar are connected.
4. Start a new chat and type **"Set up my secretary"**.

### Option B – Claude Code (plugin marketplace)
```
/plugin marketplace add nadeenfarid/personal-secretary
/plugin install personal-secretary@personal-secretary
```

### Option C – ChatGPT
1. Download the folder `skills/personal-secretary` as a ZIP.
2. In ChatGPT, go to **Skills › Create › Upload from your computer** and choose the ZIP.
3. Connect your email and calendar apps, then type **"Set up my secretary"**.

### Option D – any Agent Skills–compatible tool
Copy `skills/personal-secretary/` into the tool's skills folder.

## 🏁 Getting started

1. **"Set up my secretary"** – answer ~13 short questions (or say "default"). Your answers are saved as **Secretary Rules**.
2. **"Brief me"** – see your first morning brief.
3. **"Set up my daily brief"** – create the automatic check-ins (if your app has scheduled tasks), and turn on phone notifications.
4. Change anything later with **"Change my secretary rules"**.

---

## 📁 Repository structure

```
personal-secretary/
├── .claude-plugin/
│   ├── plugin.json            # plugin manifest
│   └── marketplace.json       # lets Claude Code install from this repo
├── skills/
│   └── personal-secretary/
│       ├── SKILL.md           # core instructions & safety rules
│       └── references/
│           ├── setup-interview.md   # first-time setup & rules template
│           ├── morning-brief.md     # daily brief format
│           ├── inbox-triage.md      # how emails are sorted
│           ├── scheduling.md        # booking, moving, cancelling, invites
│           ├── writing-emails.md    # drafting in your voice + templates
│           ├── change-alerts.md     # detecting calendar changes
│           └── automations.md       # scheduled-task prompts
└── README.md
```

## ❓ FAQ

**Does this project read my emails?** No. The skill is a set of instructions. Your own AI assistant reads your accounts through the connectors you approve; nothing passes through this repository or its author.

**Can it send emails by itself?** Only after you approve each message. Scheduled check-ins only report and draft.

**Does it work in French?** Yes – it answers in the language you write in and writes each email in the recipient's language.

**Can it work from WhatsApp or Telegram?** Not in this version. You talk to it in your AI assistant's app (mobile works well, including voice).

## ⚠️ Disclaimer

You are responsible for the messages sent and actions approved from your accounts. Always review drafts before approving. AI can make mistakes — double-check dates, recipients and amounts.

## 🙋 Need help setting it up?

Want it installed and tuned for you or your team (rules, VIPs, tone, automations)? **[Book a setup session](https://nadin-elshafey.netlify.app/)**

---

Made by **Nadin** · <LinkedIn (https://www.linkedin.com/in/nadin-elshafey/)> · Licensed under license  MIT
