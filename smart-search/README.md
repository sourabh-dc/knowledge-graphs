# Smart Search — Graph + Vector Search Engine

A multi-modal search system combining Neo4j graph traversals with pgvector semantic search to answer complex organizational and product queries from natural language.

---

## Overview

Two complementary search engines working together:

1. **Graph Search** — Neo4j models the relationships between organizations, users, products, vendors, and policies. Answers structural questions about *who*, *what*, and *which* via graph traversals.

2. **Vector Search** — Products are embedded via Azure OpenAI and stored in pgvector. Answers semantic similarity questions — *"find something like X"*.

Both engines are fed by an LLM that converts natural language into Cypher or embedding lookups, with the results merged and summarized.

---

## Graph Schema

```
(:Tenant)
    └──[:HAS_SITE]──▶ (:Site)
                           └──[:HAS_STORE]──▶ (:Store)

(:OrgUnit)──[:PARENT_OF]──▶ (:OrgUnit)       # Org hierarchy tree
(:User)──[:BELONGS_TO]──▶ (:OrgUnit)
(:User)──[:HAS_ROLE]──▶ (:Role)──[:HAS_PERMISSION]──▶ (:Permission)

(:Product)──[:IN_CATEGORY]──▶ (:Category)
(:Vendor)──[:SUPPLIES]──▶ (:Product)
(:Vendor)──[:SERVES_SITE]──▶ (:Site)

(:ApprovedRange)──[:INCLUDES]──▶ (:Product)
(:OrgUnit)──[:GOVERNED_BY]──▶ (:ApprovedRange)

(:Policy)──[:APPLIES_TO]──▶ (:OrgUnit)
(:CostCentre)──[:OWNED_BY]──▶ (:OrgUnit)
```

**Node types:** `Tenant`, `Site`, `Store`, `OrgUnit`, `User`, `Role`, `Permission`, `Product`, `Category`, `Vendor`, `CostCentre`, `ApprovedRange`, `Policy`

---

## Graph Query Examples

**Org hierarchy traversal**
```cypher
MATCH path = (root:OrgUnit {name: 'Operations'})-[:PARENT_OF*]->(child:OrgUnit)
RETURN [n IN nodes(path) | n.name] AS hierarchy
```

**Approved product universe for a user**
```cypher
MATCH (u:User {user_id: $uid})-[:BELONGS_TO]->(d:OrgUnit)
      -[:GOVERNED_BY]->(ar:ApprovedRange {status: 'active'})
      -[:INCLUDES]->(p:Product {status: 'active'})
RETURN DISTINCT p.product_id, p.display_name
UNION
MATCH (ar:ApprovedRange {is_universal: true})-[:INCLUDES]->(p:Product)
RETURN DISTINCT p.product_id, p.display_name
```

**Vendor → Site → Product chain**
```cypher
MATCH (v:Vendor)-[:SUPPLIES]->(p:Product)-[:IN_CATEGORY]->(c:Category)
WHERE v.status = 'active'
RETURN v.name, collect(DISTINCT c.name) AS categories
```

---

## Vector Search

Products are embedded at index time using `text-embedding-3-small` (1536 dimensions). Stored in PostgreSQL via the `pgvector` extension.

At query time:
1. Question text is embedded
2. Cosine similarity search against product vectors
3. Results filtered to approved product universe (via graph lookup)
4. Similarity threshold enforced (configurable, default 0.75)

```
"find something like ergonomic desk chair"
        │
        ▼
  embed question → [0.023, -0.441, ...]
        │
        ▼
  pgvector cosine search
        │
        ▼
  filter by approved_product_ids (from Neo4j)
        │
        ▼
  top-K results with similarity score
```

---

## Key Components

| File | Responsibility |
|---|---|
| `src/core/graph.py` | Read-only Cypher executor with mutation guards |
| `src/core/neo4j_client.py` | Neo4j driver session management |
| `src/graph/handlers/` | 14 entity handlers — each syncs a node type into Neo4j |
| `src/graph/queries/approved_universe.py` | Graph traversal: user → org → approved products |
| `src/graph/queries/user_governance.py` | Graph traversal: user roles, permissions, policies |
| `src/vector/embeddings.py` | Azure OpenAI embedding generation with fallback stub |
| `src/vector/pg_vector.py` | pgvector similarity search |
| `src/vector/handlers/product_embedding_handler.py` | Product indexing pipeline |

---

## Graph Handlers

Each handler syncs relational data into the Neo4j graph as events arrive:

| Handler | Node / Relationship |
|---|---|
| `tenant_handler` | `:Tenant` |
| `site_handler` | `:Site`, `[:HAS_SITE]` |
| `store_handler` | `:Store`, `[:HAS_STORE]` |
| `org_unit_handler` | `:OrgUnit`, `[:PARENT_OF]` |
| `user_handler` | `:User`, `[:BELONGS_TO]` |
| `role_handler` | `:Role`, `[:HAS_ROLE]`, `[:HAS_PERMISSION]` |
| `product_handler` | `:Product`, `[:IN_CATEGORY]` |
| `vendor_handler` | `:Vendor`, `[:SUPPLIES]`, `[:SERVES_SITE]` |
| `approved_range_handler` | `:ApprovedRange`, `[:GOVERNED_BY]`, `[:INCLUDES]` |
| `policy_handler` | `:Policy`, `[:APPLIES_TO]` |
| `cost_centre_handler` | `:CostCentre`, `[:OWNED_BY]` |
| `mandate_handler` | Mandate relationships |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Graph DB | Neo4j 5.x |
| Query Language | Cypher |
| Vector Store | PostgreSQL + pgvector extension |
| Embeddings | Azure OpenAI text-embedding-3-small (1536-dim) |
| Backend | FastAPI, Python 3.11 |
| ORM | SQLAlchemy 2.0 |

---

## Running Locally

```bash
pip install -r requirements.txt

export NEO4J_URI=bolt://localhost:7687
export NEO4J_USER=neo4j
export NEO4J_PASSWORD=...
export DATABASE_URL=postgresql://...
export AZURE_OPENAI_API_KEY=...
export AZURE_OPENAI_ENDPOINT=...

uvicorn src.main:app --reload
```

---

## Project Structure

```
smart-search/
├── README.md
├── requirements.txt
└── src/
    ├── core/
    │   ├── graph.py                        # Cypher executor (read-only, mutation guards)
    │   ├── neo4j_client.py                 # Neo4j driver
    │   ├── db.py                           # PostgreSQL client
    │   ├── config.py                       # Settings
    │   └── logger.py                       # Structured logging
    ├── graph/
    │   ├── handlers/                       # 14 entity sync handlers
    │   │   ├── tenant_handler.py
    │   │   ├── org_unit_handler.py
    │   │   ├── user_handler.py
    │   │   ├── product_handler.py
    │   │   ├── vendor_handler.py
    │   │   └── ...
    │   └── queries/
    │       ├── approved_universe.py        # User → approved products traversal
    │       ├── user_governance.py          # Roles, permissions, policies
    │       └── store_products.py           # Store product availability
    └── vector/
        ├── embeddings.py                   # Embedding generation
        ├── pg_vector.py                    # Similarity search
        └── handlers/
            └── product_embedding_handler.py
```
