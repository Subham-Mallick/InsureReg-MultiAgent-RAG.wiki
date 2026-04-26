## 📄 Page 1: Home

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

