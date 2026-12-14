# Qwen_RAGAS

**RAG Evaluation Using Qwen 2.5, Llama 3.2, and RAGAS**

A Retrieval-Augmented Generation (RAG) implementation that uses separate language models for answer generation and evaluation. The project demonstrates document retrieval, grounded response generation, and automated evaluation using the RAGAS framework.

## Project Overview

This project implements a RAG pipeline using LangChain, ChromaDB, and Ollama.

It uses three local models for different tasks:

- **Llama 3.2 (3B):** Generates answers based on retrieved document context.
- **Qwen 2.5 (3B):** Evaluates the generated responses using RAGAS.
- **Nomic Embed Text:** Generates vector embeddings for semantic document retrieval.

The evaluation pipeline uses predefined questions, retrieved contexts, generated answers, and ground-truth answers to measure RAG performance.

## Architecture and Workflow

1. **Document Preparation:** Create documents using LangChain Document objects with source metadata.
2. **Embedding Generation:** Convert documents into vector embeddings using Nomic Embed Text.
3. **Vector Database:** Store embeddings in ChromaDB.
4. **Document Retrieval:** Retrieve the top 5 relevant documents for each question.
5. **Answer Generation:** Use Llama 3.2 with a grounded prompt to generate answers based only on retrieved context.
6. **Evaluation Dataset:** Prepare questions, generated answers, retrieved contexts, and ground-truth answers using Hugging Face Datasets.
7. **LLM Evaluation:** Use Qwen 2.5 as the evaluator through the RAGAS framework.
8. **Performance Analysis:** Calculate individual and average evaluation scores.
9. **Result Export:** Save evaluation results into a CSV file.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| LangChain | RAG pipeline development |
| RAGAS | RAG evaluation |
| Ollama | Running local language models |
| Llama 3.2 (3B) | Answer generation |
| Qwen 2.5 (3B) | Response evaluation |
| Nomic Embed Text | Text embeddings |
| ChromaDB | Vector storage and retrieval |
| Hugging Face Datasets | Evaluation dataset preparation |
| Pandas | Evaluation result processing |

## RAGAS Evaluation Metrics

The project evaluates generated responses using five metrics:

| Metric | Description |
|---|---|
| Faithfulness | Measures whether the generated answer is supported by the retrieved context. |
| Answer Relevancy | Measures the relevance of the generated answer to the question. |
| Context Precision | Evaluates the relevance of retrieved context. |
| Context Recall | Measures how well the retrieved context covers the ground-truth answer. |
| Answer Correctness | Evaluates the correctness of the generated answer against the ground truth. |

## Prerequisites

Before running the project, install:

- Python
- Ollama
- Required Python dependencies

Make sure Ollama is running locally.

### Download Required Models

Run these commands in your terminal:

```bash
ollama pull llama3.2:3b
ollama pull qwen2.5:3b
ollama pull nomic-embed-text
```

Verify the installed models:

```bash
ollama list
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/kamali171/Qwen_RAGAS.git
```

### 2. Navigate to the Project

```bash
cd Qwen_RAGAS
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## Execution

Run the Python script:

```bash
python qwen_Propmt_RAGAS.py
```

The program checks the Ollama connection and verifies the availability of the required models before executing the RAG pipeline.

## Evaluation Process

The evaluation dataset contains:

- Questions
- Generated answers
- Retrieved contexts
- Ground-truth answers

Qwen 2.5 is used as the evaluation model, while the RAGAS framework calculates the evaluation metrics.

## Project Structure

```text
Qwen_RAGAS/
│
├── qwen_Propmt_RAGAS.py
├── requirements.txt
└── README.md
```

## Key Learning Outcomes

- Building a Retrieval-Augmented Generation pipeline.
- Implementing grounded LLM responses.
- Working with locally hosted LLMs using Ollama.
- Creating embeddings using Nomic Embed Text.
- Performing semantic search using ChromaDB.
- Using separate models for generation and evaluation.
- Evaluating RAG systems using RAGAS metrics.
- Preparing evaluation datasets using Hugging Face Datasets.

## Future Improvements

- Evaluate larger and more diverse datasets.
- Compare different generation and evaluation models.
- Add additional RAG evaluation metrics.
- Develop a dashboard to visualize evaluation scores.

## Author

**Kamali Kannan**

GitHub: [kamali171](https://github.com/kamali171)

Project Repository: [Qwen_RAGAS](https://github.com/kamali171/Qwen_RAGAS)
