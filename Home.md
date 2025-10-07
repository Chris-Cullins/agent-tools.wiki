# Home

## Project Snapshot

Agent Tools is a suite of production-ready CLI utilities designed specifically for AI agent workflows. The project provides two specialized tools—`ast-find` for structure-aware code search using Tree-sitter AST parsing, and `web-get` for web content extraction and Markdown conversion—both emitting deterministic NDJSON output for reliable automation. Built with Rust, the workspace leverages high-performance libraries including Tree-sitter, rayon for parallel processing, and reqwest for HTTP operations.

## Key Features

- **Structure-Aware Code Search**: Find function calls, imports, and definitions across JavaScript, TypeScript, Python, and C# codebases using a simple DSL instead of fragile regex patterns
- **Web Content Extraction**: Fetch web pages, extract main content using Readability-lite heuristics, sanitize HTML, and convert to clean Markdown for LLM consumption
- **Deterministic NDJSON Output**: Both tools emit stable, parseable newline-delimited JSON with content hashes and chunk IDs for reliable agent pipelines
- **High Performance**: Parallel file processing with rayon, git-aware file walking, bounded concurrency for web fetching, and configurable size/timeout limits
- **Agent-First Design**: Built for automation with stable chunk IDs, sorted results, hard limits on resource usage, and automatic charset detection

## Architecture Highlights

- **Cargo Workspace Structure**: Organized as a multi-crate workspace with shared utilities in `common`, isolated tool implementations in `ast-find` and `web-get`, and coordinated dependency management
- **Tree-Sitter Integration**: Language adapters abstract AST traversal with a simple trait system, allowing extensible pattern matching across multiple programming languages using Tree-sitter grammars
- **Content Processing Pipeline**: Web content flows through fetch → extract → sanitize → convert stages, with CSS selector support, Readability-lite extraction, ammonia HTML sanitization, and HTML-to-Markdown conversion

## Important Directories

- `crates/ast-find/`: Tree-sitter-powered code search engine with DSL parser, language adapters for JS/TS/Python/C#, and parallel file processing logic
- `crates/web-get/`: Web content extraction tool with HTTP fetching, Readability-lite content extraction, HTML sanitization, and Markdown conversion modules
- `crates/common/`: Shared utilities including NDJSON event types, line indexing for excerpt generation, and common helpers used across both tools
- `crates/ast-find/src/languages/`: Language-specific Tree-sitter adapters implementing call, import, and definition pattern matching for each supported language
- `crates/ast-find/src/test_source/`: Sample source files for testing pattern matching across different language syntaxes
- `install.sh`: Release build and installation script supporting custom prefixes and DESTDIR for packaging workflows

## Getting Started

### Prerequisites

- Rust toolchain (2021 edition or later)
- Cargo package manager
- Git (for git-aware file walking features)

### Setup

1. Clone the repository and navigate to the project root:
   ```bash
   git clone https://github.com/Chris-Cullins/agent-tools.git
   cd agent-tools
   ```

2. Install both tools to `/usr/local/bin` (requires appropriate permissions):
   ```bash
   ./install.sh
   ```
   Or specify a custom installation directory:
   ```bash
   ./install.sh --prefix ~/.local
   ```

3. Alternatively, build in development mode:
   ```bash
   cargo build
   ```

4. Run the test suite to verify installation:
   ```bash
   make test
   ```

5. Try the tools:
   ```bash
   # Test ast-find on the repository itself
   ast-find --lang rs --query 'def(name=/^main$/)' --within .
   
   # Test web-get
   web-get "https://example.com"
   ```

## Documentation Links

- [AGENTS.md](AGENTS.md) – Complete usage guide for AI agents including DSL reference, query examples, output format specifications, and workflow patterns
- [Architecture](Architecture.md) – Detailed system design, module interactions, and implementation notes for both tools
