# sparql-llm Architecture Analysis

## Overview

sparql-llm is a RAG (Retrieval-Augmented Generation) system that translates natural language
questions into SPARQL queries for RDF knowledge graphs. Built by SIB (Swiss Institute of
Bioinformatics) for their Expasy platform.

## Core Data Flow

```
User Question
    |
    v
[1] Question Extraction (LLM structured output)
    - Classifies intent: general_info vs access_resources
    - Extracts RDF class names and entity mentions
    - Breaks multi-part questions into sub-steps
    |
    v
[2] RAG Retrieval (Qdrant vector search)
    - Embeds question + classes via FastEmbed
    - Retrieves SPARQL example queries (question + working query pairs)
    - Retrieves ShEx schema shapes (derived from VoiD descriptions)
    |
    v
[3] LLM Generation
    - System prompt + retrieved context -> SPARQL query
    - Query in markdown codeblock with endpoint comment
    |
    v
[4] Validation Loop (up to 3 retries)
    - Syntax check via rdflib prepareQuery()
    - Auto-fix missing prefixes
    - Validate triple patterns against VoiD schema
    - On error: feed back to LLM for correction
    |
    v
[5] Optional Query Execution
    - Run validated query against endpoint
    - Return results to user
```

## Key Components

| Component | File | Purpose |
|-----------|------|---------|
| Agent graph | `src/sparql_llm/agent/graph.py` | LangGraph StateGraph workflow |
| Model loading | `src/sparql_llm/agent/utils.py` | Provider-agnostic LLM loading |
| Question extraction | `src/sparql_llm/agent/nodes/llm_extraction.py` | Structured output from LLM |
| RAG retrieval | `src/sparql_llm/agent/nodes/retrieval_docs.py` | Vector DB search |
| LLM call | `src/sparql_llm/agent/nodes/call_model.py` | Main generation step |
| Validation | `src/sparql_llm/validate_sparql.py` | SPARQL syntax + VoiD validation |
| VoiD/schema utils | `src/sparql_llm/utils.py` | Endpoint metadata management |
| Configuration | `src/sparql_llm/config.py` | Settings + runtime config |
| Prompts | `src/sparql_llm/agent/prompts.py` | System prompts |
| Indexing | `src/sparql_llm/indexing/` | Vector DB population |
| MCP server | `src/sparql_llm/mcp_server.py` | Model Context Protocol server |

## Technology Stack

- **Agent orchestration**: LangGraph StateGraph
- **LLM abstraction**: LangChain init_chat_model() / ChatOpenAI
- **Default LLM**: openrouter/openai/gpt-5.1 via OpenRouter
- **Vector DB**: Qdrant (local file or Docker service)
- **Embeddings**: FastEmbed (intfloat/multilingual-e5-large, 1024-dim)
- **Web API**: FastAPI with SSE streaming
- **SPARQL parsing**: rdflib
- **Config**: pydantic-settings, .env files, or JSON config file

## Adapting for Custom Use Cases

### Local LLMs (Ollama/LMStudio)

Key challenges:
1. Structured output requires function calling support (llm_extraction.py)
2. SPARQL quality degrades significantly with smaller models (<70B params)
3. Context window limits may require reducing retrieved doc count
4. Need to add provider routing in agent/utils.py

### Custom SPARQL Endpoints without VoiD

Key challenges:
1. Validation loop silently skips endpoints with no VoiD (validate_sparql.py:263)
2. Must provide SPARQL examples and/or VoiD file via config
3. Prefix auto-fix requires SHACL prefix declarations in endpoint
4. System prompts and entity types are bioinformatics-specific
5. Introspection queries in tests/text2sparql/endpoint_schema.py can bootstrap VoiD
