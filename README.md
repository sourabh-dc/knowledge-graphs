# Knowledge Graphs

Graph database systems for modeling complex relationships between entities — organizations, products, users, vendors, and policies.

---

## Projects

| Project | Description |
|---|---|
| [smart-search](./smart-search/) | Neo4j-backed graph + pgvector semantic search for multi-dimensional product and org relationship queries |

---

## Tech Used

| Category | Technologies |
|---|---|
| Graph DB | Neo4j, Cypher query language |
| Vector Search | pgvector (PostgreSQL extension), text-embedding-3-small |
| LLM Integration | Azure OpenAI — natural language → Cypher generation |
| Backend | Python 3.11, FastAPI |
| ORM | SQLAlchemy 2.0 |

---

## Why Graph?

Relational databases struggle with deeply connected data — who manages whom, which products belong to which approved ranges across org hierarchies, which vendors are authorized per site and category.

A graph database represents these as native relationships, enabling queries like:

- *"Which users in the London org unit have access to restricted products?"*
- *"What is the full approval chain for this purchase?"*
- *"Which vendors supply to sites with pending budget requests?"*

These queries that would require 5+ JOINs in SQL resolve as simple graph traversals.
