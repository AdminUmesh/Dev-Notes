# Build a LangChain RAG API with Python, FastAPI, Ollama, and Qdrant

A beginner-friendly, step-by-step guide with explanations of **what each
component does and why it is needed**.

## 1. What are we building?

RAG means Retrieval-Augmented Generation. It lets an LLM answer using
information retrieved from your own documents.

The pipeline has two parts:

**Ingestion** 1. Load a document. 2. Split it into smaller chunks. 3.
Convert each chunk into an embedding (a numerical vector). 4. Store the
vectors, text, and metadata in Qdrant.

**Question answering** 1. Receive a user's question. 2. Retrieve
relevant chunks from Qdrant. 3. Put those chunks into a prompt with the
question. 4. Ask the LLM to generate an answer. 5. Return the answer
through FastAPI.

``` text
INGESTION
products.txt -> Document Loader -> Text Splitter
             -> Embedding Model -> Qdrant

QUESTION / ANSWER
User Question -> FastAPI -> Retriever -> Qdrant
              -> Relevant Chunks -> Prompt + Question
              -> Ollama Chat Model -> Answer -> Client
```

**Why RAG?** The LLM does not automatically know your private company
documents. RAG retrieves relevant information at question time and
supplies it to the model as context.

## 2. Tools and models

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  Python                              Application language

  LangChain                           Connects the document, retrieval,
                                      prompt, and model steps

  FastAPI                             Exposes HTTP endpoints

  Uvicorn                             Runs the FastAPI application

  Ollama                              Runs local AI models

  Qdrant                              Stores and searches vectors
  -----------------------------------------------------------------------

Models used in this project:

``` text
qwen3:1.7b
nomic-embed-text:latest
```

-   `qwen3:1.7b` generates natural-language answers.
-   `nomic-embed-text:latest` converts text into vectors.
-   This embedding model produces 768-dimensional vectors.

Check models:

``` powershell
ollama list
```

Install them if needed:

``` powershell
ollama pull qwen3:1.7b
ollama pull nomic-embed-text:latest
```

Ollama normally runs as a background service. If it is not running,
start it:

``` powershell
ollama serve
```

Qdrant must be running at `http://localhost:6333`. Start it using the
method used when it was installed (for example, Docker, a Windows
service, or a standalone executable). Check it with:

``` powershell
curl.exe http://localhost:6333/
```

**Important:** FastAPI does not automatically start Ollama or Qdrant.
These are separate services and must be available when the application
uses them.

## 3. Create the Python project

Open PowerShell:

``` powershell
mkdir C:\PythonProjects\LangChainRAG
cd C:\PythonProjects\LangChainRAG
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, activate from Command Prompt instead:

``` cmd
.venv\Scripts\activate.bat
```

You should see `(.venv)` in the terminal prompt.

**Why a virtual environment?** It isolates this project's dependencies
from other Python projects.

## 4. Install packages

With `.venv` activated:

``` powershell
python -m pip install --upgrade pip
pip install langchain langchain-core langchain-community langchain-text-splitters
pip install langchain-ollama langchain-qdrant qdrant-client
pip install fastapi uvicorn pypdf python-multipart
```

  Package                      Reason
  ---------------------------- --------------------------------------------------
  `langchain`                  Main LangChain framework
  `langchain-core`             Prompts, runnable interfaces, and output parsers
  `langchain-community`        Community integrations such as `TextLoader`
  `langchain-text-splitters`   Splits documents into chunks
  `langchain-ollama`           Connects LangChain to Ollama
  `langchain-qdrant`           Connects LangChain to Qdrant
  `qdrant-client`              Qdrant Python client
  `fastapi`                    API framework
  `uvicorn`                    ASGI server used to run FastAPI
  `pypdf`                      PDF loading in a future extension
  `python-multipart`           Multipart file uploads in a future extension

## 5. Create the folder structure

``` text
LangChainRAG/
├── .venv/
├── app/
│   ├── models/
│   │   └── request_models.py
│   ├── routers/
│   │   ├── chat_router.py
│   │   └── document_router.py
│   └── services/
│       ├── document_loader.py
│       ├── text_splitter.py
│       ├── embedding_service.py
│       ├── qdrant_service.py
│       ├── retriever_service.py
│       ├── llm_service.py
│       └── rag_service.py
├── documents/
│   └── products.txt
├── main.py
└── requirements.txt
```

Create folders:

``` powershell
mkdir app
mkdir app\models
mkdir app\routers
mkdir app\services
mkdir documents
```

You can add an empty `__init__.py` inside `app`, `models`, `routers`,
and `services` to make the package structure explicit.

**Why this structure?** - `models`: request/response data models. -
`routers`: API routes. - `services`: application logic and
integrations. - `documents`: source documents. - `main.py`: creates the
FastAPI application and registers routes.

This is conceptually similar to separating controllers, DTOs, and
services in ASP.NET Core.

## 6. Add a sample document

Create `documents/products.txt`:

``` text
Product Name: Concrete Core Drill

Description:
Concrete Core Drill is used for drilling accurate holes
in concrete walls, floors and other hard surfaces.

Applications:
1. Construction work.
2. Plumbing installation.
3. Electrical installation.

Product Name: Water Pump

Description:
Water Pump is used to move water from one location
to another.
```

**Why begin with TXT?** It keeps the first exercise simple. PDF, Word,
and other loaders can be added after the basic pipeline works.

## 7. Create the FastAPI application

Create `main.py`:

``` python
from fastapi import FastAPI

app = FastAPI(
    title="LangChain RAG API",
    description="My first RAG application using Python and LangChain",
    version="1.0.0"
)


@app.get("/")
def welcome():
    return {
        "success": True,
        "message": "Welcome to LangChain RAG API"
    }
```

Run it:

``` powershell
uvicorn main:app --reload
```

Open: - API root: http://127.0.0.1:8000/ - Swagger:
http://127.0.0.1:8000/docs

**Why FastAPI?** It exposes Python functions as HTTP endpoints and
automatically creates interactive Swagger documentation.

# Part A --- Build the RAG pipeline

## 8. Step 1: Document Loader

Create `app/services/document_loader.py`:

``` python
from langchain_community.document_loaders import TextLoader


def load_text_file(file_path):
    loader = TextLoader(
        file_path,
        encoding="utf-8"
    )

    documents = loader.load()
    return documents
```

Create `test_loader.py` in the project root:

``` python
from app.services.document_loader import load_text_file

documents = load_text_file("documents/products.txt")

print("Total documents:", len(documents))

for document in documents:
    print("\nContent:")
    print(document.page_content)
    print("\nMetadata:")
    print(document.metadata)
```

Run:

``` powershell
python test_loader.py
```

A LangChain `Document` typically contains: - `page_content`: the text. -
`metadata`: information such as the source file path.

**Why a loader?** Different sources (TXT, PDF, web pages) can be
converted into a common Document format that later pipeline steps can
process.

## 9. Step 2: Text Splitter (Chunking)

Create `app/services/text_splitter.py`:

``` python
from langchain_text_splitters import RecursiveCharacterTextSplitter


def split_documents(documents):
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=300,
        chunk_overlap=50
    )

    chunks = splitter.split_documents(documents)
    return chunks
```

Create `test_splitter.py`:

``` python
from app.services.document_loader import load_text_file
from app.services.text_splitter import split_documents

documents = load_text_file("documents/products.txt")
chunks = split_documents(documents)

print("Total chunks:", len(chunks))

for index, chunk in enumerate(chunks):
    print(f"\nChunk {index + 1}")
    print(chunk.page_content)
    print("Metadata:", chunk.metadata)
    print("Characters:", len(chunk.page_content))
```

Run:

``` powershell
python test_splitter.py
```

**What is chunking?** It divides a large document into smaller passages.
Smaller passages can make retrieval more focused.

-   `chunk_size=300`: target chunk length of approximately 300
    characters for this splitter.
-   `chunk_overlap=50`: neighboring chunks can share approximately 50
    characters.

Overlap helps preserve context when a sentence or related information
crosses a chunk boundary.

**Why chunk?** Embedding and retrieving smaller meaningful passages
often works better than treating a very large document as one unit.
These values are starting points; tune them for your documents and
model.

## 10. Step 3: Embeddings

Create `app/services/embedding_service.py`:

``` python
from langchain_ollama import OllamaEmbeddings


def get_embedding_model():
    embeddings = OllamaEmbeddings(
        model="nomic-embed-text:latest",
        base_url="http://localhost:11434"
    )

    return embeddings
```

Create `test_embeddings.py`:

``` python
from app.services.embedding_service import get_embedding_model

embeddings = get_embedding_model()

text = "Concrete Core Drill is used for drilling holes."
vector = embeddings.embed_query(text)

print("Vector:")
print(vector)

print("\nVector dimensions:")
print(len(vector))
```

Run:

``` powershell
python test_embeddings.py
```

Expected vector dimension:

``` text
768
```

**What is an embedding?** It is a numerical representation of text.
Texts with similar meanings tend to have vectors that are close in the
embedding space.

**Why embeddings?** They let the vector database compare the meaning of
a question with the meaning of document chunks, rather than depending
only on exact keyword matches.

Use a compatible embedding model and vector dimension for both ingestion
and search.

## 11. Step 4: Store documents in Qdrant

Create `app/services/qdrant_service.py`:

``` python
from langchain_qdrant import QdrantVectorStore
from app.services.embedding_service import get_embedding_model

COLLECTION_NAME = "rag_langchain_documents"
QDRANT_URL = "http://localhost:6333"


def store_documents(chunks):
    embeddings = get_embedding_model()

    vector_store = QdrantVectorStore.from_documents(
        documents=chunks,
        embedding=embeddings,
        url=QDRANT_URL,
        collection_name=COLLECTION_NAME
    )

    return vector_store


def search_documents(question, limit=3):
    embeddings = get_embedding_model()

    vector_store = QdrantVectorStore.from_existing_collection(
        embedding=embeddings,
        url=QDRANT_URL,
        collection_name=COLLECTION_NAME
    )

    results = vector_store.similarity_search(
        query=question,
        k=limit
    )

    return results
```

The collection name is `rag_langchain_documents`, keeping this exercise
separate from another collection named `rag_documents`.

**What is a vector database?** It stores vectors and associated payload
data (such as source text and metadata) and supports similarity search.

**Why Qdrant?** The application needs to persist document vectors and
find relevant chunks when a user asks a question.

**Important:** `QdrantVectorStore.from_documents()` inserts points.
Re-running ingestion can create duplicate points. For this first
exercise, ingest the sample file once. Production ingestion should use
stable IDs/upsert logic and define document update and delete behavior.

## 12. Step 5: Test Qdrant ingestion and search

Create `test_qdrant.py`:

``` python
from app.services.document_loader import load_text_file
from app.services.text_splitter import split_documents
from app.services.qdrant_service import store_documents, search_documents

documents = load_text_file("documents/products.txt")
print("Documents loaded:", len(documents))

chunks = split_documents(documents)
print("Total chunks:", len(chunks))

store_documents(chunks)
print("Documents stored successfully!")

question = "Which product is used for drilling holes?"
results = search_documents(question, limit=3)

print("\n--- SEARCH RESULTS ---")

for index, result in enumerate(results):
    print(f"\nResult {index + 1}")
    print("Content:")
    print(result.page_content)
    print("Metadata:")
    print(result.metadata)
```

Run this once for initial ingestion:

``` powershell
python test_qdrant.py
```

It loads, splits, embeds, and stores the document, then searches for
relevant chunks. For a later search-only test, call `search_documents()`
without calling `store_documents()` again.

## 13. Step 6: Retriever

Create `app/services/retriever_service.py`:

``` python
from langchain_qdrant import QdrantVectorStore
from app.services.embedding_service import get_embedding_model

COLLECTION_NAME = "rag_langchain_documents"
QDRANT_URL = "http://localhost:6333"


def get_retriever():
    embeddings = get_embedding_model()

    vector_store = QdrantVectorStore.from_existing_collection(
        embedding=embeddings,
        url=QDRANT_URL,
        collection_name=COLLECTION_NAME
    )

    retriever = vector_store.as_retriever(
        search_kwargs={"k": 3}
    )

    return retriever
```

Create `test_retriever.py`:

``` python
from app.services.retriever_service import get_retriever

retriever = get_retriever()
question = "Which product is used for drilling holes?"
results = retriever.invoke(question)

print("Question:", question)
print("\n--- RETRIEVED DOCUMENTS ---")

for index, doc in enumerate(results):
    print(f"\nResult {index + 1}")
    print("Content:")
    print(doc.page_content)
    print("Metadata:")
    print(doc.metadata)
```

Run:

``` powershell
python test_retriever.py
```

**What is a retriever?** It accepts a query and returns relevant
documents. `k=3` asks for up to three results.

**Why use one?** It provides a consistent retrieval interface. You can
later change retrieval strategies without rewriting the whole chat
service.

## 14. Step 7: Connect the chat LLM with Ollama

Create `app/services/llm_service.py`:

``` python
from langchain_ollama import ChatOllama


def get_llm():
    llm = ChatOllama(
        model="qwen3:1.7b",
        base_url="http://localhost:11434",
        temperature=0
    )

    return llm
```

The embedding model finds relevant chunks. The chat model generates a
natural-language response from those chunks and the question.

`temperature=0` encourages more consistent output, but it does not
guarantee factual accuracy.

## 15. Step 8: Create the RAG service

Create `app/services/rag_service.py`:

``` python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

from app.services.llm_service import get_llm
from app.services.retriever_service import get_retriever


def ask_question(question: str):
    retriever = get_retriever()
    documents = retriever.invoke(question)

    context = "\n\n".join(
        document.page_content
        for document in documents
    )

    prompt = ChatPromptTemplate.from_template("""
    You are a helpful company assistant.

    Answer the question using only the provided context.

    If the answer is not available in the context,
    say: I don't have enough information in the documents.

    Context:
    {context}

    Question:
    {question}

    Answer:
    """)

    llm = get_llm()
    rag_chain = prompt | llm | StrOutputParser()

    answer = rag_chain.invoke({
        "context": context,
        "question": question
    })

    return answer
```

Create `test_rag.py`:

``` python
from app.services.rag_service import ask_question

question = "What is a Concrete Core Drill used for?"
answer = ask_question(question)

print("\nQuestion:")
print(question)

print("\nRAG Answer:")
print(answer)
```

Run:

``` powershell
python test_rag.py
```

Also try a question whose answer is not in the document, such as:

``` python
question = "What is the price of the Concrete Core Drill?"
```

The prompt asks the model to say when the documents do not contain
enough information.

**Important:** Prompt instructions alone cannot guarantee that a model
will never hallucinate. Production systems should handle empty or
irrelevant retrieval results, evaluate retrieval relevance (for example,
with similarity scores and a calibrated threshold), and test whether
answers are supported by the retrieved context.

### Understand the chain

``` python
rag_chain = prompt | llm | StrOutputParser()
```

The prompt formats the context and question, the LLM generates a
response, and the output parser returns a string.

# Part B --- Expose RAG through FastAPI

## 16. Step 9: Create request models

Create `app/models/request_models.py`:

``` python
from pydantic import BaseModel


class AskRequest(BaseModel):
    question: str


class IngestRequest(BaseModel):
    file_path: str
```

**Why request models?** They describe and validate incoming JSON. This
is similar to request DTOs in ASP.NET Core.

## 17. Step 10: Create the chat router

Create `app/routers/chat_router.py`:

``` python
from fastapi import APIRouter, HTTPException

from app.models.request_models import AskRequest
from app.services.rag_service import ask_question

router = APIRouter(
    prefix="/api/chat",
    tags=["Chat"]
)


@router.post("/ask")
def ask(request: AskRequest):
    try:
        answer = ask_question(request.question)

        return {
            "success": True,
            "question": request.question,
            "answer": answer
        }

    except Exception as ex:
        raise HTTPException(
            status_code=500,
            detail=str(ex)
        )
```

This creates `POST /api/chat/ask`.

**Why a router?** It groups related endpoints and keeps API routing
separate from the RAG service logic.

## 18. Step 11: Create the document router

Create `app/routers/document_router.py`:

``` python
from fastapi import APIRouter, HTTPException

from app.models.request_models import IngestRequest
from app.services.document_loader import load_text_file
from app.services.text_splitter import split_documents
from app.services.qdrant_service import store_documents

router = APIRouter(
    prefix="/api/documents",
    tags=["Documents"]
)


@router.post("/ingest")
def ingest_document(request: IngestRequest):
    try:
        documents = load_text_file(request.file_path)
        chunks = split_documents(documents)

        store_documents(chunks)

        return {
            "success": True,
            "message": "Document ingested successfully",
            "total_documents": len(documents),
            "total_chunks": len(chunks)
        }

    except Exception as ex:
        raise HTTPException(
            status_code=500,
            detail=str(ex)
        )
```

This creates `POST /api/documents/ingest`.

**Development-only limitation:** This endpoint accepts a server-side
local file path, not a file uploaded by an API client. Do not expose
arbitrary file paths to untrusted clients. A production version should
accept an uploaded file, validate its type and size, store it safely,
and control which files can be ingested. Add authentication and
authorization before allowing document ingestion.

## 19. Step 12: Update main.py

Replace `main.py` with:

``` python
from fastapi import FastAPI

from app.routers.chat_router import router as chat_router
from app.routers.document_router import router as document_router

app = FastAPI(
    title="LangChain RAG API",
    description="RAG API using Python, LangChain, Ollama and Qdrant",
    version="1.0.0"
)

app.include_router(chat_router)
app.include_router(document_router)


@app.get("/")
def welcome():
    return {
        "success": True,
        "message": "Welcome to LangChain RAG API"
    }
```

**Why `include_router()`?** It registers the routes from the separate
router modules with the main FastAPI application.

## 20. Step 13: Run and test the API

Make sure Ollama and Qdrant are running. From the project root, with
`.venv` activated:

``` powershell
uvicorn main:app --reload
```

Open Swagger:

http://127.0.0.1:8000/docs

### Test chat

Select `POST /api/chat/ask` and send:

``` json
{
  "question": "What is a Concrete Core Drill used for?"
}
```

Example response shape:

``` json
{
  "success": true,
  "question": "What is a Concrete Core Drill used for?",
  "answer": "Concrete Core Drill is used for drilling accurate holes in concrete walls, floors and other hard surfaces."
}
```

The exact wording can vary.

### Test ingestion

Select `POST /api/documents/ingest` and send:

``` json
{
  "file_path": "documents/products.txt"
}
```

Example response shape:

``` json
{
  "success": true,
  "message": "Document ingested successfully",
  "total_documents": 1,
  "total_chunks": 2
}
```

The number of chunks depends on the document and splitter settings.
Avoid repeatedly ingesting the same file until deduplication is
implemented.

# 21. Python and .NET concept comparison

  Python / LangChain / FastAPI   Similar .NET concept
  ------------------------------ -----------------------------------------------------
  FastAPI                        ASP.NET Core Web API
  APIRouter                      Controller / route grouping
  Pydantic model                 Request DTO
  Service module                 Service class
  Dependency injection           Dependency Injection container
  `main.py`                      Application startup / `Program.cs` responsibilities
  Uvicorn                        Web application server / hosting process
  LangChain Document             Document model containing content and metadata
  Retriever                      Retrieval component
  Qdrant                         Vector database
  Ollama                         Local model runtime

These are conceptual comparisons, not exact one-to-one equivalents.

# 22. Common errors and troubleshooting

### `WinError 10061` / connection refused on port 6333

Likely cause: Qdrant is not running or is listening on another
address/port.

``` powershell
curl.exe http://localhost:6333/
```

Start Qdrant using the installation method configured on your machine.

### Ollama connection refused on port 11434

Likely cause: Ollama is not running.

``` powershell
ollama list
ollama serve
```

If Ollama already runs as a background service, you may not need to
start another instance.

### Model not found

Check:

``` powershell
ollama list
```

Pull the required model:

``` powershell
ollama pull qwen3:1.7b
ollama pull nomic-embed-text:latest
```

Ensure the model names in the Python files match the installed names.

### Collection does not exist

Run the ingestion process successfully before retrieval. Ensure
ingestion and retrieval use the same collection name:

``` python
COLLECTION_NAME = "rag_langchain_documents"
```

### Python cannot import `app.services...`

Check that: - The terminal's current directory is the project root. -
The correct `.venv` is active. - Folder and file names match the
imports. - `__init__.py` files are present if needed for your package
layout.

Run commands from:

``` text
C:\PythonProjects\LangChainRAG
```

### Duplicate search results

The example's `from_documents()` call can insert duplicate points when
run repeatedly. Add stable IDs, upsert behavior, and document-level
update/delete handling before production use.

# 23. Production improvements

This is a learning project, not a production-ready multi-customer
document platform.

Recommended next improvements:

1.  **Real file upload:** use FastAPI `UploadFile`, validate file type
    and size, and store files safely.
2.  **Deduplication:** calculate a document hash or create stable chunk
    IDs.
3.  **Document lifecycle:** support updating and deleting a document and
    its chunks.
4.  **Metadata:** store document ID, filename, tenant/customer ID, page
    number, and other useful fields.
5.  **Tenant isolation:** enforce filters so one customer cannot
    retrieve another customer's documents.
6.  **Retrieval quality:** evaluate chunk size, overlap, result count
    (`k`), similarity thresholds, metadata filters, and reranking.
7.  **Grounding:** handle empty/irrelevant retrieval and test that
    answers are supported by context.
8.  **Security:** authenticate users, authorize ingestion, validate
    inputs, and avoid exposing local file paths.
9.  **Error handling:** log exceptions safely and return consistent API
    errors without exposing internal details.
10. **Configuration:** move model names, URLs, and collection names into
    environment-based settings.
11. **Observability:** log ingestion, retrieval, latency, model errors,
    and request correlation IDs.
12. **Testing:** add unit tests and integration tests for Qdrant and
    Ollama.

For a 1000+ customer application, tenant isolation, authorization,
document ownership, and retrieval filtering are essential.

# 24. Final architecture

``` text
                         INGESTION
                            |
                            v
                      Source Document
                            |
                            v
                     Document Loader
                            |
                            v
                      Text Splitter
                            |
                            v
                        Embeddings
                            |
                            v
                          Qdrant
                            |
                            |
                            v
                         QUESTION
                            |
                            v
                       FastAPI API
                            |
                            v
                        Retriever
                            |
                            v
                    Relevant Text Chunks
                            |
                            v
                    Prompt + Question
                            |
                            v
                       Ollama LLM
                            |
                            v
                     Generated Answer
                            |
                            v
                          Client
```

# 25. Learning checklist

-   [ ] Install Python and create a virtual environment.
-   [ ] Install LangChain, FastAPI, Ollama integration, and Qdrant
    packages.
-   [ ] Install/run Ollama and download the chat and embedding models.
-   [ ] Start Qdrant and verify its endpoint.
-   [ ] Create the FastAPI project structure.
-   [ ] Load a text document with `TextLoader`.
-   [ ] Split it with `RecursiveCharacterTextSplitter`.
-   [ ] Generate embeddings with `OllamaEmbeddings`.
-   [ ] Store chunks in Qdrant.
-   [ ] Retrieve relevant chunks with a retriever.
-   [ ] Generate an answer with `ChatOllama`.
-   [ ] Combine prompt, LLM, and output parser into a RAG chain.
-   [ ] Expose `/api/chat/ask` through FastAPI.
-   [ ] Expose `/api/documents/ingest` through FastAPI.
-   [ ] Test both endpoints in Swagger.
-   [ ] Add upload validation, deduplication, tenant isolation, and
    security before production.

## Key takeaway

A RAG application is a pipeline:

**Documents → Chunks → Embeddings → Vector Database → Retrieval →
Context + Prompt → LLM → Answer**

LangChain connects the steps. FastAPI exposes the pipeline to other
applications. Ollama runs the local models, and Qdrant stores and
searches the vectors.
