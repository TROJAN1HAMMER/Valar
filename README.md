# Valar — Enterprise Customer Support Copilot

[![Next.js](https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=FastAPI&logoColor=white)](https://fastapi.tiangolo.com/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-006699?style=for-the-badge&logo=Databricks&logoColor=white)](https://www.trychroma.com/)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=Chainlink&logoColor=white)](https://www.langchain.com/)

An advanced, production-grade **Retrieval-Augmented Generation (RAG)** copilot platform designed for enterprise support teams. Valar turns scattered technical manuals, guidelines, and compliance sheets into high-confidence answers for agents, featuring a canned FAQ routing engine, automated web grounding fallback, support ticketing escalations, and failed-retrieval gap analytics.

---

## 🚀 Key Capabilities & Features

### 👔 Manager & Administrator Dashboard
- **Concurrent Ingestion & Indexing**: Bulk upload and vector-index corporate PDFs, TXT files, and DOCX manuals via a concurrent queue (supports up to 3 concurrent uploads with progress bars).
- **Live Re-indexing & Deletion**: Trigger background document parsing updates or delete outdated information from ChromaDB.
- **Support Ticket Triage**: Track, prioritize, change status ("Open", "In Progress", "Resolved"), or delete escalated tickets submitted by agents.
- **Canned FAQ Engine**: Establish exact-match keyword response pairings to bypass LLM token costs for common, policy-strict queries.
- **Failed Retrieval Analytics**: Audit "Documentation Gaps" by analyzing queries where document similarity scores fell below the threshold, detailing when and where grounding was missing.
- **System Activity Logger**: Audit trail recording operations (logins, settings saves, log cleans, rule updates) with timestamps and actor usernames.
- **Prompt & Hyper-parameter Tuning**: Dynamic settings panel to modify the system prompt, LLM temperature, chunk size, top-K retrieval, and similarity boundaries in real-time.

### 🔧 Technicians & Support Agents
- **High-Confidence Conversational RAG**: Query internal manuals with real-time confidence scores and clean citations/related source lists.
- **Keyboard-Accessible Workspace**: Full visual accessibility focus ring state markers and keyboard triggers for accessibility compliance.
- **Exa Web Grounding Fallback**: If internal database similarity falls below the threshold, Valar automatically uses Exa Search to retrieve technical resolutions from the web, complete with clickable reference citations.
- **Ticket Escalation**: Seamlessly submit detailed ticket reports directly from the chat window when supervisor triage is needed.
- **Chat Documentation Export**: Export active logs instantly to formatted Markdown, plain text, or PDF.
- **Theme customizer**: Clean toggle transitions between high-contrast Light and Dark modes.

---

## 🛠 Tech Stack & Architecture

### Core Stack
- **Frontend**: Next.js 15 (App Router, Tailwind CSS, TypeScript, Lucide React icons, ReactMarkdown, remarkGfm)
- **Backend API**: FastAPI (Python 3.10+, Uvicorn ASGI server)
- **Vector Database**: ChromaDB
- **Metadata Database**: SQLite (SQLAlchemy ORM)
- **Embedding Model**: `openai/text-embedding-ada-002` (via OpenRouter)
- **LLM Reasoning Model**: `openai/gpt-oss-120b` (via OpenRouter)
- **Search Engine**: Exa Search API (`exa-py`)

### Architecture Flow
```
                  +-----------------------------------------+
                  |           Browser (User Client)         |
                  +-----------------------------------------+
                                    │   ▲
                     HTTPS / JWT    │   │  JSON Response / HTML
                                    ▼   │
                  +-----------------------------------------+
                  |         Next.js Web Frontend            |
                  +-----------------------------------------+
                                    │   ▲
                       REST API     │   │  JSON Response / CORs
                                    ▼   │
                  +-----------------------------------------+
                  |            FastAPI Backend              |
                  +-----------------------------------------+
                     │        │                 │        │
      Ingest / Split │        │ Read / Write    │ Query  │ Web Fallback
                     ▼        ▼                 ▼        ▼
       +---------------+  +---------------+  +-------+  +---------------+
       | Local Files   |  | SQLite DB     |  |Chroma |  | External APIs |
       | (.pdf, .txt,  |  | (users.db)    |  |Vector |  | (OpenRouter,  |
       |  .docx)       |  |               |  |Store  |  |  Exa Search)  |
       +---------------+  +---------------+  +-------+  +---------------+
```

### Design System & UI Aesthetics
Valar's visual interface is built with premium UI/UX design tokens and accessible aesthetics:
- **Semantic Theme System**: Built around semantic Tailwind CSS variables declared under `:root` and `.dark` blocks in `globals.css`. Hardcoded utilities are replaced with theme-aware tokens like `bg-primary`, `bg-secondary`, `bg-tertiary`, `text-primary`, `text-secondary`, `border-default`, `card-background`, `input-background`, `button-primary`, and `button-secondary`.
- **Typography & Radii Grid**: Spacing, margins, and paddings are standardized on a strict layout grid. Border-radii are unified (`rounded-xl` for interactive elements/cards and `rounded-2xl` for uploader/modal wrappers) to maintain design harmony.
- **WCAG Accessibility Standards**: Custom high-contrast text ratios for `--text-secondary` (`#374151` in light, `#d1d5db` in dark mode) prevent read fatigue. Every clickable header control, chat card, input, checkbox, log delete button, and bulk drag zone supports tabbing with active outline rings (`focus-visible:ring-2 focus-visible:ring-purple-500`).
- **Interactive States & Transitions**: Features responsive micro-interactions, custom scrollbars, and dynamic state loaders.


---

## 📥 Getting Started

### Prerequisites
- Node.js 18+
- Python 3.10+
- OpenRouter API Key
- Exa Search API Key

---

### 1. Backend Service Setup

1. **Navigate to the Backend folder**:
   ```bash
   cd Backend
   ```
2. **Configure Virtual Environment**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # Windows: .\venv\Scripts\activate
   ```
3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
4. **Environment Setup**:
   Create a `.env` file from the template:
   ```bash
   cp .env.example .env
   ```
   Add your API keys:
   ```ini
   OPENROUTER_API_KEY=your_openrouter_api_key_here
   EXA_API_KEY=your_exa_api_key_here
   SECRET_KEY=generate_a_secure_jwt_secret_key
   ```
5. **Run FastAPI Server**:
   ```bash
   uvicorn app:app --reload --port 8000
   ```
   *The backend will automatically create persistent directories (`persistent_data/` or `./uploaded_files`) and database tables on start.*

---

### 2. Next.js Frontend Setup

1. **Navigate to the frontend folder**:
   ```bash
   cd ../frontend
   ```
2. **Install Packages**:
   ```bash
   npm install
   ```
3. **Environment Setup**:
   Create a `.env.local` file from the template:
   ```bash
   cp .env.example .env.local
   ```
   Configure the API base URL:
   ```ini
   NEXT_PUBLIC_API_URL=http://localhost:8000
   ```
4. **Start Dev Server**:
   ```bash
   npm run dev
   ```
   *Access the web application at [http://localhost:3000](http://localhost:3000).*

---

## 🔌 API Documentation

| Method | Endpoint | Description | Auth Level |
| :--- | :--- | :--- | :--- |
| **POST** | `/register` | Create standard technician accounts. | Public |
| **POST** | `/register_admin` | Create management accounts. | Public |
| **POST** | `/token` | Authenticate and return JWT token. | Public |
| **GET** | `/users/me` | Fetch active user credentials. | Token Holder |
| **POST** | `/upload` | Upload and vector-index documents. | Manager |
| **GET** | `/files` | Get list of indexed documents. | Manager |
| **DELETE**| `/files/{filename}`| Delete document and clean Chroma indices. | Manager |
| **POST** | `/reindex/{filename}`| Trigger live file re-indexing background job. | Manager |
| **GET** | `/faq` | Get list of active canned FAQs. | Manager |
| **POST** | `/faq` | Add new canned FAQ rule. | Manager |
| **DELETE**| `/faq/{id}` | Delete canned FAQ rule. | Manager |
| **GET** | `/analytics/gaps` | Audit document search gaps/analytics. | Manager |
| **GET** | `/analytics/activity` | Fetch system audit operations logs. | Manager |
| **GET** | `/settings` | Fetch RAG parameters. | Manager |
| **POST** | `/settings` | Save customized settings & Prompts. | Manager |
| **POST** | `/settings/reset` | Reset configuration parameters. | Manager |
| **GET** | `/sessions` | List chat conversations history. | Token Holder |
| **POST** | `/sessions` | Create a new chat session. | Token Holder |
| **GET** | `/sessions/{id}/messages`| Fetch chat messages list. | Token Holder |
| **POST** | `/sessions/{id}/ask` | Query the RAG RAG pipeline. | Token Holder |
| **DELETE**| `/sessions/{id}` | Delete chat conversation. | Token Holder |

---

## 🗄 Storage & Production Deployments

For details on persistent storage configuration (attaching Railway volumes) and staging instructions on Cloud providers (Vercel & Railway), please refer to the following documents:
- [DEPLOYMENT_REPORT.md](./DEPLOYMENT_REPORT.md) — Staging components list.
- [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) — Step-by-step production hosting manual.
