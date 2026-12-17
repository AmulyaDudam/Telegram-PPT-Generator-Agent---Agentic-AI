# Requirements and Setup Notes

## Services and components
- An n8n instance.
- Telegram bot and Telegram credentials.
- Google Gemini API credentials configured in n8n.
- AI Agent node.
- Simple Memory node.
- AI Slides by BrightDeck presentation-generation tool/package (as identified in the screenshot).
- PPTX export.

## Nodes shown
- Telegram Trigger
- AI Agent
- Google Gemini Chat Model
- Simple Memory
- Generate a presentation with AI
- Export a presentation as PPTX
- Send a text message

## Configuration outline
1. Configure Telegram credentials and incoming-message trigger.
2. Connect Telegram Trigger to the AI Agent.
3. Connect Google Gemini Chat Model and Simple Memory to the AI Agent.
4. Configure the AI presentation-generation tool.
5. Configure PPTX export.
6. Set Telegram's send-message node to return the generated presentation link.
7. Test with a topic and requested slide count.

## Details not visible
The exact Gemini model/version, agent prompt, memory settings, presentation-tool parameters, file-hosting method, and Telegram message mappings are not shown. Configure these in your own n8n workflow.

## Security
Keep bot tokens, API keys, OAuth credentials, and private chat data out of the public repository. Use n8n's credential manager.
