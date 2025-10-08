# Home

## Project Snapshot

Agent Tools is a Rust-based toolkit providing structure-aware code search and web content extraction optimized for AI agent workflows. The project consists of two CLI tools—`ast-find` for Tree-sitter powered AST queries and `web-get` for fetching and converting web pages to clean Markdown—designed to emit deterministic NDJSON output for reliable parsing in automated pipelines.

## Key Features

- **AST-Based Code Search**: Query codebases using semantic patterns (function calls, imports, definitions) instead of fragile regex, with support for JavaScript, TypeScript, Python, C#, Rust, Go, and Java
- **Web Content Extraction**: Fetch URLs and convert HTML to clean Markdown using readability heuristics and CSS selectors, with automatic charset detection and sanitization
- **Agent-First Design**: Deterministic NDJSON output, stable chunk IDs for content addressing, git-aware file walking, and hard limits on size/timeout/results
- **High Performance**: Parallel file processing with Rayon, bounded concurrency for batch fetching, and automatic binary file skipping
- **Claude Agent SDK Integration**: Ready-to-use MCP server implementation in the TypeScript SDK for seamless integration with the Claude Agent SDK

## Architecture Highlights

- **Cargo Workspace Structure**: Three Rust crates (`ast-find`, `web-get`, `common`) sharing utilities for NDJSON events, line indexing, and error handling
- **Tree-sitter Language Adapters**: Pluggable architecture for adding language support with dedicated adapters for call/import/definition extraction per language
- **Query DSL**: Simple pattern-matching language with regex predicates and boolean combinators (and, or, not) for composing complex searches

## Important Directories

- `crates/ast-find/`: Tree-sitter based code search tool with language adapters, DSL parser, and file processor
- `crates/web-get/`: Web content extraction tool with HTTP fetching, readability-lite extraction, and HTML-to-Markdown conversion
- `crates/common/`: Shared utilities including NDJSON event types, line indexing, and helper functions
- `sdk/`: TypeScript SDK providing Claude Agent SDK MCP server integration for both tools
- `crates/ast-find/src/languages/`: Language-specific adapters implementing Tree-sitter queries for JavaScript, TypeScript, Python, C#, Rust, Go, and Java

## Getting Started

### Prerequisites

- Rust toolchain (1.70+) and Cargo
- Node.js and npm (for SDK integration)
- Git (for repository cloning and .gitignore-aware file walking)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Chris-Cullins/agent-tools.git
   cd agent-tools
   ```

2. Build and install the CLI tools:
   ```bash
   ./install.sh
   ```
   Or build manually with `cargo build --release` and copy binaries from `target/release/`

3. Verify installation:
   ```bash
   ast-find --version
   web-get --version
   ```

4. Run tests:
   ```bash
   make test
   ```

5. (Optional) Install the TypeScript SDK:
   ```bash
   cd sdk
   npm install && npm run build
   ```

## Documentation Links

- [AGENTS.md](AGENTS.md) – Complete usage guide for AI agents including query DSL reference, output formats, and workflow examples
- [README.md](README.md) – Quick start guide with installation instructions and feature overview
- [sdk/README.md](sdk/README.md) – Claude Agent SDK integration guide with TypeScript examples and MCP server usage
