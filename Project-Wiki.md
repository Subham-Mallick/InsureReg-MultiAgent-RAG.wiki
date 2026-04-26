# InsureReg — GitHub Wiki Content

## 📄 Page 1: Home

> Paste this into the default **Home** wiki page.

---

# 🛡️ InsureReg — AI-Powered Insurance Regulatory Assistant

Welcome to the InsureReg Wiki! This is the complete technical and user documentation for the project.

**InsureReg** is a multi-agent AI system that answers insurance regulatory questions using a hierarchical agent architecture powered by RAG (Retrieval-Augmented Generation). It is designed for Indian insurance companies operating under IRDAI (Insurance Regulatory and Development Authority of India) guidelines.

## ✨ Key Highlights

| Feature | Description |
|---|---|
| 🤖 **10 AI Agents** | 1 Orchestrator + 3 Group Supervisors + 6 Department Agents |
| 📚 **RAG Pipeline** | Retrieves from department-specific ChromaDB vector stores before answering |
| 🎯 **Smart Routing** | LLM-powered structured routing with confidence scoring |
| 📋 **Audit Trail** | Every query, routing decision, and response is logged for compliance |
| 🖥️ **Streamlit UI** | 4-page web app with live orchestration trace and document upload |
| 💰 **Cost-Effective** | Runs on GPT-4o-mini for both routing and generation |

## 🏗️ Architecture at a Glance

```
                    ┌──────────────────────────┐
                    │    🎯 ORCHESTRATOR        │
                    │   Query Analysis &        │
                    │   Department Routing      │
                    └──────────┬───────────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
    ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
    │ 👤 GROUP A   │ │ 🏠 GROUP B   │ │ ✈️ GROUP C   │
    │  Individual  │ │    Asset     │ │  Specialty   │
    │  Protection  │ │  Protection  │ │  Insurance   │
    └──────┬───────┘ └──────┬───────┘ └──────┬───────┘
       ┌───┴───┐       ┌───┴───┐       ┌───┴───┐
       ▼       ▼       ▼       ▼       ▼       ▼
    ❤️ Life  🏥Health 🚗Motor 🏠Home  ✈️Travel 🏢Business
```

## 📖 Wiki Pages

| Page | What You'll Learn |
|---|---|
| [Getting Started](Getting-Started) | Installation, setup, and first run |
| [Architecture](Architecture) | 3-tier agent hierarchy and data flow |
| [RAG Pipeline](RAG-Pipeline) | Document ingestion, vector stores, and retrieval |
| [Configuration Guide](Configuration-Guide) | All tunable parameters and environment setup |
| [Department Reference](Department-Reference) | Details on all 6 insurance departments |
| [UI Guide](UI-Guide) | Walkthrough of all 4 Streamlit pages |
| [API & Module Reference](API-and-Module-Reference) | File-by-file code reference |
| [Adding a New Department](Adding-a-New-Department) | Step-by-step guide to extend the system |
| [FAQ & Troubleshooting](FAQ-and-Troubleshooting) | Common issues and their solutions |

## 🛠️ Tech Stack

- **Language:** Python 3.10+
- **LLM Framework:** LangChain + LangGraph
- **LLM:** OpenAI GPT-4o-mini
- **Embeddings:** OpenAI `text-embedding-3-small`
- **Vector Database:** ChromaDB (persistent, file-based)
- **Frontend:** Streamlit (multi-page app)
- **Document Parsing:** PyPDF2

---

---

## 📄 Page 2: Getting Started

> Create a new wiki page titled **Getting-Started**.

---

# 🚀 Getting Started

## Prerequisites

- Python 3.10 or higher
- An [OpenAI API key](https://platform.openai.com/api-keys) with access to `gpt-4o-mini` and `text-embedding-3-small`
- Git (for cloning the repo)

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/insure-reg.git
cd insure-reg/insure_reg
```

### 2. Create & Activate a Virtual Environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the `insure_reg/` directory:

```env
OPENAI_API_KEY=sk-your-openai-api-key-here
```

> ⚠️ **Important:** Never commit your `.env` file to version control. It is already included in `.gitignore`.

### 5. Run the Application

```bash
streamlit run app.py
```

The app will open at `http://localhost:8501`.

## First Run Behaviour

On the first launch, InsureReg will:

1. **Auto-create** all required data directories (`data/documents/`, `data/vectorstore/`, etc.)
2. **Auto-ingest** sample regulatory documents from `data/sample_docs/` into ChromaDB for all 6 departments
3. Display a toast notification: _"✅ Sample documents ingested for all 6 departments!"_

You can start chatting immediately after the auto-ingestion completes.

## Quick Test

1. Navigate to the **💬 Chat** page
2. Click one of the sample question buttons, e.g.: _"What is the free-look period for a ULIP policy?"_
3. Watch the live orchestration trace as the system:
   - Routes your query to **Life Insurance** via the Orchestrator
   - Retrieves relevant chunks from ChromaDB
   - Generates a response with source citations
4. Check the **📋 Audit Log** page to see your query logged with routing details

---

---

## 📄 Page 3: Architecture

> Create a new wiki page titled **Architecture**.

---

# 🏗️ Architecture

InsureReg uses a **3-tier hierarchical multi-agent architecture** where each tier has a distinct responsibility.

## Why Multi-Agent?

A single chatbot would struggle with:
- **Cross-domain confusion** — Mixing life insurance rules with motor insurance rules
- **Prompt overload** — One massive prompt with all regulations would degrade accuracy
- **Traceability** — No way to know which "department" handled a query

The multi-agent design solves all three by giving each department its own specialised agent, its own vector store, and its own system prompt.

## The 3 Tiers

### Tier 1: Orchestrator (`orchestrator.py`)

The **single entry point** for all user queries. It:

1. Receives the raw user query
2. Sends it to GPT-4o-mini with descriptions of all 6 departments
3. Gets back a **structured routing decision** (group, department, reasoning, confidence)
4. Passes the query to the correct Group Supervisor

**Key technical details:**
- Uses `pydantic.BaseModel` + `llm.with_structured_output()` to force the LLM to return valid JSON
- Validates group-department consistency (auto-corrects mismatches)
- Includes a confidence calibration guide in the prompt so the LLM doesn't default to 0.9

### Tier 2: Group Supervisors (`group_supervisors/`)

Three supervisors, each managing 2 department agents:

| Supervisor | Departments |
|---|---|
| Individual Protection | Life Insurance, Health Insurance |
| Asset Protection | Motor Insurance, Home & Property Insurance |
| Specialty Insurance | Travel Insurance, Business & Corporate Insurance |

In the primary flow, the Orchestrator already picks the exact department, so the supervisor acts as a **pass-through**. But it has its own LLM-based routing as a fallback if no `target_department` is specified.

### Tier 3: Department Agents (`department_agents/`)

Six specialised agents that do the actual work using the **RAG pipeline**:

```
User Query
    │
    ▼
┌─────────────────────────────┐
│  1. RETRIEVE                │  → ChromaDB similarity search (top-5 chunks)
│  2. AUGMENT                 │  → Inject chunks into prompt as context
│  3. GENERATE                │  → GPT-4o-mini writes answer using only context
└─────────────────────────────┘
    │
    ▼
Response with source citations
```

Each agent has:
- Its own **system prompt** with domain-specific persona and rules
- Its own **ChromaDB collection** with department-specific documents
- **Strict grounding rules** — answers only from retrieved context, never from training data

## Data Flow Diagram

```
User Query
    │
    ├─→ Orchestrator ──→ RoutingDecision {group, department, confidence, reasoning}
    │
    ├─→ Group Supervisor ──→ Selects department agent (or uses orchestrator's pick)
    │
    ├─→ Department Agent
    │       ├─→ RetrieverFactory.retrieve_documents() ──→ ChromaDB
    │       ├─→ Format context with source citations
    │       └─→ LLM Chain (system_prompt + context + query) ──→ Response
    │
    ├─→ Audit Trail ──→ audit_log.json
    │
    └─→ Streamlit UI ──→ Display response + trace + sources
```

## Singleton Pattern

All agents, supervisors, and managers are instantiated as **module-level singletons**:

```python
# Example from orchestrator.py
orchestrator = Orchestrator()      # Created once when module is imported

# Example from retriever_factory.py
retriever_factory = RetrieverFactory()
```

This avoids re-initializing LLM clients on every query and ensures consistent state.

## Lazy Loading

To prevent circular imports, group supervisors are loaded **on first access**:

```python
@property
def supervisors(self):
    if self._supervisors is None:
        from agents.group_supervisors.individual_protection_supervisor import ...
        # ... load all 3 supervisors
    return self._supervisors
```

---

---

## 📄 Page 4: RAG Pipeline

> Create a new wiki page titled **RAG-Pipeline**.

---

# 📚 RAG Pipeline

RAG (Retrieval-Augmented Generation) is the core technique that makes InsureReg accurate. Instead of relying on the LLM's training data, we **retrieve** relevant document chunks and include them in the prompt.

## Pipeline Overview

```
Documents (PDF/TXT)
        │
        ▼
  ┌─────────────┐
  │   INGEST     │   Load → Split → Embed → Store
  └──────┬──────┘
         │
         ▼
  ┌─────────────┐
  │  CHROMADB   │   Persistent vector database (per-department collections)
  └──────┬──────┘
         │
         ▼
  ┌─────────────┐
  │  RETRIEVE    │   Similarity search → Top-K chunks → Format as context
  └──────┬──────┘
         │
         ▼
  ┌─────────────┐
  │  GENERATE    │   System prompt + context + query → GPT-4o-mini → Response
  └─────────────┘
```

## 1. Document Ingestion (`document_ingestion.py`)

### Supported Formats
- **PDF** — Extracted page-by-page using PyPDF2
- **TXT / MD** — Read as a single document

### Chunking Strategy

Documents are split using LangChain's `RecursiveCharacterTextSplitter`:

| Parameter | Value | Rationale |
|---|---|---|
| `chunk_size` | 1000 characters | Large enough for meaningful context, small enough for precise retrieval |
| `chunk_overlap` | 200 characters | Ensures no information is lost at chunk boundaries |
| `separators` | `["\n\n", "\n", ". ", " ", ""]` | Tries to split at natural boundaries (paragraphs → sentences → words) |

### Metadata

Each chunk carries metadata for traceability:

```python
{
    "source": "IRDAI_Guidelines.pdf",     # Original filename
    "file_path": "/full/path/to/file",    # Absolute path
    "file_type": ".pdf",                  # Extension
    "page_number": 3,                     # PDF page (if applicable)
    "department": "life_insurance"         # Target department
}
```

### Ingestion Entry Points

| Method | Use Case |
|---|---|
| `ingest_file(path, dept)` | Single file → single department |
| `ingest_uploaded_file(st_file, dept)` | Streamlit upload → saves to disk → ingests |
| `ingest_directory(dir, dept)` | All files in a directory → single department |
| `ingest_sample_docs()` | Auto-ingest `data/sample_docs/{dept}/` for all 6 departments |

## 2. Vector Store Management (`vectorstore_manager.py`)

### Collection Structure

Each department gets its own ChromaDB collection:

```
data/vectorstore/
  └── (ChromaDB internal files)
      ├── insure_reg_life_insurance
      ├── insure_reg_health_insurance
      ├── insure_reg_motor_insurance
      ├── insure_reg_home_property_insurance
      ├── insure_reg_travel_insurance
      └── insure_reg_business_insurance
```

### Embedding Model

Uses OpenAI's `text-embedding-3-small` (1536 dimensions). Both document chunks and user queries are embedded using this model for consistent similarity matching.

### Key Operations

| Method | Description |
|---|---|
| `get_vectorstore(dept)` | Get or create a Chroma instance for a department |
| `get_collection_stats(dept)` | Check how many chunks are indexed |
| `delete_collection(dept)` | Delete and re-ingest a department's data |

## 3. Retrieval (`retriever_factory.py`)

### Search Strategy

The retriever uses a **two-tier fallback**:

1. **Primary**: `similarity_search_with_relevance_scores(query, k=5)`
   - Returns documents with cosine similarity scores (0.0 to 1.0)
   - Enables the UI to show relevance percentages

2. **Fallback**: `similarity_search(query, k=5)`
   - Used if scored search fails (e.g., incompatible ChromaDB version)
   - All scores default to `1.0`

3. **Empty check**: If the collection has 0 documents, returns `[]` immediately

### Return Format

```python
[
    {
        "content": "The free-look period for ULIP policies is 15 days...",
        "source": "Life_Insurance_IRDAI.pdf",
        "file_path": "/data/sample_docs/life_insurance/...",
        "page_number": 3,
        "score": 0.872
    },
    # ... up to 5 chunks
]
```

## 4. Grounding Rules

The department agent's prompt explicitly enforces:

1. ✅ Answer **ONLY** using retrieved context
2. ❌ Never use external/training data knowledge
3. 📝 Always cite the source document by name
4. 🚫 If context is empty → say "I don't have information on this topic"
5. 🔀 If query is out of scope → say "This appears outside the scope of [Department]"
6. ⚠️ End every response with a disclaimer

---

---

## 📄 Page 5: Configuration Guide

> Create a new wiki page titled **Configuration-Guide**.

---

# ⚙️ Configuration Guide

All configuration is centralised in two files under `config/`.

## Environment Variables (`.env`)

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | ✅ Yes | Your OpenAI API key |

## Model Configuration (`settings.py`)

### LLM Settings

```python
LLM_MODEL = "gpt-4o-mini"         # Change to "gpt-4o" for higher accuracy (higher cost)
LLM_TEMPERATURE = 0.2             # Low temp for factual regulatory answers
```

### Embedding Settings

```python
EMBEDDING_MODEL = "text-embedding-3-small"
EMBEDDING_DIMENSIONS = 1536
```

> ⚠️ **Warning:** If you change the embedding model after documents have been ingested, you must **re-ingest all documents**. Different models produce incompatible vector spaces.

### RAG Tuning Parameters

| Parameter | Default | What It Controls |
|---|---|---|
| `CHUNK_SIZE` | 1000 | Characters per chunk. Larger = more context but less precise retrieval |
| `CHUNK_OVERLAP` | 200 | Overlap between chunks. Prevents information loss at boundaries |
| `RETRIEVAL_K` | 5 | Number of chunks retrieved per query. Higher = more context but more noise |
| `SIMILARITY_THRESHOLD` | 0.0 | Minimum score to include a chunk. Set to 0 to use all top-K |

### Directory Paths

All auto-created relative to the project root:

```python
BASE_DIR         = insure_reg/
DATA_DIR         = insure_reg/data/
DOCUMENTS_DIR    = insure_reg/data/documents/       # User uploads
VECTORSTORE_DIR  = insure_reg/data/vectorstore/     # ChromaDB storage
SAMPLE_DOCS_DIR  = insure_reg/data/sample_docs/     # Pre-bundled docs
AUDIT_LOG_DIR    = insure_reg/data/audit_logs/       # Audit trail
```

## Department Configuration (`department_config.py`)

Each department is registered in the `DEPARTMENT_METADATA` dictionary. See the [Department Reference](Department-Reference) page for full details.

To add a new department, see [Adding a New Department](Adding-a-New-Department).

---

---

## 📄 Page 6: Department Reference

> Create a new wiki page titled **Department-Reference**.

---

# 🏢 Department Reference

InsureReg has **6 insurance departments** organised into **3 groups**.

## Group 1: Individual Protection 👤

### ❤️ Life Insurance

| Field | Details |
|---|---|
| **ID** | `life_insurance` |
| **Scope** | Term life, endowment plans, ULIPs, pension/annuity, maturity/surrender, nominations |
| **Sample Query** | _"What is the free-look period for a ULIP policy?"_ |
| **IRDAI Focus** | Product approval, surrender value, claims settlement timelines |

### 🏥 Health Insurance

| Field | Details |
|---|---|
| **ID** | `health_insurance` |
| **Scope** | Mediclaim, critical illness, cashless claims, TPA processes, waiting periods, portability |
| **Sample Query** | _"What is the waiting period for pre-existing diseases?"_ |
| **IRDAI Focus** | Standardised products, pre-existing conditions, sub-limits, copay rules |

## Group 2: Asset Protection 🏠

### 🚗 Motor Insurance

| Field | Details |
|---|---|
| **ID** | `motor_insurance` |
| **Scope** | Third-party liability, comprehensive/own-damage, NCB, IDV calculation, accident claims |
| **Sample Query** | _"How does no-claim bonus transfer work when buying a new car?"_ |
| **IRDAI Focus** | Motor Vehicles Act 1988, mandatory third-party coverage, premium tariffs |

### 🏠 Home & Property Insurance

| Field | Details |
|---|---|
| **ID** | `home_property_insurance` |
| **Scope** | Structure/contents coverage, fire/flood/earthquake, burglary, property valuation |
| **Sample Query** | _"Does home insurance cover damage from waterlogging?"_ |
| **IRDAI Focus** | Standard fire policy, natural calamity riders, reinstatement valuation |

## Group 3: Specialty Insurance ✈️

### ✈️ Travel Insurance

| Field | Details |
|---|---|
| **ID** | `travel_insurance` |
| **Scope** | International/domestic travel, trip cancellation, lost baggage, medical emergencies, visa coverage |
| **Sample Query** | _"Is travel insurance mandatory for Schengen visa?"_ |
| **IRDAI Focus** | Coverage adequacy, claim timelines, geographical exclusions |

### 🏢 Business & Corporate Insurance

| Field | Details |
|---|---|
| **ID** | `business_insurance` |
| **Scope** | Group health/life, professional liability, marine cargo, keyman insurance, workers' compensation |
| **Sample Query** | _"What are the eligibility criteria for group health insurance?"_ |
| **IRDAI Focus** | Group insurance guidelines, minimum group size, employer–employee structures |

---

---

## 📄 Page 7: UI Guide

> Create a new wiki page titled **UI-Guide**.

---

# 🖥️ UI Guide

InsureReg is a Streamlit multi-page application with 4 pages plus a landing page.

## Landing Page (`app.py`)

The home page provides:
- **Hero stats** — 6 Departments, 3 Supervisors, 1 Orchestrator
- **Architecture diagram** — ASCII visualisation of the 3-tier hierarchy
- **Department cards** — 2×3 grid showing all departments with descriptions and group badges
- **Getting started instructions** — Quick navigation guide

On **first run**, this page auto-ingests sample documents if the vector store is empty.

## 💬 Chat Page

**The primary user interface.** Users ask insurance regulatory questions and receive AI-generated answers.

### Features:
- **Sample question buttons** — 6 pre-set questions (one per department) for quick testing
- **Live orchestration trace** — A real-time `st.status()` panel showing each step:
  - 🎯 Orchestrator routing decision
  - 📂 Group Supervisor dispatch
  - 🔍 ChromaDB retrieval results
  - ✍️ GPT-4o-mini response generation
- **Orchestration trace card** — Expandable post-response panel with metrics (group, department, routing confidence, composite confidence)
- **Source citations** — Expandable panel with document names, relevance scores, and content previews
- **Chat history** — Full conversation stored in `st.session_state`

### Confidence Scores:
- **Routing confidence** — How sure the Orchestrator is about the department choice (from the LLM)
- **Retrieval confidence** — Average similarity score of retrieved chunks
- **Composite confidence** — `60% × routing + 40% × retrieval` (weighted blend)

## 📤 Upload Documents Page

Upload your own regulatory PDFs, TXT, or MD files into a department's knowledge base.

### Workflow:
1. Select the target department from the dropdown
2. Upload one or more files (PDF, TXT, MD)
3. Click **"🚀 Ingest Documents"**
4. Watch the progress bar as files are processed
5. View results: pages loaded and chunks created per file

Also includes a **"📦 Ingest All Sample Docs"** button for one-click bulk ingestion.

## 📊 Department Info Page

A dashboard showing the health of each department's knowledge base:

- **Summary stats** — Total departments, active departments, total chunks indexed
- **Per-group department cards** — Status indicator (✅ Active or ⏳ Empty) with chunk counts
- **Sample queries** — Expandable per department
- **Management tools**:
  - 🔄 Refresh Stats
  - 🗑️ Reset (delete) a department's collection

## 📋 Audit Log Page

Complete query routing trail for regulatory compliance:

- **Summary stats** — Total queries, average confidence, departments used
- **Department distribution** — Visual bar chart of queries per department
- **Filterable query history** — Search by keyword, filter by department
- **Expandable log entries** — Query, group, department, confidence, reasoning, sources, response preview
- **Clear logs** — Button to wipe the audit trail

---

---

## 📄 Page 8: API and Module Reference

> Create a new wiki page titled **API-and-Module-Reference**.

---

# 📦 API & Module Reference

## Project Structure

```
insure_reg/
├── app.py                    # Streamlit entry point
├── config/
│   ├── settings.py           # Global configuration constants
│   └── department_config.py  # Department metadata registry
├── agents/
│   ├── orchestrator.py       # Tier 1: Query router
│   ├── group_supervisors/
│   │   ├── base_supervisor.py
│   │   ├── individual_protection_supervisor.py
│   │   ├── asset_protection_supervisor.py
│   │   └── specialty_insurance_supervisor.py
│   └── department_agents/
│       ├── base_agent.py     # RAG pipeline template
│       ├── life_insurance_agent.py
│       ├── health_insurance_agent.py
│       ├── motor_insurance_agent.py
│       ├── home_property_agent.py
│       ├── travel_insurance_agent.py
│       └── business_insurance_agent.py
├── rag/
│   ├── document_ingestion.py
│   ├── vectorstore_manager.py
│   └── retriever_factory.py
├── ui/components/
│   ├── styles.py
│   └── sidebar.py
├── pages/
│   ├── 1_💬_Chat.py
│   ├── 2_📤_Upload_Documents.py
│   ├── 3_📊_Department_Info.py
│   └── 4_📋_Audit_Log.py
└── utils/
    ├── logger.py
    └── audit.py
```

## Core Classes

### `Orchestrator` (`agents/orchestrator.py`)

| Method | Description |
|---|---|
| `route(query) → RoutingDecision` | Analyses query and returns structured routing decision |
| `process_query(query) → dict` | Full pipeline: route → supervisor → agent → audit |

**Singleton:** `orchestrator`

### `RoutingDecision` (Pydantic Model)

| Field | Type | Description |
|---|---|---|
| `group` | `Literal[...]` | One of 3 group names |
| `department` | `Literal[...]` | One of 6 department IDs |
| `reasoning` | `str` | Why this routing was chosen |
| `confidence` | `float` | 0.0 to 1.0 |

### `GroupSupervisor` (`agents/group_supervisors/base_supervisor.py`)

| Method | Description |
|---|---|
| `route_query(query) → str` | LLM-based routing within the group |
| `process_query(query, target_department?) → dict` | Dispatch to the target agent |

### `BaseDepartmentAgent` (`agents/department_agents/base_agent.py`)

| Method | Description |
|---|---|
| `retrieve_context(query) → (str, list)` | Retrieve and format relevant chunks |
| `process_query(query) → dict` | Full RAG: retrieve → generate → return |

### `DocumentIngestionPipeline` (`rag/document_ingestion.py`)

| Method | Description |
|---|---|
| `load_file(path) → List[Document]` | Load PDF or text file |
| `chunk_documents(docs) → List[Document]` | Split into chunks |
| `ingest_file(path, dept) → dict` | Full pipeline for one file |
| `ingest_uploaded_file(st_file, dept) → dict` | Handle Streamlit upload |
| `ingest_sample_docs() → dict` | Bulk ingest sample docs |

**Singleton:** `ingestion_pipeline`

### `VectorStoreManager` (`rag/vectorstore_manager.py`)

| Method | Description |
|---|---|
| `get_vectorstore(dept) → Chroma` | Get/create ChromaDB store |
| `get_collection_stats(dept) → dict` | Document count + status |
| `get_all_stats() → list` | Stats for all departments |
| `delete_collection(dept)` | Delete and reset a collection |

**Singleton:** `vectorstore_manager`

### `RetrieverFactory` (`rag/retriever_factory.py`)

| Method | Description |
|---|---|
| `retrieve_documents(dept, query) → list` | Similarity search with fallback |
| `get_collection_doc_count(dept) → int` | Quick count of indexed chunks |

**Singleton:** `retriever_factory`

### `AuditTrail` (`utils/audit.py`)

| Method | Description |
|---|---|
| `log_query(...)` | Record a complete query-response cycle |
| `get_recent_logs(n) → list` | Get last N log entries |
| `get_department_stats() → dict` | Query count per department |
| `clear_logs()` | Delete all audit entries |

**Singleton:** `audit_trail`

---

---

## 📄 Page 9: Adding a New Department

> Create a new wiki page titled **Adding-a-New-Department**.

---

# ➕ Adding a New Department

InsureReg is designed to be easily extensible. Follow these 4 steps to add a new insurance department.

## Example: Adding "Crop Insurance" 🌾

### Step 1: Register the Department in Config

**File:** `config/department_config.py`

Add a new entry to `DEPARTMENT_METADATA`:

```python
"crop_insurance": {
    "name": "Crop Insurance",
    "icon": "🌾",
    "group": "specialty_insurance",  # Or a new group
    "description": "Handles queries about crop insurance schemes, PMFBY, weather-based "
                   "crop insurance, claim procedures, and yield assessment norms.",
    "sample_queries": [
        "What is the premium subsidy under PMFBY?",
        "How is crop loss assessment done?",
        "What is the claim window for weather-based crop insurance?",
    ],
    "system_prompt": (
        "You are a specialized Crop Insurance regulatory assistant... "
        # ... domain-specific persona and rules
    ),
},
```

### Step 2: Add to Settings

**File:** `config/settings.py`

Add the department ID to `DEPARTMENTS`:

```python
DEPARTMENTS = [
    "life_insurance",
    "health_insurance",
    "motor_insurance",
    "home_property_insurance",
    "travel_insurance",
    "business_insurance",
    "crop_insurance",          # ← New
]
```

Add it to the appropriate group in `DEPARTMENT_GROUPS`:

```python
DEPARTMENT_GROUPS = {
    "individual_protection": ["life_insurance", "health_insurance"],
    "asset_protection": ["motor_insurance", "home_property_insurance"],
    "specialty_insurance": ["travel_insurance", "business_insurance", "crop_insurance"],  # ← Added
}
```

### Step 3: Create the Agent File

**File:** `agents/department_agents/crop_insurance_agent.py`

```python
"""
InsureReg - Crop Insurance Department Agent
Handles queries about PMFBY, weather-based insurance, and crop loss assessment.
"""

from agents.department_agents.base_agent import BaseDepartmentAgent


class CropInsuranceAgent(BaseDepartmentAgent):
    """Specialized agent for Crop Insurance regulatory queries."""

    def __init__(self):
        super().__init__("crop_insurance")


# Singleton instance
crop_insurance_agent = CropInsuranceAgent()
```

### Step 4: Register with the Group Supervisor

**File:** `agents/group_supervisors/specialty_insurance_supervisor.py`

```python
from agents.department_agents.crop_insurance_agent import crop_insurance_agent

class SpecialtyInsuranceSupervisor(GroupSupervisor):
    def __init__(self):
        super().__init__(
            group_name="Specialty Insurance",
            department_ids=["travel_insurance", "business_insurance", "crop_insurance"],
            agents={
                "travel_insurance": travel_insurance_agent,
                "business_insurance": business_insurance_agent,
                "crop_insurance": crop_insurance_agent,       # ← New
            },
        )
```

### Step 5: Update the Orchestrator's Routing Schema

**File:** `agents/orchestrator.py`

Add `"crop_insurance"` to the `RoutingDecision` department literal:

```python
department: Literal[
    "life_insurance", "health_insurance",
    "motor_insurance", "home_property_insurance",
    "travel_insurance", "business_insurance",
    "crop_insurance"                                # ← New
]
```

### Step 6: Add Sample Documents (Optional)

Create `data/sample_docs/crop_insurance/` and add `.pdf` or `.txt` files with regulatory content. They will be auto-ingested on the next fresh launch.

---

That's it! The new department will automatically appear in:
- The landing page department grid
- The sidebar department list
- The Upload Documents dropdown
- The Department Info dashboard
- The Orchestrator's routing options

---

---

## 📄 Page 10: FAQ and Troubleshooting

> Create a new wiki page titled **FAQ-and-Troubleshooting**.

---

# ❓ FAQ & Troubleshooting

## Frequently Asked Questions

### Q: What LLM does InsureReg use?

**GPT-4o-mini** for both query routing and answer generation. This model offers a good balance between accuracy and cost. You can switch to `gpt-4o` in `config/settings.py` for higher accuracy at increased cost.

### Q: Does it hallucinate?

The RAG pipeline is designed to minimize hallucination:
- The prompt explicitly says **"Answer ONLY using the context provided"**
- If no relevant documents are found, the agent responds with _"I don't have information on this topic"_ instead of guessing
- All responses include source citations so users can verify

### Q: Where is the data stored?

All data is stored locally in `insure_reg/data/`:
- **Vector embeddings:** `data/vectorstore/` (ChromaDB persistent storage)
- **Uploaded files:** `data/documents/{department}/`
- **Audit logs:** `data/audit_logs/audit_log.json`

No data is sent to external services except OpenAI (for embeddings and LLM inference).

### Q: Can I use a different LLM?

Yes. LangChain makes it easy to swap providers:
1. Change `LLM_MODEL` in `settings.py`
2. If switching away from OpenAI, also change the `ChatOpenAI` import to `ChatAnthropic`, `ChatGoogle`, etc. in `base_agent.py` and `orchestrator.py`
3. For embeddings, update `EMBEDDING_MODEL` and the `OpenAIEmbeddings` import in `vectorstore_manager.py`

> ⚠️ Changing the embedding model requires **re-ingesting all documents**.

### Q: Is this suitable for production?

InsureReg is a **proof-of-concept / decision-support tool**. For production use, consider:
- Adding authentication (e.g., Streamlit's built-in auth or a reverse proxy)
- Migrating ChromaDB to a managed vector database (Pinecone, Weaviate)
- Adding rate limiting and error monitoring
- Implementing proper RBAC for document upload

## Troubleshooting

### "OPENAI_API_KEY not set" error

Ensure your `.env` file exists in the `insure_reg/` directory (not the project root), and contains:
```
OPENAI_API_KEY=sk-your-key-here
```

### "Collection is EMPTY" warning

The department's vector store has no documents. Solutions:
1. Go to **📤 Upload Documents** and upload relevant files
2. Click **"📦 Ingest All Sample Docs"** to load the pre-bundled sample documents
3. Check `data/sample_docs/{department}/` to ensure sample files exist

### Chat page is slow on first query

The first query triggers lazy initialization of:
- All 3 group supervisors
- All 6 department agents
- ChromaDB connections
- OpenAI embedding model

Subsequent queries are much faster because everything is cached as singletons.

### "similarity_search_with_relevance_scores failed" warning

This is a non-critical warning. The retriever automatically falls back to `similarity_search()` (without scores). This can happen with certain ChromaDB versions. The answers will still be accurate, but relevance scores in the UI will show as `100%`.

### How to reset a department's knowledge base

1. Go to **📊 Department Info**
2. Select the department from the dropdown
3. Click **"🗑️ Reset Selected Department"**
4. Re-upload or re-ingest documents

### Streamlit port conflict

If port 8501 is in use:
```bash
streamlit run app.py --server.port 8502
```
