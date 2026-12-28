# Reasoning Core

_A BagelTech project._

**Pattern-based reasoning extraction: turn expert text into concepts, relationships, reasoning chains and a knowledge graph.**

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-red.svg)](#license)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

Reasoning Core is a Python library (version 0.1.0, alpha) with an optional
local web application. Given a block of text, it:

1. extracts **concepts** (for example symptoms, tests, metrics, action items),
2. maps **relationships** between them,
3. builds step-by-step **reasoning chains**, and
4. assembles a **knowledge graph** you can query and export.

Extraction is pattern- and keyword-based, driven by **domain plugins**. An
optional local LLM (through [Ollama](https://ollama.com)) can add concepts and
relationships on top of the patterns. LLM use is off by default.

## Contents

- [What is in the repository](#what-is-in-the-repository)
- [Install](#install)
- [Library usage](#library-usage)
- [Domain plugins](#domain-plugins)
- [Optional LLM enhancement](#optional-llm-enhancement)
- [Web application](#web-application)
- [Development](#development)
- [Documentation map](#documentation-map)
- [License](#license)

## What is in the repository

| Path | What it is |
|------|------------|
| `src/reasoning_core/` | The Python package |
| `src/reasoning_core/api/` | `ReasoningAPI` (sync) and `AsyncReasoningAPI` (async, streaming, batch) |
| `src/reasoning_core/extractors/` | `ConceptExtractor`, `RelationshipMapper`, `ReasoningChainBuilder` |
| `src/reasoning_core/graph/` | `KnowledgeGraph`, `Node`, `Edge` with JSON, DOT, GraphML and Cytoscape export |
| `src/reasoning_core/plugins/` | `BaseDomain` plus the Medical, Business and Meeting domains |
| `src/reasoning_core/llm/` | `LLMService` interface and `OllamaService` |
| `src/reasoning_core/web/` | Optional FastAPI server (file, URL and text analysis, custom domains, exports) |
| `web/` | Optional React + Vite user interface for the server |
| `tests/` | pytest suite (web tests skip unless the `web` extra is installed) |
| `examples/` | Jupyter notebooks and `async_usage_examples.py` |
| `installers/`, `install*.sh`, `install-unified.bat`, `start.*`, `run_web.sh` | Local install and start scripts, and scripts that build macOS/Windows installer packages |

## Install

The package is **not published to PyPI** (the `reasoning-core` name there
belongs to an unrelated project), and this repository has no published
releases or prebuilt installers. Install from a clone.

### Library only

The core engine needs only Python 3.9+ and `requests`:

```bash
git clone https://github.com/BDBLabs/reasoning-core.git
cd reasoning-core
pip install -e .
```

### Library plus web application

```bash
pip install -e ".[web]"      # FastAPI server dependencies
cd web && npm install && cd ..   # React UI (needs Node.js)
```

Or use the scripts in the repository root, which check prerequisites, install
dependencies and (by default) start both servers:

```bash
./install-unified.sh            # macOS/Linux; add --no-start to only install
install-unified.bat             # Windows
./start.sh  /  start.bat        # start again later
```

See [QUICK_START.md](QUICK_START.md) and [LOCAL_INSTALL.md](LOCAL_INSTALL.md)
for details. To build `.pkg` / `.exe` installer packages yourself, see
[installers/BUILD_INSTRUCTIONS.md](installers/BUILD_INSTRUCTIONS.md).

## Library usage

### Process text

```python
from reasoning_core import ReasoningAPI, MedicalDomain

api = ReasoningAPI(domain=MedicalDomain())

text = """
Patient presents with chest pain and shortness of breath.
ECG shows ST elevation. Troponin is elevated.
Diagnosis: Myocardial infarction.
Treatment: Aspirin, heparin, and catheterization.
"""

result = api.process_text(text)

print(len(result["concepts"]), "concepts")
print(len(result["relationships"]), "relationships")
print(len(result["reasoning_chains"]), "reasoning chains")
print(result["questions"])  # present when a domain is set
```

`process_text` returns a dictionary with these keys:

| Key | Contents |
|-----|----------|
| `concepts` | List of dicts: `text`, `type`, `confidence`, `context`, `position` |
| `relationships` | List of dicts: `source`, `target` (concept dicts), `type`, `confidence`, `evidence` |
| `reasoning_chains` | List of dicts: `type`, `steps` (each `concept`, `action`, `rationale`), `confidence`, `domain` |
| `llm_enhanced` | Whether LLM enhancement was used |
| `knowledge_graph` | Graph as a dict (when `include_graph=True`, the default); `None` plus `graph_error` if building failed |
| `questions` | Study questions from the domain (only when a domain is set); `questions_error` if generation failed |

Empty or non-string input raises `ValueError` / `TypeError`. Other failures are
raised as `reasoning_core.api.reasoning_api.ProcessingError`.

`ReasoningAPI()` with no domain uses generic extraction. `set_domain()` swaps
the domain and `get_domain_info()` describes the current one.

### Use the components directly

```python
from reasoning_core import ConceptExtractor, MedicalDomain, ReasoningChainBuilder, RelationshipMapper

text = "Patient has fever and cough"
domain = MedicalDomain()

concepts = ConceptExtractor(domain=domain).extract(text)
for c in concepts:
    print(c.text, c.type, c.confidence)

relationships = RelationshipMapper(domain=domain).map_relationships(concepts, text)
for r in relationships:
    print(f"{r.source.text} --[{r.type}]--> {r.target.text}")

chains = ReasoningChainBuilder(domain=domain).build_chains(concepts, relationships)
for chain in chains:
    print(chain.type)
    for step in chain.steps:
        print(" ", step.action, step.concept.text, "-", step.rationale)
```

### Knowledge graph

`Node` and `Edge` live in the `knowledge_graph` module (the `reasoning_core.graph`
package itself does not re-export them):

```python
from reasoning_core.graph.knowledge_graph import Edge, KnowledgeGraph, Node

graph = KnowledgeGraph()
graph.add_node(Node(id="fever", type="symptom", label="Fever"))
graph.add_node(Node(id="infection", type="disease", label="Infection"))
graph.add_edge(Edge(source_id="fever", target_id="infection", type="indicates"))

print(graph.find_path("fever", "infection"))   # ['fever', 'infection']
print(graph.get_stats())

graph.to_json()        # JSON string
graph.to_dot()         # Graphviz DOT
graph.to_graphml()     # GraphML XML
graph.to_cytoscape()   # Cytoscape.js elements (dict)
```

Other methods: `get_node`, `get_neighbors`, `get_edges_from`, `get_edges_to`,
`get_subgraph`, `merge`, `to_dict` and `KnowledgeGraph.from_dict`.

### Async, streaming and batch

`AsyncReasoningAPI` extends `ReasoningAPI` and runs the same pipeline in a
thread pool so it does not block an event loop.

```python
import asyncio
from reasoning_core import AsyncReasoningAPI, MedicalDomain

async def main(texts, text_stream):
    api = AsyncReasoningAPI(domain=MedicalDomain(), max_workers=4)

    # One document
    result = await api.process_text_async(texts[0])

    # Several documents at once (results keep input order; a failed item
    # comes back with an "error" key instead of raising)
    results = await api.process_batch(texts, progress_callback=lambda done, total: print(done, total))

    # Text that arrives in pieces (for example a live transcript):
    # processed in chunks of about chunk_size characters, with overlap
    async for chunk in api.process_stream(text_stream, chunk_size=1000, overlap=100):
        print(chunk["chunk_num"], len(chunk["concepts"]))

    # Or merge all chunk results into one result with a combined graph
    merged = await api.merge_stream_results(api.process_stream(text_stream))
    print(merged["chunk_count"], len(merged["concepts"]))
```

`text_stream` is any async iterator of strings. See
[examples/async_usage_examples.py](examples/async_usage_examples.py).

## Domain plugins

| Domain | `get_name()` | Reasoning patterns (`get_reasoning_patterns()`) |
|--------|--------------|--------------------------------------------------|
| `MedicalDomain` | `medical` | symptom_to_differential, differential_to_workup, workup_to_diagnosis, diagnosis_to_treatment, treatment_to_monitoring |
| `BusinessDomain` | `business` | problem_to_solution, objection_to_response, feature_to_benefit, pain_to_value, competitor_to_differentiation |
| `MeetingDomain` | `meeting` | agenda_to_discussion, discussion_to_decision, decision_to_action, action_to_owner, owner_to_deadline, action_to_outcome |
| none | `generic` | Generic keyword and proximity extraction |

No other domains (legal, engineering and so on) ship with the package. You can
write your own by subclassing `BaseDomain`, which requires these methods:
`get_name`, `extract_concepts`, `identify_relationships`,
`build_reasoning_chains`, `generate_questions`, `get_terminology_mapping`
and `get_reasoning_patterns`. `customize_extraction` and
`validate_reasoning_chain` have default implementations.

```python
from reasoning_core import BaseDomain, ReasoningAPI

class MyDomain(BaseDomain):
    def get_name(self): return "my_domain"
    def extract_concepts(self, text): ...
    def identify_relationships(self, concepts, text): ...
    def build_reasoning_chains(self, concepts, relationships): ...
    def generate_questions(self, content): ...
    def get_terminology_mapping(self): ...
    def get_reasoning_patterns(self): ...

api = ReasoningAPI(domain=MyDomain())
```

The web server can also create keyword-based custom domains at runtime (see
below).

## Optional LLM enhancement

When enabled, `ReasoningAPI` asks a local Ollama server for extra concepts and
relationships and merges them with the pattern results. If Ollama is not
reachable, it falls back to pattern-only extraction without raising.

| Environment variable | Default |
|----------------------|---------|
| `REASONING_CORE_LLM_ENABLED` | `false` |
| `REASONING_CORE_LLM_MODEL` | `llama3.2:3b` |
| `REASONING_CORE_LLM_URL` | `http://localhost:11434` |
| `REASONING_CORE_LLM_USE_GPU` | `true` |
| `REASONING_CORE_LLM_TIMEOUT` | `120` (seconds) |

You can also pass `use_llm=` and `llm_service=` to `ReasoningAPI`, or
`use_llm=` to a single `process_text` call. `AsyncReasoningAPI` takes only
`domain` and `max_workers`, so it follows the environment setting.

## Web application

The optional FastAPI server (`pip install -e ".[web]"`) analyses pasted text,
uploaded files (PDF, DOCX, TXT, HTML, Markdown) and web pages, and serves
results, search, analytics and Markdown/PDF/HTML exports. The React UI in
`web/` talks to it.

```bash
python -m reasoning_core.web.server      # API on http://127.0.0.1:8000, docs at /docs
cd web && npm run dev                    # UI on http://localhost:3000 (proxies /api to :8000)
```

Defaults are for local, single-user use:

- The server binds to `127.0.0.1:8000` (`REASONING_CORE_HOST`, `REASONING_CORE_PORT`).
- Authentication is **off** (`REASONING_CORE_AUTH_ENABLED=false`). Before you
  expose the server beyond your machine, set `REASONING_CORE_AUTH_ENABLED=true`
  and `REASONING_CORE_API_KEYS`; state-changing endpoints then need the
  `X-API-Key` header or a Bearer JWT (`REASONING_CORE_JWT_SECRET`).
- URL analysis blocks private and loopback addresses
  (`REASONING_CORE_ALLOW_PRIVATE_IPS`, `REASONING_CORE_ALLOWED_DOMAINS`).
- Rate limiting is on (10 requests per 60 seconds by default).
- Uploads go to a temporary folder (`REASONING_CORE_UPLOAD_DIR`); the server's cleanup removes files older than
  `REASONING_CORE_FILE_MAX_AGE` seconds (one hour by default).
- Custom domains created through the API are saved under `~/.reasoning-core/domains`.

All settings are in
[src/reasoning_core/web/config.py](src/reasoning_core/web/config.py). The
endpoint list is in [web/README.md](web/README.md).

## Development

```bash
pip install -e ".[dev,web]"
pytest                          # pytest.ini adds coverage reporting
black src tests && isort src tests
flake8 src tests
mypy src

cd web && npm test              # UI unit tests (node --test)
```

The coverage gate in `pyproject.toml` is 65% and excludes the web layer.
Async tests need `pytest-asyncio` (part of the `dev` extra). Contribution
rules, including the AI attribution and merge policy, are in
[CONTRIBUTING.md](CONTRIBUTING.md) and [AI_ATTRIBUTION.md](AI_ATTRIBUTION.md).

## Documentation map

Current:

- [QUICK_START.md](QUICK_START.md), [LOCAL_INSTALL.md](LOCAL_INSTALL.md): installing and running locally
- [web/README.md](web/README.md): web server and UI
- [examples/README.md](examples/README.md): notebooks and examples
- [installers/](installers/README.md): building installer packages
- [CONTRIBUTING.md](CONTRIBUTING.md), [AI_ATTRIBUTION.md](AI_ATTRIBUTION.md): how changes are made and reviewed
- [CHANGELOG.md](CHANGELOG.md): what changed
- [docs/ui-remediation/](docs/ui-remediation/README.md): record of the November 2026 web UI fixes

Historical (kept for the record; they describe earlier states of the code and
may not match it now): [CODE_REVIEW.md](CODE_REVIEW.md),
[FUNCTIONALITY_REVIEW.md](FUNCTIONALITY_REVIEW.md),
[REVIEW_SUMMARY.md](REVIEW_SUMMARY.md), [SECURITY_FIXES.md](SECURITY_FIXES.md),
[IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md),
[ENHANCEMENTS_PROPOSAL.md](ENHANCEMENTS_PROPOSAL.md),
[LLM_INTEGRATION_PROPOSAL.md](LLM_INTEGRATION_PROPOSAL.md),
[LLM_DEPLOYMENT_STRATEGY.md](LLM_DEPLOYMENT_STRATEGY.md).

## License

Proprietary. See [LICENSE](LICENSE) for the terms.
