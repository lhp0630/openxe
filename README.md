> [!WARNING]
> **WORK IN PROGRESS — NOT READY FOR USE.**
>
> This repository is under active development and is not yet complete.
> Core functionality is not implemented. It is provided for development
> and reference purposes only. **Do not use it in production or rely on it
> for actual workloads.**

---

# openxe

**openxe** is a Python library for extracting structured Business Intelligence (BI) elements from natural-language analytics requests.

It is designed to turn a request such as:

> 南京市2026年居民售电量

into structured fields that downstream analytics applications can use:

```json
{
  "指标": ["售电量"],
  "维度": [],
  "条件": {
    "地市": "南京",
    "年份": "2026",
    "分类": ["乡村居民", "城镇居民"]
  }
}
```

The available metrics, dimensions, filter fields, and allowed filter values are supplied by your application as metadata. They are not hard-coded for a particular industry or data warehouse.

> **Project status:** The metadata and optional knowledge-graph components are implemented, but the end-to-end LLM extraction pipeline is not yet complete. Calling `OpenXE.extract()` currently raises `NotImplementedError`. See [Current status](#current-status).

## What can you use it for?

Use openxe as the BI-understanding layer between a natural-language request and your analytics application.

Typical downstream consumers include:

- BI dashboards and reporting applications
- NL2SQL systems
- Metric platforms and semantic layers
- Analytics agents and retrieval workflows

openxe focuses on identifying **what to measure, how to group it, and which filters to apply**. It does not generate or execute SQL, query a database, or provide a BI user interface.

## How it works

You provide a BI metadata catalog describing the names and allowed values in your environment:

- **Metrics** — measures users can ask about, such as sales, revenue, or electricity consumption.
- **Dimensions** — fields users can group or break results down by, such as city or industry.
- **Filters** — filter fields and their allowed values, such as year, region, or customer category.
- **Aliases** — alternative expressions that map to canonical terms.

Optionally, provide a **KnowledgeGraph** to restrict the metadata exposed for a particular business topic. For example, a topic can limit the metrics and dimensions available to a sales analysis.

```text
Natural-language request
          |
          v
   BI metadata catalog
          |
          +---- Optional KnowledgeGraph
          |       (scope the available catalog)
          v
   BI element extraction
          |
          v
   Structured BI result
```

Changing industries or data warehouses is primarily a matter of supplying a different metadata catalog. The optional knowledge graph narrows that catalog for a particular analysis context.

## Installation

The project requires **Python 3.13 or later**.

Install from the repository:

```bash
git clone https://github.com/lhp0630/openxe.git
cd openxe
uv sync
```

The optional integrations can be installed separately:

```bash
# MCP server integration
uv sync --extra mcp

# pydantic-ai integration
uv sync --extra pydantic-ai

# Both integrations
uv sync --extra all
```

## Configure BI metadata

The public API accepts a `BiMetadata` instance or a dictionary with the same fields.

```python
from openxe import BiMetadata, OpenXE

metadata = BiMetadata(
    metrics=["售电量", "电费", "负荷"],
    dimensions=["地市", "行业"],
    filters={
        "地市": ["南京", "苏州"],
        "年份": ["2024", "2025", "2026"],
        "分类": ["乡村居民", "城镇居民"],
        "行业": ["工业", "商业"],
    },
    aliases={
        "居民": ["乡村居民", "城镇居民"],
    },
)

xe = OpenXE(metadata=metadata)

# Inspect the catalog currently bound to this instance.
print(xe.metadata.summary_text())
```

The default output keys are `指标`, `维度`, and `条件`. You can customize these names with `key_names`:

```python
metadata = BiMetadata(
    metrics=["revenue"],
    dimensions=["region"],
    filters={"year": ["2025", "2026"]},
    key_names={
        "metrics": "metrics",
        "dimensions": "dimensions",
        "filters": "filters",
    },
)
```

## Use an optional KnowledgeGraph

A KnowledgeGraph can scope the full metadata catalog to the metrics and dimensions relevant to a business topic. The current file-backed implementation loads an Excel workbook.

```python
from pathlib import Path

from openxe import BiMetadata, OpenXE

metadata = BiMetadata(
    metrics=["售电量", "电费", "负荷"],
    dimensions=["地市", "行业"],
    filters={
        "地市": ["南京", "苏州"],
        "年份": ["2024", "2025", "2026"],
    },
)

graph_file = Path("examples/testdata/knowledge_graph.xlsx")
xe = OpenXE(metadata=metadata, knowledge_graph=graph_file)

# This is the effective catalog after graph-based scoping.
print(xe.metadata.summary_text())
```

The workbook uses these sheet names:

| Sheet | Contents |
| --- | --- |
| `topics`, `vocabularies`, `measures`, `dimensions` | Entities; columns: `vid`, `name`, `description` |
| `synonyms`, `hyponyms`, `represents`, `topic_measures`, `topic_dimensions`, `subtopics` | Relationships; columns: `src_vid`, `dst_vid` |

See [the example workbook](./examples/testdata/knowledge_graph.xlsx).

## Current status

The repository is under active development. The following components are present:

| Component | Status |
| --- | --- |
| BI metadata model and catalog summary | Implemented |
| Excel KnowledgeGraph loading | Implemented |
| KnowledgeGraph-based metadata scoping | Implemented |
| Signature specification and adapters | Initial implementation |
| LLM Predict execution | Not implemented |
| BI result normalization | Not implemented |
| End-to-end `OpenXE.extract()` | Not available yet |
| MCP and pydantic-ai wrappers | Integration code exists; extraction depends on the unfinished pipeline |

You can currently install the package, construct and inspect BI metadata, and load an optional KnowledgeGraph. The extraction examples describe the intended API, but extraction calls will fail until the Predict and normalization pipeline is completed.

## Examples and development

- [Basic metadata and KnowledgeGraph example](./examples/basic_extract.py)
- [MCP integration example](./examples/mcp_extract.py)
- [pydantic-ai integration example](./examples/capability_extract.py)

Run the test suite:

```bash
uv run pytest
```

## Scope

openxe is focused on **BI element extraction**. It is not intended to be a general-purpose information-extraction framework or a complete natural-language-to-SQL solution.
