# E-commerce Semantic Recommendation Engine

An AI-powered e-commerce product recommendation system built using Python, Sentence Transformers, PostgreSQL, pgvector, and FastAPI.

The project explores how semantic embeddings and vector similarity search can be used to discover relevant products based on product descriptions and customer interests.

## 🎯 Project Objectives

- Understand how text embeddings represent semantic meaning.
- Generate product embeddings using Sentence Transformers.
- Store and manage vector embeddings using PostgreSQL and pgvector.
- Implement cosine similarity for product recommendations.
- Build semantic product search.
- Integrate LLMs and develop an AI recommendation agent.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API development |
| Sentence Transformers | Generate text embeddings |
| PostgreSQL | Relational database |
| pgvector | Vector storage and similarity search |
| SQLAlchemy | Database ORM |
| NumPy | Vector operations |
| LLM APIs | Natural language understanding |
| LangGraph | AI agent orchestration |

## 🏗️ Architecture

```text
             E-commerce Application
                       |
                       v
                  FastAPI
                       |
                       v
             Recommendation Service
                       |
              Sentence Transformers
                       |
                       v
              Generate Embeddings
                       |
                       v
              PostgreSQL + pgvector
                       |
                Cosine Similarity
                       |
                       v
              Similar Product Search
                       |
                       v
              Recommended Products
```

## 📚 Learning Roadmap

### Phase 1: Embeddings Fundamentals
- Understanding text embeddings.
- Understanding semantic similarity.
- Generating embeddings using `all-MiniLM-L6-v2`.
- Understanding embedding dimensions.
- Exploring vector representations.

### Phase 2: PostgreSQL + pgvector
- Installing pgvector.
- Creating vector columns.
- Storing product embeddings.
- Understanding cosine similarity.
- Performing vector similarity searches.
- Understanding vector indexing.

### Phase 3: Semantic Recommendation Engine
- Creating product catalogs.
- Generating product embeddings.
- Finding similar products.
- Implementing top-K recommendations.
- Excluding already purchased products.
- Implementing semantic product search.

### Phase 4: FastAPI Integration
- Building REST APIs.
- Integrating SQLAlchemy.
- Creating product and recommendation endpoints.
- Implementing database operations.

### Phase 5: GenAI Integration
- Understanding LLM fundamentals.
- Integrating LLM APIs.
- Understanding prompt engineering.
- Combining semantic search with LLMs.

### Phase 6: AI Agent Development
- Understanding AI agents.
- Implementing tool calling.
- Creating product search tools.
- Creating recommendation tools.
- Building workflows using LangGraph.

## 📂 Project Structure

```text
ecommerce-semantic-recommendation-engine/
│
├── app/
│   ├── models/
│   ├── schemas/
│   ├── services/
│   ├── database/
│   └── main.py
│
├── experiments/
│   ├── generate_embeddings.py
│   └── cosine_similarity.py
│
├── sql/
│   └── schema.sql
│
├── requirements.txt
├── .env.example
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Sbsantosh8/ecommerce-semantic-recommendation-engine.git

cd ecommerce-semantic-recommendation-engine
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

```bash
# Windows
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install fastapi uvicorn sqlalchemy psycopg2-binary
pip install sentence-transformers pgvector numpy
```

### 4. Enable pgvector

Execute in PostgreSQL:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

## 🔍 Example Use Case

A customer purchases wireless headphones.

The recommendation engine:

1. Retrieves the purchased product's embedding.
2. Compares it with other product embeddings.
3. Calculates cosine distance using pgvector.
4. Retrieves the most similar products.
5. Returns recommended products.

Example:

```text
Input Product:
Wireless Headphones

Recommended Products:
1. Wireless Earbuds
2. Bluetooth Speaker
3. Noise Cancelling Headset
```

*Recommendations depend on actual embedding similarity and product data.*

## 📈 Future Enhancements

- Hybrid recommendation systems (collaborative + content-based filtering).
- Product recommendations based on purchase history.
- Metadata filtering.
- Redis caching.
- Docker containerization.
- LLM-powered recommendation explanations.
- Agentic AI using LangGraph.
- Production-ready recommendation APIs.

## 🎓 Learning Approach

This project follows a bottom-up learning approach, starting with Python-based embedding generation and gradually progressing towards vector databases, semantic retrieval, GenAI integration, and AI agents.

**Goal:** Understand and build an industry-oriented AI-powered backend application using Python.
