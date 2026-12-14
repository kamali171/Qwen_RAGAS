# Qwen_RAGAS: Customer Support RAG Evaluation

An evaluation-focused Retrieval-Augmented Generation (RAG) project using **Llama 3.2**, **Qwen 2.5**, **Ollama**, **ChromaDB**, and **RAGAS**.

This project builds a customer support question-answering system using policy documents and evaluates the generated responses with RAGAS metrics.

## Project Overview

The system retrieves relevant customer support policy documents from a Chroma vector database and generates answers using Llama 3.2.

A separate Qwen 2.5 model acts as the evaluation model to assess the quality and correctness of the generated answers.

## Architecture

1. **Document Preparation:** Customer support policies are stored as LangChain documents with source metadata.
2. **Embedding Generation:** Nomic Embed Text converts documents into vector embeddings.
3. **Vector Storage:** ChromaDB stores the document embeddings.
4. **Retrieval:** The retriever fetches the top 5 relevant documents for each question.
5. **Answer Generation:** Llama 3.2 generates answers using a grounded prompt and retrieved context.
6. **Dataset Creation:** Questions, generated answers, retrieved contexts, and ground-truth answers are collected into a Hugging Face Dataset.
7. **RAG Evaluation:** Qwen 2.5 evaluates the responses through RAGAS.
8. **Result Export:** Individual metric scores are saved to a CSV file.

## Technologies Used

- Python
- Retrieval-Augmented Generation (RAG)
- RAGAS
- LangChain
- ChromaDB
- Ollama
- Llama 3.2 (3B)
- Qwen 2.5 (3B)
- Nomic Embed Text
- Hugging Face Datasets
- Pandas

## Evaluation Metrics

| Metric | Purpose |
|---|---|
| Faithfulness | Checks whether the answer is supported by retrieved context. |
| Answer Relevancy | Measures how relevant the answer is to the question. |
| Context Precision | Evaluates the relevance of retrieved context. |
| Context Recall | Checks whether the retrieved context covers the ground-truth information. |
| Answer Correctness | Evaluates the correctness of the generated answer against the ground truth. |

## Prerequisites

- Python installed
- Ollama installed and running
- Required Ollama models downloaded

Download the models:

```bash
ollama pull llama3.2:3b
ollama pull qwen2.5:3b
ollama pull nomic-embed-text
```

Check the installed models:

```bash
ollama list
```

## Installation

Clone the repository:

```bash
git clone https://github.com/kamali171/Qwen_RAGAS.git
cd Qwen_RAGAS
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Project

```bash
python customer_support_ragas.py
```

Make sure Ollama is running before executing the script.

## Output

The evaluation results are exported to:

```text
customer_support_ragas_results.csv
```

The CSV contains the generated answers and their corresponding RAGAS metric scores.

## Project Structure

```text
Qwen_RAGAS/
│
├── customer_support_ragas.py
├── customer_support_ragas_results.csv
├── requirements.txt
└── README.md
```

## Key Learning Outcomes

- Implementing a grounded RAG pipeline.
- Working with local LLMs through Ollama.
- Creating and retrieving vector embeddings using ChromaDB.
- Separating answer generation and evaluation models.
- Evaluating RAG responses using multiple RAGAS metrics.
- Exporting evaluation results for further analysis.

## Author

**Kamali Kannan**

GitHub: https://github.com/kamali171

Project Repository: https://github.com/kamali171/Qwen_RAGAS
