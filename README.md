# Local LLM + RAG for Test Case Generation Using Langflow

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-6366f1?style=for-the-badge)](https://local-llm-rag-for-test-case-generation.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/Manjusha3010/Local-LLM-RAG-for-Test-case-Generation)

Generate **QA test cases from your PRD (Product Requirements Document)** using a **local AI** — no cloud API keys required.

This project is a ready-to-import **[Langflow](https://www.langflow.org/)** workflow. You upload a PRD, the system learns from it, and then you ask questions like *"Write test cases for the login feature"* to get structured test cases grounded in your document.

> **Live project page:** [local-llm-rag-for-test-case-generation.vercel.app](https://local-llm-rag-for-test-case-generation.vercel.app/) — download the workflow, view the demo output, and follow quick setup steps (same approach as a portfolio landing page; the AI runs locally in Langflow, not on Vercel).

---

## What does this project do?

| You provide | You get |
|-------------|---------|
| A PRD file (PDF, Word, TXT, etc.) | Test cases in a markdown table |
| A question about what to test | Each row tied to **PRD Evidence** (no guessing) |

The AI only uses text from your PRD. It will **not** invent buttons, screens, or workflows that are not in the document.

---

## How it works (simple explanation)

This project uses **RAG** (Retrieval-Augmented Generation):

1. **Index** — Your PRD is split into small chunks and stored in a local vector database (Chroma).
2. **Retrieve** — When you ask a question, the most relevant PRD chunks are found.
3. **Generate** — A local LLM (via Ollama) writes test cases using only those chunks.

```mermaid
flowchart LR
    subgraph Index["Step 1: Index your PRD"]
        A[Upload PRD file] --> B[Split into chunks]
        B --> C[Create embeddings]
        C --> D[(Chroma DB)]
    end

    subgraph Query["Step 2: Ask for test cases"]
        E[Your question] --> F[Search Chroma]
        F --> G[Build prompt with PRD context]
        G --> H[Ollama LLM]
        H --> I[Test case table]
    end

    D --> F
```

Everything runs on **your machine**. Your documents never leave your computer.

---

## What you need before starting

### 1. Hardware (minimum)

- **RAM:** 8 GB (16 GB recommended)
- **Disk:** ~5 GB free (for models and vector database)
- **OS:** Windows, macOS, or Linux

### 2. Software

| Tool | What it does | Install link |
|------|--------------|--------------|
| **Ollama** | Runs the local AI models | [ollama.com/download](https://ollama.com/download) |
| **Langflow** | Visual workflow UI to run this project | [docs.langflow.org/get-started](https://docs.langflow.org/get-started-installation) |

### 3. AI models (download once)

Open a terminal and run:

```bash
ollama pull gemma3:4b
ollama pull nomic-embed-text
```

| Model | Role |
|-------|------|
| `gemma3:4b` | Writes the test cases |
| `nomic-embed-text` | Converts PRD text into searchable vectors |

> **Tip:** After installing Ollama, leave it running in the background. Langflow talks to it at `http://localhost:11434`.

---

## Quick start (step by step)

### Step 1 — Install and start Ollama

1. Install Ollama from [ollama.com/download](https://ollama.com/download).
2. Pull the models (see commands above).
3. Confirm Ollama is running:

```bash
ollama list
```

You should see `gemma3:4b` and `nomic-embed-text` in the list.

### Step 2 — Install and start Langflow

Follow the official guide: [Langflow installation](https://docs.langflow.org/get-started-installation).

A common way to run it:

```bash
pip install langflow
langflow run
```

Open Langflow in your browser (usually `http://localhost:7860`).

### Step 3 — Import this workflow

1. In Langflow, go to **Projects** or the main flows screen.
2. Click **Import** (or **Upload**).
3. Select `RAG_TestCaseGenerator.json` from this folder.
4. Open the imported flow named **RAG_TestCaseGenerator**.

You should see a canvas with connected blocks (nodes) like **Read File**, **Split Text**, **Chroma DB**, **Ollama**, and **Chat Input**.

### Step 4 — Update the Chroma storage path (important)

The workflow saves the vector database to a folder on disk. The default path in the file may point to another user's machine.

1. Click each **Chroma DB** node (there are two).
2. Find **Persist Directory**.
3. Set it to a folder on **your** computer, for example:
   - Windows: `C:\Users\YourName\.chroma\testcase_rag`
   - macOS/Linux: `/home/yourname/.chroma/testcase_rag`

Use the **same path** on both Chroma nodes.

### Step 5 — Index your PRD (first run)

1. Click the **Read File** node.
2. Upload your PRD (PDF, DOCX, TXT, MD, etc.).
3. Click **Run** on the flow (or run the indexing side of the graph).

This reads the file → splits it into chunks → stores embeddings in Chroma. You only need to repeat this when the PRD changes.

### Step 6 — Generate test cases (chat)

1. Open the **Playground** (chat panel) for this flow.
2. Type your requirement, for example:

```
Generate test cases for user login with valid and invalid credentials.
```

3. Press send and wait for the response.

---

## Example questions you can ask

```
Generate test cases for the password reset flow.
```

```
Write test cases for role-based access control mentioned in the PRD.
```

```
Create negative test cases for form validation on the registration page.
```

Be specific. The more your question matches wording in the PRD, the better the retrieved context.

---

## Output format

The AI returns a **single markdown table** with these columns:

| Column | Meaning |
|--------|---------|
| Test Case ID | Unique ID (e.g. TC-001) |
| Module | Feature area |
| Scenario | What is being tested |
| Preconditions | Setup before test |
| Steps | Test steps |
| Expected Result | What should happen |
| Priority | High / Medium / Low |
| Type | Positive / Negative / Boundary, etc. |
| PRD Evidence | Quote or reference from the PRD |

If the PRD does not support a test case, the workflow is configured **not** to invent one without evidence.

---

## Workflow components (what each block does)

| Component | Purpose |
|-----------|---------|
| **Read File** | Loads your PRD from disk |
| **Split Text** | Breaks the document into chunks (size: 400, overlap: 80) |
| **Ollama Embeddings** | Turns chunks into vectors (`nomic-embed-text`) |
| **Chroma DB (ingest)** | Saves chunks for later search |
| **Chat Input** | Your question in the Playground |
| **Chroma DB (search)** | Finds the most relevant PRD chunks (1 result) |
| **Parser** | Prepares retrieved text for the prompt |
| **Prompt Template** | Combines your question + PRD context + rules |
| **Ollama** | Generates test cases (`gemma3:4b`, temperature 0.24) |
| **Chat Output** | Shows the result in the Playground |

---

## Default settings (reference)

| Setting | Value |
|---------|-------|
| Langflow version | 1.8.2 |
| LLM model | `gemma3:4b` |
| Embedding model | `nomic-embed-text:latest` |
| Ollama URL | `http://localhost:11434` |
| Chunk size | 400 characters |
| Chunk overlap | 80 characters |
| Search results | 1 chunk per query |
| Collection name | `project4_testcase_rag_V2` |
| System prompt | Senior QA Test Architect — structured test cases from PRD only |

You can change the model in the **Ollama** node (e.g. `llama3.2:3b`) if you have pulled it with `ollama pull llama3.2:3b`.

---

## Customization tips

### Use a different LLM

1. Pull a model: `ollama pull llama3.2:3b`
2. In the **Ollama** node, select it under **Model Name**.

### Retrieve more PRD context

1. Open the **Chroma DB** node used for search.
2. Increase **Number of Results** (e.g. from `1` to `3`).
3. More context can help large PRDs; too much may confuse smaller models.

### Stricter or looser creativity

In the **Ollama** node, adjust **Temperature**:

- Lower (e.g. `0.1`) — more consistent, less creative
- Higher (e.g. `0.5`) — more varied wording (still bound by PRD rules in the prompt)

### Edit test case rules

Open the **Prompt Template** node and edit the **Template** field. The built-in rules require PRD evidence and discourage inventing UI details.

---

## Troubleshooting

### "Connection refused" or Ollama errors

- Make sure Ollama is installed and running.
- Check: `curl http://localhost:11434` (or open that URL in a browser).
- Confirm models are pulled: `ollama list`.

### Empty or generic test cases

- Re-run **Step 5** to re-index the PRD after uploading a new file.
- Ask a more specific question that matches PRD section names.
- Increase **Number of Results** in the search Chroma node.

### Wrong or missing PRD content

- Verify the file uploaded correctly in **Read File**.
- Try a plain `.txt` or `.md` export if PDF parsing fails.
- Check **Persist Directory** is writable and the same on both Chroma nodes.

### Slow responses

- Local models depend on CPU/GPU. `gemma3:4b` is relatively light; larger models are slower.
- First run after indexing may take longer while Chroma builds the index.

### Path errors on Windows

Use a simple path without special characters, e.g. `C:\Users\YourName\.chroma\testcase_rag`. Create the folder if it does not exist.

---

## Project structure

```
Local-LLM-RAG-for-Test-case-Generation/
├── index.html                     ← Vercel landing page (demo & downloads)
├── vercel.json                    ← Vercel static site config
├── README.md                      ← This guide
├── RAG_TestCaseGenerator.json     ← Langflow workflow (import this file)
├── sample/
│   └── sample-prd.txt             ← Sample PRD for testing
└── Screenshots/                   ← Add your Langflow screenshots here (optional)
```

The workflow logic lives inside the Langflow JSON. The `index.html` page is a static demo site for GitHub and Vercel visitors.

---

## Who is this for?

- **QA engineers** who want draft test cases from a PRD quickly
- **Beginners** learning RAG with local LLMs
- **Teams** that cannot send documents to cloud AI APIs

---

## Learn more

- [Langflow documentation](https://docs.langflow.org/)
- [Ollama model library](https://ollama.com/library)
- [Chroma vector database](https://www.trychroma.com/)

---

## Deploy to Vercel (optional)

If you fork this repo, you can host the same landing page on Vercel:

1. Push the repo to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Leave framework preset as **Other** (static site — no build command needed).
4. Deploy. Vercel will serve `index.html` automatically.

## License

No license file is included in this repository. Add one if you plan to share or distribute this project.
