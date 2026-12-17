# Telegram PPT Generator Agent

An n8n-powered Telegram chatbot workflow that generates PowerPoint presentations from a short prompt containing a topic and the requested number of slides.

## Problem Statement
Creating a PowerPoint manually can take time, from organizing content to preparing slides. This project automates presentation generation so users can request a PPT through Telegram using a simple prompt.

## Project Overview
The user sends a Telegram message with a presentation topic and slide count. The n8n workflow passes the request to an AI Agent connected to Google Gemini Chat Model and Simple Memory. It then generates a presentation, exports it as a PPTX file, and sends a Telegram message containing the result. The screenshot note identifies the presentation tool/package as AI Slides by BrightDeck.

## Workflow
1. **Telegram Trigger** — receives the user's message.
2. **AI Agent** — processes the request and coordinates the workflow.
3. **Google Gemini Chat Model** — connected as the agent's chat model.
4. **Simple Memory** — connected to the agent's memory input.
5. **Generate a presentation with AI** — creates the presentation from the prompt.
6. **Export a presentation as PPTX** — exports it in PowerPoint format.
7. **Send a text message** — sends the result through Telegram. The screenshot note describes a downloadable link in the chat.

`Telegram Trigger → AI Agent → Generate Presentation with AI → Export as PPTX → Telegram Message`

## What I Worked On
- Created a Telegram chatbot workflow using n8n.
- Automated the PPT generation process.
- Used a simple prompt to specify the topic and number of slides.
- Connected workflow steps to automate presentation creation and delivery.
- Set up the workflow to return the presentation result through Telegram.

## Technologies and Integrations
- n8n
- Telegram Bot
- AI Agent
- Google Gemini Chat Model
- Simple Memory
- AI Slides by BrightDeck presentation-generation tool/package
- PPTX export

## Workflow Screenshot
![Telegram PPT Generator Agent workflow](screenshots/telegram-ppt-generator-workflow.webp)

## Repository Contents
```text
telegram-ppt-generator-agent/
├── README.md
├── requirements.md
├── LICENSE
├── .gitignore
├── screenshots/
│   └── telegram-ppt-generator-workflow.webp
└── workflow/
    └── (add n8n workflow JSON here if available)
```

## Setup Notes
This repository currently contains documentation and a workflow screenshot. An n8n JSON export was not provided, so an importable workflow is not included.

To recreate it:
1. Set up an n8n instance and configure Telegram bot credentials.
2. Add a Telegram Trigger to receive user prompts.
3. Add an AI Agent and connect Google Gemini Chat Model and Simple Memory.
4. Configure the AI presentation-generation tool/package shown in the workflow.
5. Add the PPTX export step.
6. Configure Telegram's send-message node to return the generated presentation link.
7. Test with a topic and slide count before activating the workflow.

Exact prompts, node parameters, credentials, and presentation-tool configuration are not visible in the screenshot.

## Security
- Store Telegram bot tokens and Gemini API credentials in n8n's credential manager.
- Do not commit API keys, tokens, credentials, or private Telegram conversations to GitHub.
- Review generated presentations before sharing them.

## Learning Outcomes
- Building a Telegram-triggered n8n workflow.
- Connecting an AI Agent with a chat model and memory.
- Automating presentation creation and PPTX export.
- Passing user prompts through workflow steps.
- Returning generated files or links through Telegram.
