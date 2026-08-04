<div align="center">

# 🚀 RAG Pipeline
### Retrieval-Augmented Generation using LangChain, FAISS & Groq

*A lightweight, fast, and modular RAG pipeline for intelligent document question answering.*


</div>

---

# 📖 Overview

This project is a **lightweight Retrieval-Augmented Generation (RAG) pipeline** built using **LangChain**, **FAISS**, **Sentence Transformers**, and **Groq LLMs**.

It enables users to:

- 📄 Load documents
- ✂️ Split them into semantic chunks
- 🧠 Generate embeddings locally
- ⚡ Store embeddings in a FAISS vector database
- 🔍 Retrieve the most relevant document chunks
- 🤖 Generate accurate answers using Groq LLMs

The entire indexing process runs locally while leveraging Groq's high-speed inference for response generation.

---

# ✨ Features

- 📄 PDF document loading
- ✂️ Intelligent text chunking
- 🧠 Local embeddings using Sentence Transformers
- ⚡ FAISS vector search
- 💾 Persistent vector storage
- 🔍 Semantic similarity search
- 🤖 Groq LLM integration
- 🏗️ Modular architecture
- 🚀 Fast retrieval pipeline
- 🔄 Reload saved vector databases without re-indexing

---

# 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| 🐍 Python | Programming Language |
| 🔗 LangChain | RAG Framework |
| 🧠 Sentence Transformers | Text Embeddings |
| ⚡ FAISS | Vector Database |
| 🤖 Groq | Large Language Model |
| 📚 PyPDF | PDF Loader |
| 🔐 python-dotenv | Environment Variables |

---

# 📂 Project Structure

```text
RAG-Pipeline/
│
├── .venv/                     # Virtual Environment
│
├── data/
│   ├── pdf/                   # PDF documents
│   └── vector_store/          # Additional storage
│
├── faiss_store/
│   ├── faiss.index            # FAISS Index
│   └── metadata.pkl           # Metadata
│
├── src/
│   ├── __init__.py
│   ├── data_loader.py         # Document Loader
│   ├── embedding.py           # Embedding Generation
│   ├── search.py              # Semantic Search
│   └── vectorstore.py         # FAISS Operations
│
├── .env
├── .gitignore
├── .python-version
├── app.py                     # Chat Application
├── main.py                    # Build Vector Store
├── pyproject.toml
├── requirements.txt
├── uv.lock
└── README.md
```

---

# 🏗️ Architecture

```text
                 📄 PDF Documents
                        │
                        ▼
              📥 Document Loader
             (data_loader.py)
                        │
                        ▼
              ✂️ Text Chunking
                        │
                        ▼
         🧠 Sentence Transformer
       (all-MiniLM-L6-v2 Embeddings)
                        │
                        ▼
            ⚡ FAISS Vector Store
                        │
                        ▼
           🔍 Similarity Search
               (search.py)
                        │
                        ▼
       📑 Relevant Context Retrieved
                        │
                        ▼
            🤖 Groq LLM (LangChain)
                        │
                        ▼
            💬 Intelligent Response
```

---

# 🚀 Getting Started

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/harshporwal01/RAG-Pipeline.git

cd RAG-Pipeline
```

---

## 2️⃣ Create a Virtual Environment

### Windows

```bash
python -m venv .venv

.venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv .venv

source .venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

or

```bash
uv sync
```

---

## 4️⃣ Configure Environment Variables

Create a **.env** file in the project root.

```env
GROQ_API_KEY=your_groq_api_key
```

---

# 📄 Add Your Documents

Place your PDF files inside

```text
data/pdf/
```

Example

```text
data/
└── pdf/
    ├── report.pdf
    ├── handbook.pdf
    └── notes.pdf
```

---

# ▶️ Build the Vector Database

Run

```bash
python main.py
```

This will

- 📄 Read all PDFs
- ✂️ Split into chunks
- 🧠 Generate embeddings
- ⚡ Build the FAISS index
- 💾 Save the vector database

Generated files

```text
faiss_store/

├── faiss.index
└── metadata.pkl
```

---

# 💬 Run the Chat Application

```bash
python app.py
```

Example

```
Question:
What is Retrieval-Augmented Generation?

Answer:
Retrieval-Augmented Generation (RAG) combines semantic retrieval with
Large Language Models to answer questions using relevant document context.
```

---

# 🔄 Workflow

```text
📄 Load PDFs
      │
      ▼
✂️ Split into Chunks
      │
      ▼
🧠 Generate Embeddings
      │
      ▼
⚡ Build FAISS Index
      │
      ▼
💾 Save Index
      │
      ▼
❓ User Query
      │
      ▼
🔍 Retrieve Similar Chunks
      │
      ▼
🤖 Groq LLM
      │
      ▼
💬 Final Answer
```

---

# 📦 Dependencies

- LangChain
- Sentence Transformers
- FAISS
- Groq
- PyPDF
- NumPy
- python-dotenv

Install manually

```bash
pip install -r requirements.txt
```

---

# 📈 Future Improvements

- 🌐 Streamlit Web Interface
- 💬 Multi-turn Chat Memory
- 📚 Multiple File Format Support
- 🖼️ OCR for Scanned PDFs
- 🔎 Hybrid Search (BM25 + Vector Search)
- 🐳 Docker Support
- ⚡ FastAPI REST API
- 📖 Source Citation
- ☁️ Cloud Deployment

---

# 🤝 Contributing

Contributions are always welcome!

1. Fork this repository
2. Create your feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push your branch

```bash
git push origin feature-name
```

5. Open a Pull Request 🚀

---

# 📜 License

This project is licensed under the **MIT License**.

---

# 🙏 Acknowledgements

- 🔗 LangChain
- ⚡ FAISS
- 🤗 Hugging Face
- 🧠 Sentence Transformers
- 🚀 Groq

---

<div align="center">

### ⭐ If you found this project useful, please consider giving it a Star!

**Happy Coding! 🚀**

</div>