# System Architecture — Gmail AI Agent

## High-Level Flow

[![How the project actually works](../assets/how-it-works.png)](https://drive.google.com/file/d/1U461Bzvy1IkthJQsZb6RQHmETBIEI6Nd/view?usp=sharing)

_[Watch the "How It Works" explanation video](https://drive.google.com/file/d/1U461Bzvy1IkthJQsZb6RQHmETBIEI6Nd/view?usp=sharing)_

## n8n Workflow Canvas

[![n8n Gmail AI Agent Workflow](../assets/workflow-architecture.png)](https://drive.google.com/file/d/1Q6h1CvOVZPxdHGx1AMFrkyfRPBGdyMPJ/view?usp=sharing)

_[Watch the live workflow demo video](https://drive.google.com/file/d/1Q6h1CvOVZPxdHGx1AMFrkyfRPBGdyMPJ/view?usp=sharing)_

## Architectural Overview

The **Gmail AI Agent** follows a linear, event-polled ETL-and-reasoning pipeline orchestrated in **n8n**. Each run wakes on a schedule, fetches unread inbox items, enriches each item with full message details, invokes **Google Gemini** via n8n's **AI Agent** node, logs the interaction to **Airtable**, and updates the message read state in **Gmail**.

---

## Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant S as Schedule Trigger
    participant G as Gmail API
    participant A as n8n AI Agent
    participant L as Google Gemini Chat Model
    participant T as Airtable

    S->>G: Poll unread messages (Get All Mails / getAll: message)
    G-->>S: Return batch of unread message IDs (e.g., 5 items)
    loop For each unread email item
        S->>G: Fetch full message payload (Get All Details / get: message)
        G-->>A: Return sender, subject, and body content
        A->>L: Send system prompt + email context
        L-->>A: Return professional, personalized reply
        A->>T: Store sender, original email, and AI reply (Create a record)
        T-->>G: Record saved successfully
        G->>G: Mark message as read (markAsRead: message)
    end
```

---

## Stage-by-Stage Design

### 1. Ingestion & Hydration (`Schedule Trigger` -> `Get All Mails` -> `Get All Details`)
- **Schedule Trigger**: Triggers the workflow at a fixed interval (e.g., every 5 or 15 minutes).
- **Get All Mails (`getAll: message`)**: Queries Gmail with an unread filter (`is:unread`) and optional result limit to bound per-run LLM usage.
- **Get All Details (`get: message`)**: Two-step retrieval separates list discovery from full message hydration so the AI Agent receives complete sender headers, subject lines, snippet/text body, and message IDs.

### 2. Reasoning & Drafting (`AI Agent` + `Google Gemini Chat Model`)
- **AI Agent**: Wraps prompt assembly and orchestration. In the current workflow, the **Chat Model** sub-port connects directly to **Google Gemini Chat Model**.
- **Extensible Sub-Ports** (visible on the AI Agent node):
  - **Memory**: Optional thread or session memory to maintain multi-turn conversation history across follow-up emails.
  - **Tool**: Optional function-calling tools (e.g., calendar availability, CRM lookup, or internal knowledge base search).
  - **Output Parser**: Optional structured JSON schema enforcement (e.g., outputting `category`, `urgency`, and `reply_body` separately).

### 3. Persistence & Inbox State (`Create a record` -> `Mark a message as read`)
- **Order of Operations (Reliability by Design)**:
  1. **Persist First (`Create a record`)**: Saves `Sender Name`, `From Email`, `Email Body`, `Body Draft Reply`, and `Thread ID` to Airtable (`Gmail AI Agent` -> `Table 1`) before mutating Gmail state.
  2. **Mutate State Second (`Mark a message as read`)**: Only marks the email as read after Airtable confirms record creation. If a transient error occurs before or during Airtable persistence, the message stays unread and can be retried cleanly on the next scheduled poll.

![Airtable Data Storage — Gmail AI Agent](../assets/airtable-storage.jpg)

### 4. Optional Auto-Send vs. Human-in-the-Loop
- **Default Safe Mode (Human-in-the-Loop)**: Drafts are stored in Airtable for manual review and approval before sending.
- **Optional Auto-Send Mode**: Connect a Gmail `Reply` / `Send` node after `Mark a message as read` (at the trailing `+` connector) to dispatch replies automatically when full autonomy is desired.

---

## Operational Safeguards & Recommendations

- **Loop Prevention**: Filter out `noreply@`, automated mailer-daemons, newsletters, and emails sent by your own address to prevent auto-reply loops.
- **Idempotency**: Store the Gmail `Thread ID` (and optionally `Message ID`) in Airtable so duplicate processing can be detected if a run is interrupted between Airtable creation and `markAsRead`.
- **Rate Limits & Quotas**: Cap `Get All Mails` batch size (e.g., 5–10 emails per interval) to stay comfortably within Gmail API, Gemini API, and Airtable API rate limits.
- **PII & Secret Hygiene**: Store OAuth2 tokens and API keys strictly inside n8n's encrypted Credentials Manager rather than hardcoding them in node fields or committing exported credentials.
