# Online-Shopping-Assistant-RAGAS
Built an Online Shopping Assistant using Retrieval-Augmented Generation (RAG), LangChain, Ollama, and ChromaDB, with RAGAS evaluation to measure answer quality, faithfulness, and retrieval performance.
# 🛒 Online Shopping Assistant using RAG and RAGAS

An AI-powered Online Shopping Assistant built using **Retrieval-Augmented Generation (RAG)** to answer product-related questions using product documents.

The project integrates **Ollama, LangChain, and ChromaDB** to retrieve relevant product information and generate context-grounded answers. The system is evaluated using **RAGAS** to measure the quality and reliability of its responses.

## 🚀 Project Overview

Traditional LLMs may generate incorrect or unsupported information when answering product-related questions.

This project addresses that challenge by implementing a RAG-based question-answering system that retrieves relevant product information from a vector database before generating answers.

RAGAS is used to evaluate the generated responses and retrieval performance through multiple evaluation metrics.

## 🎯 Objectives

- Build an AI-powered shopping assistant.
- Retrieve relevant product information using semantic search.
- Generate answers grounded in retrieved product documents.
- Reduce unsupported or hallucinated responses.
- Evaluate RAG performance using RAGAS metrics.

## 🏗️ System Architecture

```text
           Product Documents
                   |
                   v
            Text Processing
                   |
                   v
          Nomic Embedding Model
                   |
                   v
             ChromaDB
            Vector Store
                   |
                   |
User Question ------+
       |
       v
   Embedding
       |
       v
 Semantic Retrieval
       |
       v
 Relevant Context
       |
       v
  Ollama Llama 3.2
       |
       v
 Generated Answer
       |
       v
   RAGAS Evaluation
       |
       v
 Evaluation Scores
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Ollama | Local LLM execution |
| Llama 3.2 | Answer generation and evaluation |
| Nomic Embed Text | Text embeddings |
| LangChain | RAG pipeline development |
| ChromaDB | Vector database |
| RAGAS | RAG evaluation framework |
| Pandas | Evaluation result analysis |

## ⚙️ RAG Workflow

1. Prepare product descriptions as documents.
2. Convert product documents into vector embeddings.
3. Store embeddings in ChromaDB.
4. Accept a user question.
5. Retrieve relevant product information using semantic search.
6. Pass the retrieved context and question to Llama 3.2.
7. Generate a context-grounded answer.
8. Evaluate the generated answer using RAGAS.

## 📊 RAGAS Evaluation Metrics

The project uses four evaluation metrics:

### 1. Faithfulness
Measures whether the generated answer is supported by the retrieved context.

### 2. Answer Relevancy
Measures how relevant the generated answer is to the user's question.

### 3. Context Precision
Measures whether the retrieved context contains relevant information compared with the reference answer.

### 4. Context Recall
Measures whether the retrieved context contains the information required to answer the question.

**Note:** RAGAS scores range from 0 to 1. Higher scores generally indicate better performance.

## 📂 Project Structure

```text
Online-Shopping-Assistant-RAGAS/
│
├── ragas_evaluation.py
├── README.md
└── online_shopping_ragas_results.csv
```

The CSV file is generated after successful evaluation.

## 💻 Installation and Setup

### Prerequisites

- Python 3.10 or later
- Ollama
- Git

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Online-Shopping-Assistant-RAGAS.git

cd Online-Shopping-Assistant-RAGAS
```

### Step 2: Install dependencies

```bash
pip install ragas==0.3.9 langchain==0.3.27 langchain-core langchain-community langchain-text-splitters langchain-ollama langchain-chroma chromadb datasets pandas requests
```

### Step 3: Download Ollama models

```bash
ollama pull llama3.2:latest
ollama pull nomic-embed-text
```

### Step 4: Start Ollama

```bash
ollama serve
```

Keep Ollama running in a terminal.

### Step 5: Run the project

Open another terminal and execute:

```bash
python ragas_evaluation.py
```

## 📈 Evaluation Results

After execution, the system generates evaluation scores for:

- Faithfulness
- Answer Relevancy
- Context Precision
- Context Recall

The individual evaluation results and scores are exported to:

```text
online_shopping_ragas_results.csv
```

Actual evaluation scores depend on the generated answers, retrieved contexts, and evaluator model.

## 🔮 Future Enhancements

- Integrate a larger product catalogue.
- Add a web-based shopping assistant interface.
- Support product comparison and recommendation.
- Integrate real-time product information.
- Improve retrieval using advanced chunking and reranking techniques.
- Evaluate performance using additional RAGAS metrics.

## 👩‍💻 Author

**Umamaheswari A.**

B.Tech – Artificial Intelligence and Data Science

Interested in Generative AI, Retrieval-Augmented Generation, LLMs, and AI-powered applications.

## ⭐ Acknowledgements

- [RAGAS Documentation](https://docs.ragas.io/)
- [LangChain Documentation](https://python.langchain.com/)
- [Ollama](https://ollama.com/)
- [ChromaDB Documentation](https://docs.trychroma.com/)

---

⭐ If you find this project useful, consider giving this repository a star!
