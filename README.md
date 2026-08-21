# Event-Driven PDF RAG Chatbot

An intelligent document assistant built using **Retrieval-Augmented Generation (RAG)**, **Google Gemini**, **Qdrant Vector Database**, and **Inngest** for reliable, asynchronous workflow orchestration.

---
<img width="1914" height="1136" alt="Screenshot 2026-08-20 231836" src="https://github.com/user-attachments/assets/d587eb0f-75f9-4737-ab2c-373f83b336e8" />

---

## 📌 Features

- **Document Ingestion & Chunking:** Parses uploaded PDFs and splits text into overlapping chunks using LlamaIndex.
- **Semantic Vector Storage:** Vectorizes text using Google GenAI embeddings (`gemini-embedding-001`) and indexes vectors in Qdrant.
- **Asynchronous Event-Driven Architecture:** Uses Inngest to decouple ingestion and retrieval workflows from the web server, preventing timeouts.
- **Context-Grounded Q&A:** Generates factual, hallucination-resistant answers with `gemini-2.5-flash` using retrieved context.
- **Interactive UI:** Built with Streamlit for file uploads and querying.

---

## 🛠️ Tech Stack

- **Frontend:** Streamlit
- **Backend / API:** FastAPI, Uvicorn
- **Orchestration:** Inngest
- **Vector Database:** Qdrant
- **LLM & Embeddings:** Google GenAI SDK (`gemini-2.5-flash`, `gemini-embedding-001`)
- **Document Processing:** LlamaIndex, Pydantic
- **Package Manager:** `uv`

---

## 🏗️ Architecture

```text
User Upload (PDF) / Query
         │
         ▼
Streamlit Frontend ──► Inngest Event Broker ──► FastAPI Backend Worker
                                                        │
                      ┌─────────────────────────────────┴─────────────────┐
                      ▼                                                   ▼
         Document Ingestion Flow                             Query & Generation Flow
  [PDFReader -> SentenceSplitter]                       [Embed Query -> Qdrant Search]
              │                                                   │
              ▼                                                   ▼
     [Gemini Embeddings]                                [Context + Gemini Flash]
              │                                                   │
              ▼                                                   ▼
     [Qdrant Vector DB]                                      Grounded Answer


