# 🔍 README 5: RAG — Retrieval Augmented Generation

---

## 🗺️ RAG Learning Roadmap (Flowchart)

```
START
  │
  ▼
[Understand LLMs]
  ├── What is a Language Model?
  └── ChatGPT, Claude, Gemini basics
  │
  ▼
[The Problem RAG Solves]
  └── LLMs have outdated/no private data
  │
  ▼
[RAG Components]
  ├── Document Loader
  ├── Text Chunker
  ├── Embedding Model
  ├── Vector Database
  └── LLM + Prompt
  │
  ▼
[RAG Pipeline]
  Documents → Chunk → Embed → Store
      ↓
  Query → Embed → Search → Retrieve → LLM → Answer
  │
  ▼
[Tools & Frameworks]
  ├── LangChain
  ├── LlamaIndex
  └── ChromaDB / FAISS / Pinecone
  │
  ▼
[Advanced RAG]
  ├── Re-ranking
  ├── Hybrid Search
  └── Agentic RAG
END
```

---

## 📚 Stage 1: What is RAG? (Week 1)

### The Problem
```
User: "What is our company policy on leaves?"
ChatGPT: "I don't have access to your company documents."

Solution: RAG = Give the LLM access to YOUR documents
```

### RAG vs Fine-Tuning
| Aspect | RAG | Fine-Tuning |
|--------|-----|-------------|
| Cost | Low | High |
| Speed | Fast | Slow |
| Data Update | Real-time | Retrain needed |
| Use Case | Q&A on docs | Domain style |

---

## 📚 Stage 2: RAG Architecture (Week 2)

### Full Pipeline Diagram
```
INGESTION (One-time setup):
┌──────────────┐
│  Your Docs   │  ← PDF, Word, CSV, Web
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Chunker    │  ← Split into 500-word pieces
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Embedding   │  ← Convert text → numbers (vectors)
│   Model      │     e.g. [0.23, -0.45, 0.78, ...]
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Vector DB   │  ← Store all vectors
│ (ChromaDB)   │     for fast similarity search
└──────────────┘

QUERY (Every user question):
User Question → Embed Question → Search Vector DB
    → Get Top 3 Relevant Chunks → Send to LLM with Context
    → LLM generates Answer based only on your docs
```

---

## 📚 Stage 3: Build RAG from Scratch (Week 3)

### Install Required Libraries
```bash
pip install langchain chromadb openai pypdf sentence-transformers
```

### Step-by-Step RAG Code

#### Step 1: Load Documents
```python
from langchain.document_loaders import PyPDFLoader

loader = PyPDFLoader("company_policy.pdf")
documents = loader.load()
print(f"Loaded {len(documents)} pages")
```

#### Step 2: Chunk Documents
```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,     # 500 characters per chunk
    chunk_overlap=50    # 50 char overlap for context
)
chunks = splitter.split_documents(documents)
print(f"Created {len(chunks)} chunks")
```

#### Step 3: Create Embeddings + Store
```python
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.vectorstores import Chroma

# Free embedding model (no API key needed)
embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")

# Store in ChromaDB
vectordb = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./my_vectordb"
)
print("Vector DB created!")
```

#### Step 4: Query and Get Answer
```python
from langchain.llms import OpenAI
from langchain.chains import RetrievalQA

# Setup retriever
retriever = vectordb.as_retriever(search_kwargs={"k": 3})  # Top 3 chunks

# QA Chain
qa_chain = RetrievalQA.from_chain_type(
    llm=OpenAI(temperature=0),
    chain_type="stuff",
    retriever=retriever
)

# Ask a question
question = "How many leaves does an employee get per year?"
answer = qa_chain.run(question)
print("Answer:", answer)
```

---

## 📚 Stage 4: Vector Databases (Week 4)

### Comparison
| Vector DB | Type | Best For |
|-----------|------|----------|
| ChromaDB | Local / Free | Prototyping |
| FAISS | Local / Free | Fast search |
| Pinecone | Cloud / Paid | Production |
| Weaviate | Cloud / Free tier | Enterprise |
| Qdrant | Both | Advanced use |

### FAISS Example
```python
from langchain.vectorstores import FAISS

vectordb = FAISS.from_documents(chunks, embeddings)
vectordb.save_local("faiss_index")

# Load later
loaded_db = FAISS.load_local("faiss_index", embeddings)
```

---

## 📚 Stage 5: Advanced RAG Techniques (Week 5)

### Techniques Diagram
```
Basic RAG
    │
    ├──► Hybrid Search (keyword + semantic)
    ├──► Re-ranking (reorder retrieved docs by relevance)
    ├──► Parent-Child Chunking (retrieve child, use parent for context)
    ├──► HyDE (Hypothetical Document Embeddings)
    └──► Agentic RAG (AI decides which tool to use)
```

### Re-ranking with Cohere
```python
from langchain.retrievers import ContextualCompressionRetriever
from langchain.retrievers.document_compressors import CohereRerank

compressor = CohereRerank()
compression_retriever = ContextualCompressionRetriever(
    base_compressor=compressor,
    base_retriever=retriever
)
```

---

## 🛠️ Projects to Build

1. **PDF Q&A Bot** — Chat with your PDF
2. **Company Policy Assistant** — Internal HR bot
3. **Study Notes Assistant** — Q&A on textbooks
4. **Legal Document Analyzer** — Extract clauses
5. **Customer Support Bot** — FAQ automation

---

## 📖 Free Resources

- LangChain: https://python.langchain.com/docs/
- LlamaIndex: https://docs.llamaindex.ai
- HuggingFace: https://huggingface.co/models

---

## ✅ Checklist

- [ ] Understand Embeddings concept
- [ ] Set up ChromaDB locally
- [ ] Build PDF Q&A bot
- [ ] Use free HuggingFace embeddings
- [ ] Implement hybrid search
- [ ] Build full RAG app with Streamlit UI
