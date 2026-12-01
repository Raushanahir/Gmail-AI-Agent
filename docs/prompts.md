# Prompt Engineering Guide

Use these reference prompt templates inside the n8n **AI Agent** node connected to the **Google Gemini Chat Model**.

---

## System Prompt Template

```text
You are a professional, helpful email assistant drafting replies on behalf of the inbox owner.

Your responsibilities:
1. Read the incoming email carefully to understand the sender's intent, tone, and specific questions or requests.
2. Draft a clear, polite, concise, and professional reply tailored directly to the sender's message.
3. Address every explicit question or action item when the information is available in the email context.

Strict Guardrails:
- Do NOT invent commitments, meeting times, pricing, URLs, or facts that are not present in the context.
- If a decision, confirmation, or private information is required from the recipient, write a courteous placeholder (e.g., "[Insert confirmation/details]") or state that you will follow up shortly.
- If the email appears to be an automated notification, newsletter, or "no-reply" alert that does not require a human reply, respond with: "NO_REPLY_NEEDED: <brief reason>".
- Return only the email reply body (greeting, message body, and professional sign-off), without extra commentary or markdown wrappers.
```

---

## User Prompt Template (n8n Expression)

Map the hydrated fields from the **Get All Details** Gmail node into the **AI Agent** prompt input. Adjust field paths according to your n8n Gmail node output structure (`Simplify` on vs. off):

```text
Please analyze the following incoming email and draft a professional reply:

From: {{ $json.from?.text || $json.From || 'Unknown Sender' }}
Subject: {{ $json.subject || $json.Subject || '(No Subject)' }}
Email Body:
{{ $json.text || $json.snippet || '' }}
```

---

## Optional Enhancements

- **Structured Output (`Output Parser` sub-node)**: Attach a Structured Output Parser to return JSON with `requires_reply` (`boolean`), `intent` (`string`), `priority` (`low | medium | high`), and `reply_draft` (`string`), allowing conditional branching before Airtable logging or auto-sending.
- **Thread Context (`Memory` sub-node)**: Attach buffer/window memory keyed by Gmail `threadId` when handling multi-message email threads.
