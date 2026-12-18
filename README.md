---
title: Job Placement Tracker
emoji: 🎓
colorFrom: blue
colorTo: indigo
sdk: gradio
sdk_version: 5.9.1
app_file: app.py
pinned: false
license: mit
short_description: AI alumni job change detection and outreach
python_version: "3.10"
---

# Job Placement Tracker

Detects alumni job changes from LinkedIn profiles and drafts personalized outreach messages.

**Status:** Working prototype | **Stack:** Python, Gradio, n8n | **Run:** `python app.py`

[Core Capabilities](#core-capabilities) · [How It Works](#how-it-works) · [Quickstart](#quickstart) · [Project Structure](#project-structure)

## Core Capabilities

* **Change detection**: Compares the current title and company on a LinkedIn profile against the stored alumni record.
* **Outreach drafting**: Writes a personalized email, a short LinkedIn message, and a newsletter feature note for each detected change.
* **Demo scenarios**: Ships five prepared alumni scenarios that render full output cards with no API key.
* **Live analysis tab**: Accepts alumni details in the Gradio app and generates outreach with GPT 4o mini.
* **Daily workflow design**: Documents an n8n flow that checks profiles each day and routes alerts to email and Slack.

## How It Works

The Gradio app is the front end. The scheduled automation lives in n8n and is documented here rather than exported in this repo.

### Daily check flow

* **Alumni list**: Reads names, stored titles, stored companies, profile URLs, and emails from Google Sheets.
* **Profile fetch**: Pulls each LinkedIn profile through an Apify actor.
* **Detection**: Flags a change when the title or the company differs from the sheet.
* **Outreach**: On a change, updates the sheet, drafts the email with GPT 4o mini, sends it through Gmail, and posts a Slack note.

### Change types

Promotions, industry switches, title jumps, and moves into founding a company count as high priority outreach. Lateral moves count as low priority and can wait for a digest.

## Quickstart

Install the packages, then start the app. The demo tab needs no key. Live analysis reads the OpenAI key from the environment.

```bash
pip install -r requirements.txt
OPENAI_API_KEY=your_key_here python app.py
```

On Hugging Face Spaces, set the same key as a repository secret and the app reads it on startup.

## Project Structure

```text
app.py             Gradio app with demo, analysis, and guide tabs
requirements.txt   Python dependencies
README.md          Space metadata and documentation
```

## Limits And Next Steps

* **Workflow not exported**: The n8n flow is described in prose and placeholders, so rebuilding it needs the sheet, Apify, Gmail, and Slack pieces configured by hand.
* **Next step**: Commit an exported workflow file with placeholder credentials so the automation can be imported directly.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
