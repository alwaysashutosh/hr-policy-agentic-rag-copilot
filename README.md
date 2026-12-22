# NovaRetail HR Policy Copilot

NovaRetail HR Policy Copilot is a sample employee support app for finding answers in company HR documents. It uses a LangGraph workflow to retrieve and assess private policy content first, and turns to Tavily search when the internal material does not provide enough evidence. Answers show the route taken through the workflow so employees and HR reviewers can understand where the response came from.

NovaRetail is a fictional 3,000-employee retail company used for this project. The repository includes sample HR materials for demonstrations; they are not real company policies.

## What the app does

- Answers everyday HR questions using the private company knowledge base.
- Checks retrieved passages for relevance before generating a policy answer.
- Uses web search as a fallback for questions that depend on information outside the supplied HR documents.
- Rewrites an unclear or poorly matched question and retries retrieval, subject to the workflow's retry limit.
- Displays the workflow steps and records decision information in SQLite.
- Provides an ingestion path for adding HR documents.

For example, a question about annual leave should be answered from the sample handbook. A question about current public holidays may need web results; those results should be treated as external information for HR to verify.

## Request flow

```text
Employee question
        |
        v
FastAPI serves the web interface and chat endpoint
        |
        v
LangGraph routes the request
        |
        +--> Greeting or simple chat: respond directly
        |
        +--> HR question: retrieve passages from the Pinecone HR index
                    |
                    +--> Relevant evidence: draft an answer from the HR material
                    |
                    +--> Insufficient evidence: search with Tavily and assess results
                                   |
                                   +--> Useful results: draft an answer from web evidence
                                   +--> Still unclear: rewrite and retry, or report that evidence is insufficient
```

The workflow is intended to make the evidence source visible. A web-backed answer is not a company policy decision and should be checked by HR before being relied on.

## Components

| Area | Technology | Role in this project |
|---|---|---|
| Workflow | LangGraph | Routes questions and coordinates retrieval, grading, retries, and responses |
| Language model | OpenAI | Supports routing, evidence assessment, query rewriting, and answer generation |
| Embeddings | OpenAI `text-embedding-3-small` | Converts document text and questions into vectors |
| Private document search | Pinecone | Stores and retrieves the sample HR knowledge base |
| Web fallback | Tavily | Finds public information when private evidence is insufficient |
| API | FastAPI | Serves the chat and application endpoints |
| Interface | HTML, CSS, JavaScript | Provides the employee-facing chat experience |
| Audit records | SQLite | Stores workflow decision information |
| Packaging | Docker | Provides a container build for the application |

## Repository layout

```text
app/
  api/routes.py                 API routes
  core/config.py                Application settings
  core/logging.py               Logging setup
  rag/state.py                  Workflow state
  rag/vectorstore.py            Pinecone access
  rag/workflow.py               LangGraph workflow
  services/audit.py             SQLite audit records
  services/ingestion.py         Document ingestion support
  main.py                       FastAPI application
data/sample_kb/                 Demonstration HR documents
static/                         Browser assets
templates/                      HTML templates
uploads/                        Uploaded documents
Dockerfile                      Container build instructions
ingest_sample_kb.py             Loads the sample knowledge base
requirements.txt                Python dependencies
run.py                          Local application entry point
```

## Run locally

### 1. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\Activate.ps1
```

Or on macOS/Linux:

```bash
source venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set environment variables

Copy `.env.example` to `.env`, then provide the credentials and settings required by your environment:

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=fde-hr-policy-rag
PINECONE_NAMESPACE=company-hr-kb
OPENAI_MODEL=gpt-4o-mini
EMBEDDING_MODEL=text-embedding-3-small
ADMIN_API_KEY=replace-with-a-local-secret
APP_ENV=development
```

Use an index configured for the embedding dimensions expected by the selected embedding model. Keep actual credentials out of source control.

### 4. Ingest the sample documents

```bash
python ingest_sample_kb.py
```

### 5. Start the app

```bash
python run.py
```

Open `http://127.0.0.1:8080` for the interface or `http://127.0.0.1:8080/docs` for the FastAPI documentation.

## Demo questions

1. **How many annual leave days do employees receive?** This should be answered from the sample private HR documents when matching evidence is available.
2. **How many days per week can I work remotely?** This tests retrieval of a company-specific work policy.
3. **What are the latest public holiday rules in Bangladesh?** This can exercise the public web fallback if the private documents do not cover the question.
4. **What happens if mine is wrong?** This tests how the workflow handles an ambiguous question and weak evidence.

The exact route depends on the indexed documents and retrieved evidence. When the system cannot support an answer, it should indicate that the evidence is insufficient instead of presenting an unsupported policy claim.

## Scope

This repository is a demonstration of an HR-focused retrieval and answer workflow. Its sample content is fictional, and the project does not establish real employment policy or provide a substitute for HR review. Before using it with an organization, adapt the documents, access controls, retention settings, and operational safeguards to that organization's requirements.
