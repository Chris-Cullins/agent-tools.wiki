# Architecture

## Summary

The `agent_tools` repository implements a modular CLI toolkit designed for AI agent workflows, consisting of two specialized tools: `ast-find` for structure-aware code search using Tree-sitter AST parsing, and `web-get` for web content extraction and Markdown conversion. The architecture follows a Rust workspace pattern with shared common utilities and independent binary crates, emphasizing deterministic output, parallel processing, and NDJSON-based data interchange.

## Architectural Pattern

- **Style**: Modular monorepo with independent CLI binaries sharing common infrastructure
- **Key Technologies**: Rust (2021 edition), Tree-sitter (AST parsing), Tokio (async runtime), Rayon (parallel processing), Reqwest (HTTP client), Scraper/Ammonia (HTML processing), BLAKE3 (content hashing), Clap (CLI framework)

## Key Directories

- `crates/ast-find/`: Tree-sitter based code search engine with DSL parser, language adapters (JavaScript/TypeScript/Python/C#), and parallel file processing
- `crates/web-get/`: Async web content fetcher with HTML extraction, charset detection, sanitization, and Markdown conversion
- `crates/common/`: Shared utilities including NDJSON event types, content hashing, line indexing, and binary file detection
- `crates/ast-find/src/languages/`: Language-specific Tree-sitter adapters implementing query compilation and capture filtering
- `Makefile` & `install.sh`: Build automation and system-wide installation scripts targeting `/usr/local/bin`

## Architectural Areas

- **DSL Query System** — Custom query language (`call()`, `import()`, `def()`) with regex predicates, parsed into Tree-sitter queries for structure-aware pattern matching across codebases
- **Language Adapters** — Trait-based abstraction layer translating DSL expressions into language-specific Tree-sitter queries, with support for JavaScript, TypeScript, Python, and C#
- **Parallel Processing Pipeline** — Rayon-powered parallel file processing with deterministic result ordering via BTreeMap, respecting `.gitignore` rules and enforcing configurable result limits
- **Web Content Extraction** — Async HTTP client with bounded concurrency, readability-based content extraction, CSS selector support, charset auto-detection, and HTML-to-Markdown conversion
- **Deterministic Output** — NDJSON event stream format with stable chunk IDs (BLAKE3 hashes), UTC timestamps, sorted results, and NO_COLOR environment for reproducible AI agent integration

## Component Interactions

- `ast-find` walks directory trees using `ignore` crate (git-aware), filters files by extension/language, then spawns parallel workers (Rayon) to parse files with Tree-sitter and match DSL queries via language adapters
- `web-get` accepts URLs via CLI args or stdin, spawns async tasks (Tokio) with bounded concurrency (FuturesUnordered), fetches HTML, extracts content via CSS selectors or heuristics, sanitizes with Ammonia, and converts to Markdown
- Both tools serialize results through `agent-tools-common::Event` enum into NDJSON format, writing to stdout for pipeline composition
- Language adapters in `ast-find` bridge the DSL IR to Tree-sitter query strings, post-filter captures, and extract semantic information (callee, module, name fields)
- Common utilities provide shared functionality: BLAKE3-based chunk IDs for content addressing, line indexing for context extraction, and binary file detection

## Data Flow

- **ast-find**: Directory entries → Language filtering → Parallel Tree-sitter parsing → DSL query matching → Capture extraction → Context slicing → NDJSON serialization → Stdout
- **web-get**: URL queue → Async HTTP fetch (with redirects/timeouts/size limits) → Charset detection → HTML parsing → Content extraction (CSS selector or heuristic) → Sanitization → Markdown conversion → Link extraction → BLAKE3 hashing → NDJSON serialization → Stdout
- External dependencies: Git repositories via `.gitignore` integration, Tree-sitter grammars (compile-time), HTTP services, no persistent storage (stateless design)

## Diagram

## Diagram

```mermaid
graph TD
    CLI[CLI Args/Stdin] --> AST[ast-find CLI]
    CLI --> WEB[web-get CLI]
    
    AST --> DSL[DSL Parser]
    DSL --> ADAPT[Language Adapters]
    ADAPT --> TS[Tree-sitter Engine]
    TS --> PROC[Parallel File Processor]
    PROC --> COMMON[Common: NDJSON Events]
    
    WEB --> FETCH[HTTP Fetcher]
    FETCH --> EXTRACT[Content Extractor]
    EXTRACT --> CONVERT[Markdown Converter]
    CONVERT --> COMMON
    
    COMMON --> OUT[Stdout NDJSON]
    
    REPO[(Git Repos)] --> AST
    WWW[(Web Services)] --> WEB
```
