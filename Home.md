# Home

## Project Snapshot

**agent_tools** is a Rust-based toolkit providing two production-ready CLI utilities designed specifically for AI agent workflows: **ast-find** for structure-aware code search and **web-get** for web content extraction. Built with deterministic output and NDJSON formatting, these tools enable reliable parsing in automated pipelines for tasks like code analysis, documentation retrieval, and dependency auditing.

## Key Features

- **Tree-sitter powered code search** with DSL syntax for finding function calls, imports, and definitions across JavaScript, TypeScript, Python, and C#
- **Content-aware web extraction** that converts HTML to clean Markdown using readability-based heuristics and CSS selectors
- **Deterministic NDJSON output** for reliable parsing in agent workflows, with stable chunk IDs and content hashing
- **Performance optimizations** including parallel file processing with rayon, git-aware file walking, and bounded concurrency for batch operations
- **Agent-first design principles** with hard limits on size/timeout, NO_COLOR support, UTC timestamps, and sorted results

## Architecture Highlights

- **Cargo workspace structure** with three crates: `ast-find` for AST-based code search, `web-get` for web content extraction, and `common` for shared utilities (NDJSON events, line indexing, helpers)
- **Modular language adapters** using Tree-sitter grammars with a trait-based system for extending support to additional programming languages
- **Parallel processing pipelines** leveraging rayon for file processing and tokio async runtime for concurrent HTTP requests with configurable limits

## Important Directories

- `crates/ast-find/` — Tree-sitter based code search tool with DSL parser, language adapters, and parallel file processor
- `crates/web-get/` — Async web content extractor with HTTP fetching, readability-based extraction, and HTML-to-Markdown conversion
- `crates/common/` — Shared library containing NDJSON event types, LineIndex utilities, and common helpers
- `crates/ast-find/src/languages/` — Language-specific adapters for JavaScript, TypeScript, Python, and C# with Tree-sitter query implementations
- `crates/ast-find/src/dsl.rs` — Query DSL parser supporting call, import, and definition patterns with regex predicates
- `crates/web-get/src/` — Web extraction modules for fetching (fetch.rs), content extraction (extract.rs), and Markdown conversion (convert.rs)

## Getting Started

### Prerequisites

- Rust 1.70+ with cargo
- Linux, macOS, or Windows with bash (for install script)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Chris-Cullins/agent-tools.git
   cd agent-tools
   ```

2. Build and install using the bundled installer:
   ```bash
   ./install.sh
   # Or specify custom install location:
   # ./install.sh --prefix ~/.local
   ```

3. Alternatively, build manually:
   ```bash
   cargo build --release
   # Binaries located at: target/release/ast-find and target/release/web-get
   ```

4. Run tests and verify installation:
   ```bash
   make test
   ast-find --help
   web-get --help
   ```

## Documentation Links

- [AGENTS.md](AGENTS.md) — Complete usage guide for AI agents including DSL syntax, output formats, and workflow examples
