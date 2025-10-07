# Architecture

## Summary

The agent_tools repository implements a modular, CLI-first toolkit for AI agent workflows using Rust's Cargo workspace architecture. It delivers two specialized tools—structure-aware code search and web content extraction—that emit deterministic NDJSON output for reliable pipeline integration.

## Architectural Pattern

- **Style**: Modular workspace with isolated crates, parallel processing pipeline architecture
- **Key Technologies**: Rust 2021, Tree-sitter (AST parsing), Tokio (async runtime), Reqwest (HTTP), Rayon (parallelism), Scraper (HTML parsing)

## Key Directories

- `crates/ast-find/`: Tree-sitter based code search tool with DSL query parser and language adapters for JS/TS/Python/C#
- `crates/web-get/`: Async web content fetcher with HTML extraction, sanitization, and Markdown conversion
- `crates/common/`: Shared event types, NDJSON serialization utilities, line indexing, and content hashing
- `crates/ast-find/src/languages/`: Language-specific Tree-sitter adapters implementing query compilation and AST traversal
- `crates/web-get/src/`: Modular fetch/extract/convert pipeline for web content processing
- `install.sh`, `Makefile`: Build automation and installation tooling for production deployment

## Architectural Areas

- **DSL & Query System** — A simple regex-based query language (`dsl.rs`) parses patterns like `call(prop=/get/)` and compiles them to Tree-sitter queries via language adapters, enabling structure-aware code search without regex brittleness.

- **Language Adaptation Layer** — The `LangAdapter` trait (`adapter.rs`) abstracts language-specific AST query generation, with implementations for JavaScript, TypeScript, Python, and C# that translate DSL expressions into Tree-sitter query strings.

- **Parallel File Processing** — ast-find uses Rayon for parallel file traversal and processing, collecting results in a synchronized BTreeMap to ensure deterministic, sorted output regardless of processing order.

- **HTTP Fetch Pipeline** — web-get implements a bounded-concurrency async pipeline using Tokio and FuturesUnordered, enforcing size/timeout limits and handling charset detection via chardetng for robust content retrieval.

- **Content Extraction & Conversion** — A three-stage pipeline (fetch → extract → convert) processes web pages: HTML extraction uses CSS selectors or readability heuristics, sanitization via ammonia removes unsafe content, and html2md produces clean Markdown.

- **Shared Event System** — A unified NDJSON event enum in `common` provides consistent output formats across tools, with discriminated types for matches, documents, errors, and summaries enabling downstream pipeline composition.

## Component Interactions

- Language adapters receive DSL expressions from the CLI orchestrator and compile them into Tree-sitter queries, then filter AST captures using predicate matching
- File processors coordinate between adapters and the common utilities (line indexing, chunk ID generation, excerpt extraction) to produce match events
- Web-get modules form a pipeline: `fetch.rs` retrieves content with limits, `extract.rs` isolates main content using selectors or heuristics, `convert.rs` sanitizes and transforms to Markdown
- Both tools stream NDJSON events to stdout via the shared `write_ndjson` utility, enabling pipeline chaining with tools like `jq` for filtering and transformation
- Git-aware file walking (via the `ignore` crate) ensures ast-find respects `.gitignore` patterns and skips binary files automatically

## Data Flow

- **ast-find**: Directory traversal → Language filtering → Parallel file parse (Tree-sitter) → Query execution → Predicate filtering → Excerpt extraction with context → NDJSON event emission (sorted by path/line)
- **web-get**: URL input (args/stdin) → Async HTTP fetch with size/timeout limits → Charset detection & UTF-8 decoding → HTML content extraction (selector/heuristic) → HTML sanitization (ammonia) → Markdown conversion (html2md) → Link extraction → NDJSON document emission
- Deterministic content addressing via BLAKE3 hashing ensures stable chunk IDs for ast-find matches and document hashes for web-get, enabling caching and deduplication

## Diagram

## Diagram

```mermaid
graph TD
    CLI[CLI Args/Stdin] --> AF[ast-find main]
    CLI --> WG[web-get main]
    
    AF --> DSL[DSL Parser]
    DSL --> LA[Language Adapters]
    LA --> TS[Tree-sitter Queries]
    TS --> PP[Parallel Processor]
    PP --> COM[Common Events]
    
    WG --> FP[Fetch Pipeline]
    FP --> EX[Extract HTML]
    EX --> CV[Convert to MD]
    CV --> COM
    
    COM --> OUT[NDJSON stdout]
    
    LA -.uses.-> LI[Line Index]
    PP -.uses.-> LI
    EX -.uses.-> SC[Scraper/CSS]
    CV -.uses.-> AM[Ammonia/html2md]
```
