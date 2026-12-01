# Gmail AI Agent — Automated Email Triage & Reply Workflow

[![n8n](https://img.shields.io/badge/Automation-n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)](https://n8n.io/)
[![Google Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Gmail API](https://img.shields.io/badge/Email-Gmail%20API-EA4335?style=flat-square&logo=gmail&logoColor=white)](https://developers.google.com/gmail/api)
[![Airtable](https://img.shields.io/badge/Database-Airtable-18BFFF?style=flat-square&logo=airtable&logoColor=white)](https://www.airtable.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

An AI-powered Gmail automation agent built with **n8n**, **Google Gemini**, the **Gmail API**, and **Airtable**. The workflow periodically fetches unread emails, analyzes sender intent and message context, generates personalized professional replies using custom system prompts, logs all original emails and generated drafts to Airtable for review, and marks processed messages as read—with optional support for automated reply delivery.

---

## Table of Contents

- [Overview](#overview)
- [Demo Videos](#demo-videos)
- [Motivation & Objective](#motivation--objective)
- [Architecture & Workflow](#architecture--workflow)
- [Key Features & Implementation](#key-features--implementation)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Quick Start](#quick-start)
- [Technical Highlights](#technical-highlights)
- [Roadmap & Extensibility](#roadmap--extensibility)

---

## Overview

Managing high-volume inboxes manually leads to repetitive drafting and inconsistent follow-ups. This project implements an end-to-end **Gmail AI Agent** inside **n8n**:

1. **Fetch Unread Mail**: A scheduled trigger polls Gmail for unread incoming emails and retrieves full sender, subject, and body details.
2. **Analyze & Draft with Gemini**: An n8n **AI Agent** powered by the **Google Gemini Chat Model** interprets the message context and intent to produce a tailored, professional reply.
3. **Track in Airtable**: Original email metadata, message content, and the AI-generated reply are stored in **Airtable** for human review, auditability, and tracking.
4. **Update Inbox State**: Processed emails are automatically marked as read in Gmail (and can optionally be auto-replied via a follow-up Gmail send node).

---

## Demo Videos

Watch both walkthrough videos covering the live n8n workflow execution and the step-by-step system explanation:

| Video | Description | Watch |
| :--- | :--- | :--- |
| **1. Workflow Demo** | Live n8n workflow execution showing unread email retrieval, Gemini reply generation, Airtable logging, and marking as read | [![Watch Demo Video](https://img.shields.io/badge/Watch%20Demo%20Video-Google%20Drive-4285F4?style=flat-square&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1Q6h1CvOVZPxdHGx1AMFrkyfRPBGdyMPJ/view?usp=sharing) |
| **2. How It Works (Explanation)** | Detailed explanation of how the Gmail AI Agent architecture and workflow operate end-to-end | [![Watch Explanation Video](https://img.shields.io/badge/Watch%20How%20It%20Works-Google%20Drive-34A853?style=flat-square&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1U461Bzvy1IkthJQsZb6RQHmETBIEI6Nd/view?usp=sharing) |

- **Direct Links:** [Watch Demo Video — Workflow Walkthrough (Google Drive)](https://drive.google.com/file/d/1Q6h1CvOVZPxdHGx1AMFrkyfRPBGdyMPJ/view?usp=sharing) | [Watch How It Works — Explanation Video (Google Drive)](https://drive.google.com/file/d/1U461Bzvy1IkthJQsZb6RQHmETBIEI6Nd/view?usp=sharing)

---

## Motivation & Objective

### Problems Addressed

1. **Time Consumption**: Manually reading, triaging, and drafting responses for multiple incoming emails consumes significant daily effort. Automating retrieval and draft generation reduces turnaround time.
2. **Repetitive Communication**: Many professional emails follow recurring patterns while still needing context-specific answers. Custom prompt engineering lets the agent generate personalized responses grounded in each email's actual content.
3. **Email Organization & Auditability**: Persisting original email details alongside AI-generated responses in Airtable provides a centralized, searchable log for review before or after sending.

### Objective

Minimize repetitive email management tasks, improve response efficiency, and maintain consistent, professional communication through AI-driven workflow automation.

---

## Architecture & Workflow

### How It Works

[![How the project actually works](assets/how-it-works.png)](https://drive.google.com/file/d/1U461Bzvy1IkthJQsZb6RQHmETBIEI6Nd/view?usp=sharing)

_[Watch the "How It Works" explanation video (Google Drive)](https://drive.google.com/file/d/1U461Bzvy1IkthJQsZb6RQHmETBIEI6Nd/view?usp=sharing)_

### n8n Workflow Canvas

[![n8n Gmail AI Agent Workflow](assets/workflow-architecture.png)](https://drive.google.com/file/d/1Q6h1CvOVZPxdHGx1AMFrkyfRPBGdyMPJ/view?usp=sharing)

_[Watch the live workflow demo video (Google Drive)](https://drive.google.com/file/d/1Q6h1CvOVZPxdHGx1AMFrkyfRPBGdyMPJ/view?usp=sharing)_

### Execution Flow

```mermaid
flowchart LR
    A["Schedule Trigger"] --> B["Get All Mails (Gmail: getAll message)"]
    B --> C["Get All Details (Gmail: get message)"]
    C --> D["AI Agent"]
    G["Google Gemini Chat Model"] -. "Chat Model" .-> D
    D --> E["Create a record (Airtable)"]
    E --> F["Mark a message as read (Gmail: markAsRead)"]
    F -. "Optional" .-> H["Send Reply (Gmail: send message)"]
```

### Node Breakdown

| Step | Node Name | Service / Operation | Role in Workflow |
| :--- | :--- | :--- | :--- |
| **1** | **Schedule Trigger** | n8n Core Trigger | Fires on a configured interval to initiate inbox polling. |
| **2** | **Get All Mails** | Gmail (`getAll: message`) | Queries Gmail for unread messages matching filter criteria. |
| **3** | **Get All Details** | Gmail (`get: message`) | Retrieves complete email payload (sender, subject, body, thread/message IDs). |
| **4** | **AI Agent** | n8n AI Agent + **Google Gemini Chat Model** | Analyzes email context and intent using a custom system prompt to draft a professional reply. |
| **5** | **Create a record** | Airtable (`create: record`) | Stores `Sender Name`, `From Email`, `Email Body`, `Body Draft Reply`, and `Thread ID`. |
| **6** | **Mark a message as read** | Gmail (`markAsRead: message`) | Marks each processed message as read so it is not re-processed on the next trigger run. |
| **7** | **Auto-Send Reply** *(Optional)* | Gmail (`send: message`) | Optional extension node to automatically send the generated reply (or trigger after Airtable approval). |

### Airtable Data Storage

Processed emails and AI-generated drafts are logged in the **Gmail AI Agent** Airtable base (`Table 1`), making it easy to review drafts, identify automated no-reply messages, and trace conversation threads:

![Airtable Data Storage — Gmail AI Agent](assets/airtable-storage.jpg)

| Column | Purpose |
| :--- | :--- |
| **Sender Name** | Display name of the email sender |
| **From Email** | Sender's email address |
| **Email Body** | Original incoming email content retrieved from Gmail |
| **Body Draft Reply** | Context-aware response drafted by Google Gemini (or an automated/no-reply notice when no response is appropriate) |
| **Thread ID** | Gmail thread ID for conversation traceability |

For detailed data contracts, extension ports (`Memory`, `Tool`, `Output Parser`), schema mappings, and reliability patterns, see [`docs/architecture.md`](docs/architecture.md) and [`docs/airtable-schema.md`](docs/airtable-schema.md).

---

## Key Features & Implementation

- **Automated Email Retrieval**: Periodically fetches unread Gmail messages and extracts sender details, subject lines, and full body content.
- **AI-Powered Email Analysis**: Connects the n8n AI Agent node to Google Gemini using an **XML-structured few-shot system prompt** (`<Role>`, `<Goal>`, `<Instructions>`, `<UserInfo>`, `<Examples>`) to interpret context, recognize sender intent, and draft human-like professional replies.
- **End-to-End Workflow Automation**: Processes batches of incoming emails sequentially/iteratively inside n8n with clean visibility into item counts at every stage.
- **Structured Data Management**: Logs sender info, original email content, and generated replies in Airtable for centralized tracking and human review.
- **Automated Inbox Management**: Marks handled messages as read automatically to prevent duplicate processing.
- **Optional Auto-Send Mode**: Supports extending the workflow with a Gmail Send node for hands-free replies, or keeping human-in-the-loop review via Airtable.

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Orchestration** | [n8n](https://n8n.io/) | Visual workflow engine, scheduling, and node orchestration |
| **LLM / AI Engine** | [Google Gemini](https://ai.google.dev/) | Context analysis and response generation via n8n AI Agent |
| **Email Provider** | [Gmail API](https://developers.google.com/gmail/api) | Unread mail polling, full message retrieval, and status updates |
| **Data & Review Store** | [Airtable](https://www.airtable.com/) | Structured persistence for email logs and generated replies |

---

## Repository Structure

```text
gmail-ai-agent/
├── README.md                        # Project overview, architecture, demo video, and quick start
├── LICENSE                          # MIT License
├── .gitignore                       # Ignores credentials, local env files, and n8n state
├── .env.example                     # Reference configuration variables & credential checklist
├── assets/
│   ├── airtable-storage.jpg         # Live Airtable base showing stored emails, drafts, and Thread IDs
│   ├── how-it-works.png             # High-level 5-step workflow architecture diagram
│   ├── workflow-architecture.png    # n8n canvas screenshot of the live workflow
│   └── README.md                    # Guide for adding/embedding demo videos and visual assets
├── docs/
│   ├── architecture.md              # Deep-dive system architecture, sequence flow, and safeguards
│   ├── setup-guide.md               # Step-by-step setup for Gmail OAuth2, Gemini, Airtable, and n8n
│   ├── prompts.md                   # XML few-shot system prompt & user prompt templates for the AI Agent
│   └── airtable-schema.md           # Recommended Airtable table fields and types
└── workflows/
    └── README.md                    # Instructions for exporting/importing the sanitized n8n workflow JSON
```

---

## Quick Start

1. **Prepare Credentials**:
   - Create OAuth2 credentials for the **Gmail API** in Google Cloud Console.
   - Generate a **Google Gemini API key** in Google AI Studio.
   - Create an **Airtable Base** using the schema in [`docs/airtable-schema.md`](docs/airtable-schema.md) and generate a Personal Access Token.
2. **Review Environment Checklist**:
   - Copy `.env.example` to `.env` if self-hosting n8n with environment variables, or configure credentials directly in n8n's credential manager.
3. **Follow the Setup Guide**:
   - Complete the step-by-step node configuration in [`docs/setup-guide.md`](docs/setup-guide.md).
   - Paste the prompt template from [`docs/prompts.md`](docs/prompts.md) into the **AI Agent** node.
4. **Export Your Workflow JSON** *(Optional)*:
   - Export your n8n workflow (with credentials stripped) into `workflows/gmail-ai-agent.json` following [`workflows/README.md`](workflows/README.md).

---

## Technical Highlights

Key software engineering and AI engineering competencies demonstrated in this project:

- **AI Agent Development**: Designing an autonomous agent pipeline with clear separation between ingestion, reasoning, persistence, and side effects.
- **Prompt Engineering**: Crafting structured XML system instructions (`<Role>`, `<Goal>`, `<UserInfo>`, and 3-shot `<Examples>`) for tone consistency, intent detection, and context-grounded reply generation.
- **LLM Integration (Google Gemini)**: Connecting Gemini as the reasoning model inside an agentic workflow.
- **Workflow Automation (n8n)**: Building multi-step, scheduled, batch-capable automation with Gmail and Airtable nodes.
- **Gmail API Integration**: Handling message querying (`getAll`), full payload hydration (`get`), and state mutation (`markAsRead`).
- **Structured Data Management (Airtable)**: Designing an auditable record store linking incoming emails to generated outputs.
- **Third-Party API Integration**: Coordinating authentication and data mapping across Google OAuth2, Gemini API, and Airtable REST API.

---

## Roadmap & Extensibility

- **Conversation Memory**: Attach an n8n `Memory` sub-node to the AI Agent so replies account for multi-turn email threads.
- **Structured Output Parsing**: Attach an `Output Parser` sub-node to return JSON fields (e.g., `intent`, `priority`, `confidence_score`, `suggested_reply`) into Airtable.
- **Human-in-the-Loop Approval**: Add a secondary n8n trigger on Airtable status change (`Approved` -> Gmail `Send` node) before dispatching replies.
- **External Tools**: Connect `Tool` sub-nodes (e.g., Calendar availability lookup or FAQ/knowledge base retrieval) for richer responses.

---

## License

This project is licensed under the [MIT License](LICENSE).
