# 🤖 WhatsApp AI Assistant for Businesses (n8n + Google Docs + Groq/OpenAI)

A production-ready AI-powered WhatsApp Business Assistant built with n8n.

The assistant reads company knowledge directly from Google Docs, understands customer questions, remembers conversations, and responds automatically through WhatsApp.

---

## Features

✅ WhatsApp Business Cloud API Integration

✅ Google Docs Knowledge Base

✅ Conversational Memory

✅ Groq / OpenAI Compatible

✅ Automatic Prompt Generation

✅ 24-Hour WhatsApp Session Handling

✅ AI Response Cleaning

✅ Google Sheets Logging

✅ No Model Training Required

---

## Workflow Architecture

WhatsApp User

↓

WhatsApp Trigger

↓

Google Docs Knowledge Base

↓

Prompt Builder

↓

AI Agent (Groq/OpenAI)

↓

Conversation Memory

↓

Response Cleanup

↓

24-Hour Session Validation

↓

WhatsApp Reply

---

## Technologies Used

* n8n
* WhatsApp Business Cloud API
* Groq LLM
* OpenAI (Optional)
* Google Docs API
* Google Sheets API

---

## Use Cases

* Customer Support
* Club Management
* Sports Academies
* Educational Institutions
* E-commerce Support
* Internal Knowledge Assistants

---

## Installation

### Step 1

Clone the repository

git clone https://github.com/YOUR_USERNAME/whatsapp-ai-assistant-n8n.git

### Step 2

Import the workflow JSON into n8n.

### Step 3

Connect credentials:

* WhatsApp Business Cloud API
* Google Docs OAuth
* Google Sheets OAuth
* Groq API Key

### Step 4

Replace the Google Document ID with your company knowledge document.

### Step 5

Activate the workflow.

---

## Required Credentials

| Service            | Purpose                   |
| ------------------ | ------------------------- |
| WhatsApp Cloud API | Receive and send messages |
| Google Docs        | Knowledge source          |
| Google Sheets      | Logging                   |
| Groq               | AI responses              |

---

## Example Knowledge Base

Business Hours:
Monday-Friday 9AM-6PM

Membership Fees:
Adult: $40/month
Junior: $25/month

Location:
123 Main Street

---

## Security Notes

* Never commit API keys.
* Use environment variables.
* Restrict Google OAuth scopes.
* Enable WhatsApp webhook verification.

---

## Future Improvements

* PostgreSQL Memory
* Multi-language Support
* Voice Message Support
* RAG Search
* CRM Integration
* Human Handoff

---

## License

MIT License

---

## Author

Rithesh N

AI Automation Engineer | Cybersecurity Engineer | Full-Stack Developer

LinkedIn: Add Your Profile

GitHub: Add Your Profile
