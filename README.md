# Tamil Nadu Government Schemes - Knowledge Graph RAG Assistant

A question-answering prototype that stores Tamil Nadu agriculture-scheme FAQs as a Neo4j knowledge graph and uses retrieval-augmented generation (RAG) to answer questions in plain English, grounded only in what the graph contains.

![Application screenshot](tn_government_schemes_rag_screenshots.png)

## At a glance

| | |
|---|---|
| **Problem** | Scheme information is spread across department portals and is hard to search in plain language. |
| **Approach** | FAQ entries are parsed into a graph (Topic -> FAQ -> Answer). A keyword-scored Cypher query retrieves the best matches, and a language model answers using only that context. |
| **Stack** | Python, Neo4j Aura, LangChain, OpenAI `gpt-4o-mini` |
| **Interface** | Command-line chat |
| **Knowledge base** | 9 hand-prepared FAQ entries in `FAQ.txt`, based on official Tamil Nadu agriculture-department sources |
| **Status** | Working prototype |

## How it works

```mermaid
flowchart LR
    A[FAQ.txt] --> B[Parser<br/>Q: / A: pairs]
    B --> C[(Neo4j graph<br/>Topic - FAQ - Answer)]
    D[User question] --> E[Keyword extraction<br/>stop-word removal]
    E --> F[Cypher search<br/>relevance score, top 3]
    C --> F
    F --> G[LangChain prompt<br/>context-only rules]
    G --> H[GPT-4o-mini<br/>temperature 0]
    H --> I[Answer or<br/>"not in my knowledge graph"]
```

Graph model: `(Topic)-[:HAS_FAQ]->(FAQ)-[:HAS_ANSWER]->(Answer)`. Loading uses `MERGE`, so running the ingestion again does not create duplicate nodes.

## Guardrails built into the design

- The prompt tells the model to answer only from the retrieved graph context and not to invent scheme names, benefits, eligibility or procedures.
- If nothing relevant is retrieved, the model is instructed to say that it does not have the information.
- Temperature is set to 0 for repeatable answers.
- Secrets are read from a local `.env` file. The repository ships only `.env.example`, and startup stops with a clear message if a variable is missing.

## Quick start

```bash
git clone https://github.com/SriramRagz/tn-government-schemes-rag.git
cd tn-government-schemes-rag
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env      # then add your own OpenAI and Neo4j Aura credentials
python kg_rag.py
```

Type a question in English. Type `quit` or `exit` to stop.

Environment variables (see `.env.example`): `OPENAI_API_KEY`, `NEO4J_URI`, `NEO4J_USERNAME`, `NEO4J_PASSWORD`, `NEO4J_DATABASE`.

## Repository contents

```text
.
├── kg_rag.py                       # ingestion, graph search and chat loop
├── FAQ.txt                         # knowledge base (Q:/A: format, with source links)
├── ingestion/
│   └── discover_departments.py     # extracts department links from a saved scheme-index HTML page
├── requirements.txt
├── .env.example
└── tn_government_schemes_rag_screenshots.png
```

`discover_departments.py` expects a saved copy of the scheme index page at `data/raw/schemes_index.html`, which is not included in this repository. It writes `data/processed/departments.json`.

## Design notes and known limits

This is an intentionally small prototype. Being clear about its limits:

- **Small knowledge base:** 9 FAQ entries, so many reasonable questions will correctly return "not in my knowledge graph".
- **Keyword retrieval:** matching is by keyword overlap, not meaning. Synonyms and spelling variants can be missed. Vector or hybrid retrieval is the natural next step.
- **English only.** Tamil input and output are not supported in this project (see the sibling project [farmers-rag-buildathon](https://github.com/SriramRagz/farmers-rag-buildathon) for a bilingual version).
- **No automated evaluation yet.** There is no test set or scoring script.
- **Not an advisory service.** Always confirm eligibility, benefits and application steps with the relevant government department.

## Roadmap

1. Add a test set of questions with expected answers and report the pass rate.
2. Add vector or hybrid retrieval and compare it with keyword retrieval on that test set.
3. Grow the knowledge base from official sources, keeping source links on every entry.
4. Add a small web interface.

## Attribution

The basic Knowledge Graph RAG approach follows the reference implementation [KG-rag-mac](https://github.com/manojkanur/KG-rag-mac). The FAQ content was prepared from official Tamil Nadu Government sources; check each source's terms before redistributing.

## License

No license has been selected yet.
