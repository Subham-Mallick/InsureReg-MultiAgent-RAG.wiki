# InsureReg — Comprehensive Knowledge Transfer (KT) Document

> **Project**: InsureReg — AI-Powered Insurance Regulatory Assistant  
> **Stack**: Python · LangChain · OpenAI (GPT-4o-mini) · ChromaDB · Streamlit  
> **Architecture**: Hierarchical Multi-Agent System with RAG (Retrieval-Augmented Generation)

---

## 1. Project Overview

InsureReg is a **multi-agent AI system** designed to answer insurance regulatory questions for an Indian insurance company. Instead of a single monolithic chatbot, it uses a **3-tier hierarchical agent architecture**:

```
         ┌─────────────────────────────────┐
         │     🎯 ORCHESTRATOR (Tier 1)    │
         │  Analyzes query, picks department│
         └──────────────┬──────────────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
  ┌───────────┐  ┌───────────┐  ┌───────────┐
  │ 👤 Group A│  │ 🏠 Group B│  │ ✈️ Group C│   ← Tier 2: Group Supervisors
  │Individual │  │  Asset    │  │ Specialty │
  │Protection │  │Protection │  │ Insurance │
  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘
    ┌───┴───┐     ┌───┴───┐     ┌───┴───┐
    │       │     │       │     │       │
    ▼       ▼     ▼       ▼     ▼       ▼        ← Tier 3: Department Agents (with RAG)
  ❤️Life 🏥Health 🚗Motor 🏠Home ✈️Travel 🏢Biz
```

**Why this architecture?**
- **Separation of concerns**: Each department agent only knows about its own domain
- **Accurate routing**: The LLM-powered orchestrator analyses the query semantics before forwarding
- **Scalability**: Add a new department by creating one file and updating config
- **Traceability**: Every routing decision is logged for audit/compliance purposes

---

## 2. Directory Structure

```
insure_reg/
├── app.py                          ← Streamlit entry point (landing page)
├── requirements.txt                ← Python dependencies
├── .env                            ← Environment variables (OPENAI_API_KEY)
│
├── config/                         ← All configuration
│   ├── settings.py                 ← Paths, model params, RAG tuning, constants
│   └── department_config.py        ← Department metadata, system prompts, helper funcs
│
├── agents/                         ← The 3-tier agent hierarchy
│   ├── orchestrator.py             ← Tier 1: Top-level query router
│   ├── group_supervisors/          ← Tier 2: 3 group supervisors
│   │   ├── base_supervisor.py      ← Base class for all group supervisors
│   │   ├── individual_protection_supervisor.py
│   │   ├── asset_protection_supervisor.py
│   │   └── specialty_insurance_supervisor.py
│   └── department_agents/          ← Tier 3: 6 specialised RAG agents
│       ├── base_agent.py           ← Base class (RAG pipeline template)
│       ├── life_insurance_agent.py
│       ├── health_insurance_agent.py
│       ├── motor_insurance_agent.py
│       ├── home_property_agent.py
│       ├── travel_insurance_agent.py
│       └── business_insurance_agent.py
│
├── rag/                            ← RAG pipeline components
│   ├── document_ingestion.py       ← PDF/TXT → chunks → ChromaDB
│   ├── vectorstore_manager.py      ← ChromaDB client + per-department collections
│   └── retriever_factory.py        ← Creates LangChain retrievers, performs search
│
├── ui/                             ← Streamlit UI components
│   └── components/
│       ├── styles.py               ← Custom CSS (dark theme, glassmorphism)
│       └── sidebar.py              ← Sidebar with branding + department list
│
├── pages/                          ← Streamlit multi-page app pages
│   ├── 1_💬_Chat.py               ← Main chat interface with live orchestration trace
│   ├── 2_📤_Upload_Documents.py   ← Upload PDFs/TXTs into department knowledge base
│   ├── 3_📊_Department_Info.py    ← Dashboard showing vector store health per department
│   └── 4_📋_Audit_Log.py         ← Full audit trail of all queries + routing decisions
│
├── utils/                          ← Shared utilities
│   ├── logger.py                   ← Structured logging factory
│   └── audit.py                    ← JSON-based audit trail system
│
└── data/                           ← Runtime data (auto-created)
    ├── documents/                  ← User-uploaded documents (per department)
    ├── sample_docs/                ← Pre-bundled sample regulatory docs
    ├── vectorstore/                ← ChromaDB persistent storage
    └── audit_logs/                 ← JSON audit log files
```

---

## 3. Configuration Layer

### 3.1 [settings.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/config/settings.py)

This is the **single source of truth** for all tunable parameters.

| Constant | Value | Purpose |
|---|---|---|
| `LLM_MODEL` | `gpt-4o-mini` | The OpenAI model used by all agents (cost-effective) |
| `LLM_TEMPERATURE` | `0.2` | Low temperature for regulatory accuracy |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | OpenAI embedding model for vectorisation |
| `EMBEDDING_DIMENSIONS` | `1536` | Dimension of embedding vectors |
| `CHUNK_SIZE` | `1000` | Characters per text chunk during ingestion |
| `CHUNK_OVERLAP` | `200` | Overlap between adjacent chunks (for context continuity) |
| `RETRIEVAL_K` | `5` | Number of top-K chunks to retrieve per query |
| `SIMILARITY_THRESHOLD` | `0.0` | Accept all top-K (no score cutoff) |

**Key design decisions:**
- The **OpenAI API key** is loaded from `.env` via `python-dotenv` — never hardcoded
- All filesystem paths are computed relative to `BASE_DIR` (the parent of `config/`)
- Data directories are auto-created at import time via `mkdir(parents=True, exist_ok=True)`
- The `DEPARTMENTS` list and `DEPARTMENT_GROUPS` mapping are defined here for use across modules

### 3.2 [department_config.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/config/department_config.py)

The `DEPARTMENT_METADATA` dictionary is the **central registry** for all 6 departments. For each department it defines:

```python
{
    "name":           "Life Insurance",              # Display name
    "icon":           "❤️",                          # Emoji for the UI
    "group":          "individual_protection",        # Which group supervisor owns it
    "description":    "Handles queries about ...",    # Used by the Orchestrator for routing
    "sample_queries": ["What is the free-look.."],   # Shown in UI for users
    "system_prompt":  "You are a specialised ...",   # The persona prompt for this agent
}
```

**The 6 departments and their groups:**

| Group (Supervisor) | Department | Covers |
|---|---|---|
| Individual Protection | `life_insurance` | Term plans, ULIPs, pensions, nominations |
| Individual Protection | `health_insurance` | Mediclaim, TPA, cashless claims, portability |
| Asset Protection | `motor_insurance` | Third-party, comprehensive, NCB, IDV |
| Asset Protection | `home_property_insurance` | Fire, flood, earthquake, burglary |
| Specialty Insurance | `travel_insurance` | Trip cancellation, lost baggage, Schengen visa |
| Specialty Insurance | `business_insurance` | Group policies, keyman, marine cargo, D&O |

**Helper functions:**
- `get_department_names()` → list of `(id, display_name)` tuples
- `get_departments_in_group(group)` → list of department IDs in that group
- `get_group_for_department(dept_id)` → group name for a department

---

## 4. Agent Hierarchy (The Core Brain)

### 4.1 Tier 1 — Orchestrator

**File:** [orchestrator.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/agents/orchestrator.py)

The Orchestrator is the **entry point** for every user query. It performs two jobs:

1. **Route** — Decide which department should handle the query
2. **Dispatch** — Pass the query to the correct Group Supervisor

#### How routing works

```python
class RoutingDecision(BaseModel):    # Pydantic schema for structured LLM output
    group: Literal["individual_protection", "asset_protection", "specialty_insurance"]
    department: Literal["life_insurance", "health_insurance", ...]
    reasoning: str          # Why the LLM chose this department
    confidence: float       # 0.0 to 1.0
```

The Orchestrator uses **LangChain's `.with_structured_output()`** — this forces GPT-4o-mini to return a JSON object matching the `RoutingDecision` schema, instead of free-text. This eliminates parsing errors.

The routing prompt includes:
- Descriptions of all 6 departments (pulled from `DEPARTMENT_METADATA`)
- The group mapping (which departments belong to which groups)
- A **confidence calibration guide** (exact domain terms = 1.0, ambiguous = 0.5, vague = 0.3) to prevent the LLM from always saying "0.9"

#### Safety mechanisms

1. **Group-department consistency check** (lines 127-133): If the LLM says `group=asset_protection` but `department=life_insurance`, the code auto-corrects based on `get_group_for_department()`
2. **Error fallback** (lines 140-147): If routing fails entirely, defaults to `life_insurance` with confidence `0.1`
3. **Lazy supervisor loading** (lines 100-114): Group supervisors are imported on first use to avoid circular import issues

#### Full `process_query()` flow (lines 149-197)

```
User query → route() → supervisors[group].process_query() → result + routing metadata → audit_trail.log_query()
```

The result dict returned contains: `response`, `sources`, `department`, `agent_name`, `routing` (group, department, reasoning, confidence).

**Instantiation:** A **singleton** `orchestrator = Orchestrator()` is created at module level.

---

### 4.2 Tier 2 — Group Supervisors

**Base class:** [base_supervisor.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/agents/group_supervisors/base_supervisor.py)

Each group supervisor manages **exactly 2 department agents**. It can do its own LLM-based routing within the group, but in practice the Orchestrator already picks the exact department and passes it via `target_department`.

#### Key logic in `process_query()` (lines 92-117):

```python
def process_query(self, query, target_department=None):
    if target_department and target_department in self.department_ids:
        dept_id = target_department     # ← Skip routing, use orchestrator's decision
    else:
        dept_id = self.route_query(query)  # ← Fallback: do own routing
    
    agent = self.agents[dept_id]
    result = agent.process_query(query)   # ← Delegate to department agent (Tier 3)
    result["group"] = self.group_name
    return result
```

**The 3 concrete supervisors** are all one-liners that just pass their department agents to the base class:

| File | Group | Departments |
|---|---|---|
| [individual_protection_supervisor.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/agents/group_supervisors/individual_protection_supervisor.py) | Individual Protection | life_insurance, health_insurance |
| [asset_protection_supervisor.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/agents/group_supervisors/asset_protection_supervisor.py) | Asset Protection | motor_insurance, home_property_insurance |
| [specialty_insurance_supervisor.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/agents/group_supervisors/specialty_insurance_supervisor.py) | Specialty Insurance | travel_insurance, business_insurance |

All 3 are singletons created at module level.

---

### 4.3 Tier 3 — Department Agents (RAG Workers)

**Base class:** [base_agent.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/agents/department_agents/base_agent.py)

This is where the **actual answer generation** happens. Every department agent inherits from `BaseDepartmentAgent` and the base class implements the full **RAG pipeline**.

#### Constructor (`__init__`) — What gets set up:

1. **Load metadata** from `DEPARTMENT_METADATA[department_id]` (name, system prompt)
2. **Initialize the LLM** — `ChatOpenAI(model="gpt-4o-mini", temperature=0.2)`
3. **Build the RAG prompt** — The system prompt is constructed by concatenating:
   - The department-specific `system_prompt` (persona + domain rules)
   - Strict RAG instructions that tell the LLM to:
     - Use ONLY the provided context, never external knowledge
     - Say "I don't have information" if context is empty
     - Say "outside the scope" if query doesn't match the department
     - Cite source documents by filename
     - End with a disclaimer
4. **Build the LangChain chain** — `prompt | llm | StrOutputParser()` (LCEL syntax)

> [!IMPORTANT]
> The RAG instructions use `.replace("DEPT_NAME", self.name)` instead of `.format()` because the string also contains `{context}` and `{query}` which are LangChain template placeholders — using `.format()` would crash trying to fill those.

#### `retrieve_context(query)` — RAG Step 1: Retrieve

```python
documents = retriever_factory.retrieve_documents(self.department_id, query)
```

Gets the top-K relevant chunks from ChromaDB for this department. Each chunk is formatted as:

```
[Source 1: Life_Insurance_IRDAI_Guidelines.pdf (Page 3)] (Relevance: 87.2%)
<chunk content>
```

Returns `(formatted_context_string, list_of_source_dicts)`.

#### `process_query(query)` — RAG Step 2: Generate

```python
response = self.chain.invoke({"context": context, "query": query})
```

Passes the retrieved context + user query through the LangChain chain → gets the LLM response → returns a dict:

```python
{
    "response": "According to IRDAI guidelines...",
    "sources": [{"source": "file.pdf", "score": 0.87, ...}],
    "department": "life_insurance",
    "agent_name": "Life Insurance",
}
```

#### The 6 concrete department agents

Each is a **trivial subclass** that just calls `super().__init__("department_id")`:

```python
# Example: business_insurance_agent.py
class BusinessInsuranceAgent(BaseDepartmentAgent):
    def __init__(self):
        super().__init__("business_insurance")

business_insurance_agent = BusinessInsuranceAgent()  # Singleton
```

All 6 agents are identical in logic — they differ only by their `department_id`, which loads different metadata, system prompt, and ChromaDB collection.

---

## 5. RAG Pipeline

The RAG (Retrieval-Augmented Generation) pipeline has three components:

### 5.1 Document Ingestion

**File:** [document_ingestion.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/rag/document_ingestion.py)

This handles the **offline** step: loading documents, splitting them into chunks, and storing them in ChromaDB.

#### Pipeline: `Load → Chunk → Embed → Store`

```
PDF/TXT file
    │
    ▼
load_file()          → List[Document]  (one Document per page for PDFs)
    │
    ▼
chunk_documents()    → List[Document]  (RecursiveCharacterTextSplitter, 1000 chars, 200 overlap)
    │
    ▼
store.add_documents() → ChromaDB       (auto-embeds using OpenAI embeddings)
```

**Key methods:**

| Method | Purpose |
|---|---|
| `load_pdf_file(path)` | Uses `PyPDF2.PdfReader` to extract text page-by-page. Each page becomes a `Document` with metadata `{source, file_path, file_type, page_number}` |
| `load_text_file(path)` | Reads `.txt` or `.md` files as a single `Document` |
| `chunk_documents(docs)` | Splits using `RecursiveCharacterTextSplitter` with separators `["\n\n", "\n", ". ", " ", ""]` |
| `ingest_file(path, dept)` | Full pipeline for one file. Adds `department` to metadata, then embeds via `vectorstore_manager` |
| `ingest_uploaded_file(uploaded, dept)` | Saves a Streamlit `UploadedFile` to `data/documents/{dept}/` then calls `ingest_file()` |
| `ingest_sample_docs()` | Batch ingests all files from `data/sample_docs/{dept}/` for all 6 departments |

**Singleton:** `ingestion_pipeline = DocumentIngestionPipeline()`

### 5.2 Vector Store Manager

**File:** [vectorstore_manager.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/rag/vectorstore_manager.py)

Manages the **ChromaDB persistent client** and creates **one collection per department**.

#### Design:
- Uses **lazy initialisation** for both the embeddings model and the ChromaDB client (only created on first access)
- Collection naming convention: `insure_reg_{department_id}` (e.g., `insure_reg_life_insurance`)
- The `_stores` dict caches `Chroma` instances so each department's store is created only once

**Key methods:**

| Method | Purpose |
|---|---|
| `get_vectorstore(dept)` | Returns (or creates) the `Chroma` instance for a department |
| `get_collection_stats(dept)` | Returns `{department, document_count, status}` — used by the Department Info page |
| `get_all_stats()` | Calls `get_collection_stats()` for all 6 departments |
| `delete_collection(dept)` | Deletes a ChromaDB collection (for re-ingestion). Clears the cache too |

**Singleton:** `vectorstore_manager = VectorStoreManager()`

### 5.3 Retriever Factory

**File:** [retriever_factory.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/rag/retriever_factory.py)

Creates LangChain retrievers and performs the actual **similarity search** against ChromaDB.

#### `retrieve_documents(department, query)` — The main retrieval method

This uses a **two-tier fallback strategy:**

1. **Primary:** `similarity_search_with_relevance_scores(query, k=5)` — Returns documents with relevance scores (0-1)
2. **Fallback:** If (1) fails or returns 0 results → `similarity_search(query, k=5)` — Same search but without explicit scores (all scores default to `1.0`)
3. **Empty check:** If the collection has 0 documents, returns `[]` immediately with a warning

Each returned document is a dict:
```python
{
    "content":     "...chunk text...",
    "source":      "IRDAI_Guidelines.pdf",
    "file_path":   "/full/path/to/file",
    "page_number": 3,
    "score":       0.872
}
```

**Singleton:** `retriever_factory = RetrieverFactory()`

---

## 6. End-to-End Query Flow

Here is exactly what happens when a user types a question in the Chat page:

```
1. User types: "What is the free-look period for a ULIP policy?"
       │
       ▼
2. Chat page calls: run_with_live_trace(query)
       │
       ▼
3. ORCHESTRATOR routes the query:
   - Sends query + department descriptions to GPT-4o-mini
   - Gets back: { group: "individual_protection",
                   department: "life_insurance",
                   reasoning: "ULIP is a life insurance product",
                   confidence: 1.0 }
   - Validates group-department consistency
       │
       ▼
4. GROUP SUPERVISOR (Individual Protection) receives the query:
   - target_department="life_insurance" is already set by Orchestrator
   - Skips its own routing, directly calls: life_insurance_agent.process_query()
       │
       ▼
5. DEPARTMENT AGENT (Life Insurance) runs the RAG pipeline:
   a. RETRIEVE: retriever_factory.retrieve_documents("life_insurance", query)
      → ChromaDB similarity search → returns top 5 chunks with scores
   b. FORMAT: Chunks are formatted as numbered context with source citations
   c. GENERATE: chain.invoke({context: formatted_chunks, query: user_query})
      → GPT-4o-mini generates an answer using ONLY the retrieved context
      → Includes source citations and disclaimer
       │
       ▼
6. RESULT bubbles back up the hierarchy with metadata attached:
   { response, sources, department, agent_name, group, routing }
       │
       ▼
7. AUDIT TRAIL logs the complete record to data/audit_logs/audit_log.json
       │
       ▼
8. CHAT UI displays:
   - Live orchestration trace (st.status() panel)
   - The response with markdown formatting
   - Expandable sources panel with document names + relevance scores
   - Static trace summary card (collapsed by default)
```

---

## 7. Streamlit Frontend

### 7.1 Entry Point — [app.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/app.py)

This is the **landing page** (`streamlit run app.py`). It:
1. Sets page config (title, icon, layout)
2. Applies custom CSS and renders sidebar
3. Shows hero stats (6 departments, 3 supervisors, 1 orchestrator)
4. Displays the ASCII architecture diagram
5. Renders 6 department cards in a 2×3 grid
6. **Auto-ingests sample documents** on first run if vectorstore is empty

> [!TIP]
> The auto-ingest check uses `st.session_state.docs_ingested_checked` to run only once per session, preventing re-ingestion on every Streamlit rerun.

### 7.2 Chat Page — [1_💬_Chat.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/pages/1_%F0%9F%92%AC_Chat.py)

The **main interaction interface**. This is the most complex page.

#### Key features:

1. **Sample question buttons** — 6 pre-set questions (one per department) shown when chat is empty
2. **Live orchestration trace** — Uses `st.status()` to show a real-time progress panel:
   - 🎯 Orchestrator analyzing → routed to department
   - 📂 Group Supervisor dispatching
   - 🔍 RAG retrieval → N chunks found
   - ✍️ GPT-4o-mini generating response
3. **Composite confidence score** — Calculated as: `60% × routing_confidence + 40% × avg_retrieval_score`
4. **Post-response trace card** — `render_static_trace()` creates an expandable metrics panel showing group, department, routing confidence, and step-by-step trace
5. **Source citations** — Expandable panel listing each source document with relevance score and content preview

#### Chat state management (via `st.session_state`):
- `messages` — List of `{role, content, sources?, trace?}` dicts
- `processing` — Boolean flag to trigger query execution on rerun
- `docs_auto_ingested` — One-time sample docs check

#### Flow:
```
st.chat_input() → append user msg → set processing=True → st.rerun()
  → run_with_live_trace() → append assistant msg → set processing=False
```

### 7.3 Upload Page — [2_📤_Upload_Documents.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/pages/2_%F0%9F%93%A4_Upload_Documents.py)

Allows users to upload PDFs/TXTs into a specific department's knowledge base:

1. **Department selector** — Dropdown showing all 6 departments
2. **File uploader** — Accepts `.pdf`, `.txt`, `.md`, multiple files
3. **Ingest button** — Calls `ingestion_pipeline.ingest_uploaded_file()` for each file, with a progress bar
4. **Results display** — Shows pages loaded + chunks created per file
5. **Sample docs button** — One-click bulk ingest of all sample docs

### 7.4 Department Info Page — [3_📊_Department_Info.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/pages/3_%F0%9F%93%8A_Department_Info.py)

A **dashboard** showing the health of each department's knowledge base:

- **Summary stats** — Total departments, active departments, total chunks indexed, group supervisors
- **Per-group cards** — Shows each department with its status (`✅ Active — N chunks` or `⏳ No documents indexed`)
- **Sample queries** — Expandable per-department
- **Management tools** — Refresh stats button, reset (delete) a department's collection

### 7.5 Audit Log Page — [4_📋_Audit_Log.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/pages/4_%F0%9F%93%8B_Audit_Log.py)

Displays the **complete audit trail** for regulatory traceability:

- **Summary stats** — Total queries, average confidence, departments used
- **Department distribution chart** — CSS-based horizontal bar chart
- **Filterable query history** — Search by keyword, filter by department
- **Expandable log entries** — Each entry shows: query, group, department, confidence, routing reasoning, source count, response preview
- **Clear logs** — Button to wipe the audit trail

---

## 8. Utility Modules

### 8.1 Logger — [logger.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/utils/logger.py)

A simple logging factory that ensures consistent formatting across all modules:

```
2026-04-11 12:30:45 | InsureReg.Orchestrator       | INFO     | Processing query: What is...
```

- `get_logger(name)` — Creates a logger under the `InsureReg.{name}` namespace
- `log_routing_decision()` — Structured log for orchestrator routing with query, group, department, confidence
- `log_agent_action()` — Generic structured action log

### 8.2 Audit Trail — [audit.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/utils/audit.py)

A JSON file-based audit trail stored at `data/audit_logs/audit_log.json`.

Each entry records:
```json
{
    "id": 1,
    "timestamp": "2026-04-11T12:30:45",
    "query": "What is the free-look period...",
    "routing": {
        "group": "individual_protection",
        "department": "life_insurance",
        "confidence": 0.95,
        "reasoning": "ULIP is a life insurance product"
    },
    "response_preview": "According to IRDAI...",
    "sources_count": 5,
    "sources": [
        {"document": "IRDAI_Guidelines.pdf", "relevance_score": 0.87}
    ]
}
```

**Singleton:** `audit_trail = AuditTrail()`

---

## 9. UI Styling

### [styles.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/ui/components/styles.py)

Returns a `<style>` block with custom CSS applied via `st.markdown(get_custom_css(), unsafe_allow_html=True)`.

**Design system highlights:**
- **Font:** Inter from Google Fonts
- **Color palette:** Dark theme with blue-gold accents (`#1B4F8A`, `#2E86DE`, `#C9A227`)
- **Chat bubbles:** User = blue gradient with box-shadow, Assistant = transparent with glassmorphism
- **Cards:** Subtle borders with hover lift animations (`translateY(-2px)`)
- **Badges:** Three color variants — group (gold), department (blue), confidence (green)
- **Custom scrollbar:** Thin, semi-transparent

### [sidebar.py](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/ui/components/sidebar.py)

Renders the sidebar with:
1. **Gradient brand header** — "🛡️ InsureReg"
2. **Department list** — All 6 departments with icons
3. **Architecture summary** — Tier 1/2/3 with tech stack info
4. **Compliance disclaimer** — "Does not replace regulatory judgment"

---

## 10. Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Singleton** | Every agent, supervisor, factory, manager | Ensures one instance per component; avoids re-initializing LLMs |
| **Lazy initialization** | `orchestrator.supervisors`, `vectorstore_manager.embeddings` | Avoids circular imports and defers expensive operations |
| **Factory** | `RetrieverFactory` | Centralizes retriever creation and caching |
| **Template Method** | `BaseDepartmentAgent` → concrete agents | Shared RAG pipeline; subclasses only set the department ID |
| **Strategy (via config)** | `DEPARTMENT_METADATA` drives behaviour | New departments can be added by config, not code changes |
| **Chain of Responsibility** | Orchestrator → Supervisor → Agent | Each tier handles routing at its level, passes down |
| **Structured Output** | `RoutingDecision` Pydantic model | Forces LLM to return deterministic JSON, not free text |

---

## 11. Dependencies

From [requirements.txt](file:///c:/Users/subha/OneDrive/Desktop/Ai%20Projects/Group6%20-%20Project%20trial%201/insure_reg/requirements.txt):

| Package | Purpose |
|---|---|
| `langchain` | Core framework for LLM chains and orchestration |
| `langchain-openai` | OpenAI LLM and embedding integrations |
| `langchain-community` | Community vector store integrations (Chroma) |
| `langgraph` | Graph-based agent orchestration (mentioned in requirements, architecture is manual) |
| `chromadb` | Persistent vector database for embeddings |
| `openai` | Underlying OpenAI API client |
| `pypdf2` | PDF text extraction |
| `python-docx` | DOCX support (listed but not actively used in code) |
| `streamlit` | Web UI framework |
| `python-dotenv` | Load `.env` file for API keys |
| `pydantic` | Data validation and structured output schemas |
| `tiktoken` | Token counting for OpenAI models |

---

## 12. How to Run

```bash
# 1. Navigate to the project
cd insure_reg

# 2. Create virtual environment (if not exists)
python -m venv venv
venv\Scripts\activate       # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set your OpenAI API key in .env
echo OPENAI_API_KEY=sk-your-key-here > .env

# 5. Run the Streamlit app
streamlit run app.py
```

On first launch, the system will **auto-ingest sample documents** from `data/sample_docs/` into ChromaDB. You can then:
- Go to **💬 Chat** to ask questions
- Go to **📤 Upload Documents** to add your own PDFs
- Go to **📊 Department Info** to check knowledge base health
- Go to **📋 Audit Log** to review all past queries and routing decisions

---

## 13. Key Talking Points for KT

1. **"Why multi-agent instead of one chatbot?"** — Domain specialisation. Each agent has its own system prompt tuned for its regulatory domain, and its own vector store. This prevents cross-contamination of answers.

2. **"Why 3 tiers instead of 2?"** — The Group Supervisor is an intermediate routing layer that can do its own intra-group routing if the Orchestrator is uncertain. In practice, the Orchestrator picks the exact department, but the supervisor layer provides a fallback.

3. **"How is routing accuracy ensured?"** — (a) Structured output forces the LLM to pick from valid options, (b) group-department consistency is validated in code, (c) confidence calibration instructions prevent the LLM from always saying "0.9", (d) everything is logged for audit.

4. **"What happens if no documents are found?"** — The RAG prompt explicitly instructs the LLM to say "I don't have information" rather than hallucinating. The `retrieve_documents()` method returns `[]` and the context becomes "No relevant documents found."

5. **"Can I add a new department?"** — Yes. (a) Add an entry to `DEPARTMENT_METADATA`, (b) add the dept ID to `DEPARTMENTS` and `DEPARTMENT_GROUPS`, (c) create a one-file agent subclass, (d) update its group supervisor.

6. **"Why ChromaDB?"** — It's a lightweight, file-based vector database that needs no external server. Data persists in `data/vectorstore/` between app restarts.

7. **"Why `gpt-4o-mini`?"** — Cost-effective for production use. It handles routing and answer generation well enough for regulatory Q&A, at a fraction of GPT-4 cost.
