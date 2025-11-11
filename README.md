# 🤖 Advanced Streamlit RAG System

A lightweight and flexible **Retrieval-Augmented Generation (RAG)** system built with **Streamlit**, **ChromaDB**, and **OpenAI/Ollama**. This app allows users to upload PDFs, embed their contents, and query them using large language models (LLMs) like GPT-4 or LLaMA3.

---

## 🧠 Key Features

* 📂 Upload and process PDF documents
* 🧩 Chunk text with customizable overlap and size
* 🔍 Store and retrieve embeddings using **ChromaDB**
* 🤝 Choose between **OpenAI** and **Ollama** for LLM inference
* 🧠 Select different embedding models: OpenAI, Chroma Default, or Nomic Embed
* 💬 Query documents and get context-aware answers with cited sources
* ⚙️ Persistent local database for knowledge retention

---

## 🏗️ Architecture Overview

```
PDF Upload → PDF Processor → Text Chunks → Embedding Model → ChromaDB → LLM Response
```

* **Frontend:** Streamlit UI for uploading files and asking questions.
* **Backend:** Python classes handling model selection, PDF chunking, RAG pipeline, and database management.
* **Storage:** Local persistent ChromaDB collection storing document embeddings.

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/streamlit-rag-app.git
cd streamlit-rag-app
```

### 2. Create a Virtual Environment

```bash
python -m venv rag_env
source rag_env/bin/activate  # or rag_env\Scripts\activate (Windows)
```

### 3. Install Dependencies

```bash
pip install streamlit chromadb openai python-dotenv PyPDF2
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```bash
OPENAI_API_KEY=your_openai_api_key_here
```

If using **Ollama**, ensure Ollama is installed and running locally:

```bash
ollama serve
ollama pull llama3
```

---

## 🚀 Running the App

```bash
streamlit run app.py
```

Then open your browser at [http://localhost:8501](http://localhost:8501).

---

## 🧩 Components Breakdown

### **1️⃣ SimpleModelSelector**

Lets the user pick the **LLM** (OpenAI or Ollama) and **embedding model**.

### **2️⃣ SimplePDFProcessor**

Extracts text from PDFs and splits it into semantically relevant chunks.

### **3️⃣ SimpleRAGSystem**

Handles the main RAG pipeline:

* Embedding creation
* ChromaDB collection management
* Querying the vector store
* Generating context-based responses from the LLM

### **4️⃣ Streamlit Interface**

Interactive UI for uploading files, selecting models, and asking questions.

---

## 💡 Example Use Case

**Upload:** `customer_policies.pdf`

**Ask:** "What is the refund policy for late cancellations?"

**Answer:** The app retrieves relevant passages from the document, sends them to your selected LLM (GPT-4 or LLaMA3), and returns a contextually accurate answer — complete with citations.

---



## 🧾 License

This project is open-source under the **MIT License**.



