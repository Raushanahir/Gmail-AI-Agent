# n8n Workflows Directory

Place your exported n8n workflow JSON file here (for example, `gmail-ai-agent.json`) so others can import the workflow directly into their n8n instance.

## How to Export Safely from n8n

1. Open your **AI Agent for Gmail** workflow in the n8n editor.
2. Click the **`...`** menu in the top-right corner and select **Download**.
3. Save the file as `workflows/gmail-ai-agent.json`.
4. Before committing to Git, inspect the JSON file and verify that:
   - No hardcoded API keys, OAuth tokens, or private email addresses appear in sticky notes, parameters, or test pins.
   - Any environment-specific Airtable Base IDs or email addresses are replaced with placeholders if you want the template generic.

## How to Import into n8n

1. In n8n, create a new workflow.
2. Open the **`...`** menu and choose **Import from File...**.
3. Select `workflows/gmail-ai-agent.json`.
4. Re-link your own **Gmail OAuth2**, **Google Gemini**, and **Airtable** credentials on each respective node.
