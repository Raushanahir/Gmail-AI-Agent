# Setup & Deployment Guide

Follow these steps to configure and run the **Gmail AI Agent** workflow in **n8n**.

---

## 1. Prerequisites

- An active **n8n** instance (n8n Cloud or self-hosted via Docker / Node.js)
- A **Google Cloud** project with the **Gmail API** enabled and OAuth2 credentials
- A **Google Gemini API key** from [Google AI Studio](https://aistudio.google.com/)
- An **Airtable** workspace with a Personal Access Token (PAT)

---

## 2. Configure Credentials in n8n

### A. Gmail OAuth2 Credential
1. Go to **Google Cloud Console** -> **APIs & Services** -> **Library** and enable **Gmail API**.
2. Configure the **OAuth Consent Screen** and add the scopes needed to read and modify messages (`gmail.readonly`, `gmail.modify`, and `gmail.send` if enabling optional auto-send).
3. Create an **OAuth 2.0 Client ID** (Web application) and add n8n's OAuth redirect URI.
4. In n8n, open **Credentials** -> **New** -> **Gmail OAuth2 API**, enter your Client ID & Client Secret, and sign in to authorize your Gmail account.

### B. Google Gemini (PaLM) API Credential
1. Generate an API key in [Google AI Studio](https://aistudio.google.com/).
2. In n8n, open **Credentials** -> **New** -> **Google Gemini(PaLM) Api** and paste your API key.

### C. Airtable Personal Access Token
1. Create a base and table following [`airtable-schema.md`](airtable-schema.md).
2. Create a Personal Access Token at [Airtable Developer Hub](https://airtable.com/create/tokens) with `data.records:read`, `data.records:write`, and `schema.bases:read` permissions scoped to your base.
3. In n8n, open **Credentials** -> **New** -> **Airtable Personal Access Token API** and paste the token.

---

## 3. Build / Configure the Workflow Nodes

Configure each node in n8n in the following order:

1. **Schedule Trigger**
   - Set your polling interval (e.g., every 5 or 15 minutes).
2. **Get All Mails** (`Gmail` node)
   - **Resource**: `Message`
   - **Operation**: `Get Many` (`getAll: message`)
   - **Filters**: Enable unread filter (`Read Status`: `Unread only`) or query `is:unread -from:noreply`.
   - **Limit**: Start with `5` items per run while testing.
3. **Get All Details** (`Gmail` node)
   - **Resource**: `Message`
   - **Operation**: `Get` (`get: message`)
   - **Message ID**: Map dynamically from the previous node (e.g., `{{ $json.id }}`).
   - Disable `Simplify` if you want full headers and plain-text body fields exposed explicitly.
4. **AI Agent** (`AI Agent` node) + **Google Gemini Chat Model**
   - Attach **Google Gemini Chat Model** to the **Chat Model** connector on the **AI Agent** node.
   - Set the **System Message** and **User Prompt** using the templates in [`prompts.md`](prompts.md).
5. **Create a record** (`Airtable` node)
   - **Resource**: `Record`
   - **Operation**: `Create` (`create: record`)
   - Select your **Base** (`Gmail AI Agent`) and **Table** (`Table 1`), then map `Sender Name`, `From Email`, `Email Body`, `Body Draft Reply` (`{{ $json.output }}`), and `Thread ID` (`{{ $('Get All Details').item.json.threadId }}`). See [`airtable-schema.md`](airtable-schema.md) for full field mappings.
6. **Mark a message as read** (`Gmail` node)
   - **Resource**: `Message`
   - **Operation**: `Mark as Read` (`markAsRead: message`)
   - **Message ID**: Reference the original Gmail message ID from **Get All Details** (e.g., `{{ $('Get All Details').item.json.id }}`).
7. *(Optional)* **Send / Reply to Message** (`Gmail` node)
   - Attach after **Mark a message as read** only if you want replies sent automatically without manual Airtable review.

---

## 4. Test & Verify

1. Send a test email to your connected Gmail account from a secondary address (leaving it unread).
2. Click **Test workflow** in n8n instead of activating the schedule immediately.
3. Verify each step in the execution view:
   - `Get All Mails` finds the unread test email.
   - `Get All Details` extracts sender, subject, and body cleanly.
   - `AI Agent` + `Google Gemini Chat Model` generates a coherent, polite reply.
   - `Create a record` inserts a populated row into Airtable.
   - `Mark a message as read` updates the email status to read in Gmail.
4. Once verified, toggle the workflow to **Active**.
