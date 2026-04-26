## 📄 Page 2: Getting Started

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