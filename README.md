# SahulatAI 1.0 🤖

### Smart AI Helpdesk for Saylani Mass IT Training

SahulatAI 1.0 is an AI-powered community helpdesk designed specifically for **Saylani Mass IT Training (SMIT)**. The project combines **Generative AI, Agentic AI, Retrieval-Augmented Generation (RAG), controlled web scraping, conversation memory, agent tools, voice interaction, and WhatsApp integration**.

Unlike a general chatbot, SahulatAI focuses on relevant SMIT information and is designed to provide answers based on approved official sources. If verified information is not available, the system should avoid guessing and respond honestly.

---

## 📌 Problem Statement

Users frequently need information about:

* SMIT courses
* Admissions
* Registration
* Eligibility
* Course requirements
* Campuses
* Training locations
* Schedules and batches
* Certificates
* Official announcements

Manually answering repetitive questions can take time and may lead to inconsistent information.

Static documents such as PDFs can also become outdated. Therefore, SahulatAI 1.0 uses a **controlled web scraping approach** to retrieve and process information from approved official SMIT/Saylani web sources.

---

# ✨ Key Features

## 🌐 Official SMIT-Focused Information

The assistant is designed specifically for information related to:

* Saylani Mass IT Training
* SMIT courses and programs
* Admissions and registration
* Eligibility
* Course requirements
* Campuses
* Training information
* Official announcements

The system should not behave like an unrestricted general-purpose chatbot.

---

## 🕸️ Real Data Through Web Scraping

Instead of depending only on static PDF documents, SahulatAI uses **controlled web scraping** to work with current information available on approved official sources.

### Why Web Scraping?

* Static PDFs may become outdated.
* Official websites can contain newer information.
* Updated content can be refreshed.
* Source URLs can be preserved.
* Real data can be processed directly.
* Manual document updates can be reduced.

### Important

The project does **not** scrape the entire internet.

Only approved and relevant official SMIT/Saylani sources should be processed.

---

# ⚡ Smart Data Refresh Strategy

SahulatAI does not need to scrape the entire website for every user question.

The recommended flow is:

```text
User Question
      ↓
Search Existing Knowledge
      ↓
Check Data Availability / Freshness
      ↓
┌─────────────────┴──────────────────┐
│                                    │
Data Available                    Data Missing
or Fresh                          or Stale
│                                    │
↓                                    ↓
Retrieve Context              Fetch Official Data
│                                    │
└─────────────────┬──────────────────┘
                  ↓
         Retrieve Relevant Content
                  ↓
          Generate AI Response
                  ↓
            Show Source
```

This approach helps improve performance while supporting fresher official information.

---

# 🧠 Retrieval-Augmented Generation (RAG)

SahulatAI uses a RAG-based workflow.

```text
Official SMIT Source
        ↓
    Web Scraping
        ↓
   Content Cleaning
        ↓
 Duplicate Removal
        ↓
      Chunking
        ↓
     Embeddings
        ↓
   Vector Storage
        ↓
 Semantic Retrieval
        ↓
 Relevant Context
        ↓
      AI Agent
        ↓
 Answer + Source
```

The AI should receive relevant retrieved information instead of relying only on its internal knowledge.

---

# 🛡️ Hallucination Control

A major objective of SahulatAI is to reduce incorrect or fabricated answers.

The AI should not invent:

* Admission dates
* Course information
* Timings
* Fees
* Eligibility rules
* Registration links
* Campus information
* Policies
* Contact information

If verified information cannot be found, SahulatAI should respond honestly.

Example:

> Sorry, mujhe official SMIT data mein is sawal ka verified answer nahi mila. Main guess karke galat information nahi dena chahta.

---

# 🧰 Agent Tools

SahulatAI is designed as an **AI Agent**, not only a basic chatbot.

The agent can use appropriate tools depending on the user's request.

## Available Tools

### 1. Search SMIT Knowledge

Searches relevant information from the processed SMIT knowledge base.

```text
Input: User query
Output: Relevant information + sources
```

### 2. Fetch Latest SMIT Data

Retrieves or refreshes information from approved official sources when required.

```text
Input: Query or information category
Output: Latest available verified content
```

### 3. Create Complaint

Allows the system to create and store a complaint.

```text
Input:
- Category
- Complaint description
- Optional contact details

Output:
- Complaint ID
- Confirmation
```

### 4. Check Eligibility

Checks eligibility using available verified criteria.

```text
Input:
- Course
- User details
- Required criteria

Output:
- Eligibility result
- Explanation
- Source
```

### 5. Schedule Callback

Stores a request for a callback.

```text
Input:
- Preferred date
- Preferred time
- Contact information

Output:
- Request ID
- Confirmation
```

---

# 🔄 Multi-Step Agent Capability

SahulatAI can handle requests that require multiple operations.

Example:

> Main 19 saal ka hoon, mujhe course join karna hai aur callback bhi chahiye.

The agent can perform a workflow such as:

```text
Check Eligibility
       ↓
Search Course Information
       ↓
Create Callback Request
       ↓
Combine Results
       ↓
Return Final Response
```

For transparency, the UI can show a simple action summary such as:

```text
✓ Checked official course information
✓ Verified available requirements
✓ Created callback request
```

Internal model reasoning and sensitive system instructions are not exposed.

---

# 💬 Multi-Turn Conversation Memory

SahulatAI supports conversation memory to improve the user experience.

Example:

**User:**

> Main Islamabad se hoon.

Later:

**User:**

> Mere nearest options kya hain?

The system should use relevant previous context instead of unnecessarily asking the user for the same information again.

Memory should remain separated by user or session.

---

# 🌍 Supported Languages

SahulatAI supports:

* English
* Urdu
* Roman Urdu

Examples:

```text
English:
What courses are available?

Urdu:
کون سے کورسز دستیاب ہیں؟

Roman Urdu:
Kon se courses available hain?
```

The assistant should respond naturally in the user's preferred language style whenever possible.

---

# 🎤 Voice Interaction

The project includes voice interaction within the chat experience.

Features can include:

* Microphone input
* Voice recording
* Speech processing
* Transcribed text
* AI response

The voice interface is designed to remain simple and professional.

The previous decorative human/avatar style is replaced with a clean microphone-based interaction.

---

# 💬 WhatsApp Integration

SahulatAI can also communicate through WhatsApp.

Architecture:

```text
WhatsApp User
      ↓
WhatsApp Webhook
      ↓
SahulatAI Core Agent
      ↓
Memory + RAG + Tools
      ↓
AI Response
      ↓
WhatsApp Reply
```

The same core AI agent can be used by both:

* Web Application
* WhatsApp

This avoids duplicating the main AI logic.

---

# 🎨 User Interface

SahulatAI 1.0 uses a modern and lightweight AI chat interface.

### Design Direction

* 🌙 Dark professional theme
* 🟢 Saylani-inspired light accent color
* 💬 Chat-focused layout
* 🎤 Integrated microphone
* 📚 Source display
* ✨ Subtle animations
* 📱 Responsive design
* 🤖 Humanized AI experience

The interface is intentionally kept lightweight and avoids:

* Bulky dashboards
* Excessive cards
* Unnecessary animations
* Large decorative illustrations
* Overcrowded layouts

---

# 🏗️ System Architecture

```text
                    ┌─────────────────────┐
                    │   User Interface    │
                    │  Web / WhatsApp     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   SahulatAI Agent   │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
     RAG Retrieval          Memory             Agent Tools
          │                    │                    │
          ▼                    ▼                    ▼
   SMIT Knowledge         User Context       Actions / Tasks
          │
          ▼
 Official Web Scraping
          │
          ▼
 Approved SMIT Sources
```

---

# 📂 Recommended Project Structure

```text
SahulatAI_1.0/
│
├── api/
│   ├── chat.py
│   ├── webhook.py
│   └── health.py
│
├── core/
│   ├── agent.py
│   ├── prompts.py
│   ├── memory.py
│   └── config.py
│
├── rag/
│   ├── scraper.py
│   ├── cleaner.py
│   ├── chunker.py
│   ├── embeddings.py
│   ├── retriever.py
│   └── vector_store.py
│
├── tools/
│   ├── search_smit.py
│   ├── fetch_latest_data.py
│   ├── complaint.py
│   ├── eligibility.py
│   └── callback.py
│
├── services/
│   ├── database_service.py
│   └── whatsapp_service.py
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── tests/
│   ├── test_agent.py
│   ├── test_rag.py
│   └── test_tools.py
│
├── .env
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
└── vercel.json
```

The exact structure may differ depending on the existing implementation.

---

# 🔐 Environment Variables

Create a `.env` file.

Example:

```env
LLM_API_KEY=your_api_key_here

SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key

WHATSAPP_TOKEN=your_whatsapp_token
VERIFY_TOKEN=your_verify_token

TEST_WHATSAPP_NUMBER=+923145821458
```

Never upload your real `.env` file to GitHub.

Add it to `.gitignore`:

```text
.env
venv/
__pycache__/
*.pyc
```

---

# 🚀 Installation

## 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd SahulatAI_1.0
```

## 2. Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## 4. Configure Environment Variables

Create:

```text
.env
```

Copy the required variable names from:

```text
.env.example
```

Then add your credentials.

## 5. Run the Application

Use the startup command configured by your existing project.

For a Flask-based implementation, this may be:

```bash
python app.py
```

or:

```bash
flask run
```

For the exact command, follow the entry point defined in the project.

---

# 🧪 Testing

The project should be tested with multiple categories of questions.

## 1. Answerable Questions

Questions with information available from verified SMIT sources.

Example:

```text
What courses are currently available?
```

## 2. Unanswerable Questions

Questions where the AI should not invent information.

Example:

```text
Who will win the next cricket World Cup?
```

Expected behavior:

The assistant should politely state that the question is outside its SMIT-focused scope.

## 3. Tool-Based Questions

Example:

```text
I want to submit a complaint.
```

Expected behavior:

The agent selects the appropriate complaint tool.

## Suggested Scoreboard

```text
=== SahulatAI 1.0 Test Results ===

Correct Answers: X / 5
Correct Refusals: X / 5
Correct Tool Selection: X / 5
Average Response Time: X seconds
Errors: X
```

Do not fake test results.

---

# ☁️ Vercel Deployment

The project is intended to support deployment on Vercel.

For production deployment, avoid relying on:

* Permanent local files
* Temporary server memory
* Long-running background processes
* Local-only databases

Recommended production architecture:

```text
Frontend
    ↓
Vercel
    ↓
Serverless API
    ↓
AI Agent
    ↓
┌───────────────┬────────────────┐
│               │                │
▼               ▼                ▼
RAG         Database          External APIs
            / Memory
```

Persistent services such as a database or hosted vector storage should be used for important production data.

---

# 📊 Key Advantages

* Focused specifically on SMIT-related information.
* Uses real information from approved official web sources.
* Reduces dependence on static PDF files.
* Supports fresh-data retrieval strategies.
* Uses RAG for more grounded responses.
* Shows source information.
* Reduces hallucinated answers.
* Supports English, Urdu and Roman Urdu.
* Includes agent tools.
* Supports multi-turn memory.
* Supports WhatsApp integration.
* Includes voice interaction.
* Uses a lightweight and professional UI.
* Designed with deployment compatibility in mind.

---

# ⚠️ Limitations

* Answer quality depends on information available from approved official sources.
* Official website changes may require scraper maintenance.
* External APIs can experience delays or failures.
* If verified information is unavailable, the assistant should refuse rather than guess.
* Real-time data availability depends on network connectivity and source availability.

---

# 🔮 Future Improvements

* Automated scheduled refresh of official sources.
* Better website change detection.
* Advanced analytics dashboard.
* Admin panel for source management.
* Improved multilingual voice output.
* Image and document analysis.
* Advanced complaint tracking.
* User feedback system.
* Additional messaging platform integrations.

---

# 🎯 Project Objective

The objective of SahulatAI 1.0 is not simply to create another chatbot.

The goal is to build a practical AI helpdesk that:

```text
Understands the User
        ↓
Searches Relevant Information
        ↓
Uses Verified Sources
        ↓
Fetches Fresh Data When Required
        ↓
Uses Tools for Actions
        ↓
Remembers Useful Context
        ↓
Provides a Simple Humanized Answer
```

---

# 👨‍💻 Author

**Muhammad Danish Wahab**

Project: **SahulatAI 1.0**
Domain: **Generative AI | Agentic AI | RAG | Web Scraping | AI Automation**

---

# 📄 License

This project was developed for educational and hackathon purposes.

---

## ⭐ SahulatAI 1.0

**Smart. Focused. Source-Aware. Built for Real SMIT Users.**
