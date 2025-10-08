# Architecture

## Summary

This repository implements a polyglot toolset using a Rust-based monorepo structure with multiple specialized utilities and a TypeScript SDK. The architecture follows a modular, plugin-based design where independent crates provide distinct capabilities (AST analysis, web content extraction) that can be composed together or used standalone. The system is designed for extensibility across multiple programming languages and integration into AI agent workflows.

## Architectural Pattern

- **Style**: Modular monorepo with independent, composable utilities
- **Key Technologies**: Rust (core tools), Cargo workspace, TypeScript/Node.js (SDK), tree-sitter (AST parsing), HTML/Markdown conversion, MCP (Model Context Protocol)

## Key Directories

- `crates/ast-find/`: Multi-language AST querying tool with DSL-based code search across 7+ programming languages
- `crates/web-get/`: Web content fetching and conversion utility that transforms HTML to Markdown with metadata extraction
- `crates/common/`: Shared library code and utilities used across multiple crates
- `sdk/`: TypeScript/Node.js SDK providing programmatic access to the Rust tools for agent integration
- `crates/ast-find/src/languages/`: Language-specific adapters for Python, JavaScript, Rust, Go, Java, C#, and more
- `sdk/src/`: TypeScript entry point and type definitions for the agent tools SDK

## Architectural Areas

- **AST Analysis Engine** — Provides syntax-aware code search using tree-sitter parsers with a custom DSL (adapter, processor, language modules) for querying code structure across multiple programming languages without regex fragility.
- **Web Content Pipeline** — Handles HTTP fetching, HTML parsing, Markdown conversion, and metadata extraction to make web content accessible to AI agents and tools in a structured format.
- **Language Adapters** — Modular per-language implementations (JavaScript, Python, Rust, Go, Java, C#) that map the common query DSL to language-specific AST node types and patterns.
- **SDK Integration Layer** — TypeScript wrapper that exposes Rust tool functionality as callable functions for AI agents, providing type-safe interfaces and error handling for agent workflows.

## Component Interactions

- The `ast-find` crate loads language-specific parsers dynamically through the adapter layer, processes queries via the DSL interpreter, and delegates to language modules for concrete syntax tree traversal
- `web-get` operates independently, accepting URLs and returning transformed content without coupling to other components
- The TypeScript SDK invokes compiled Rust binaries as subprocesses, parsing structured output (JSON/text) to provide seamless cross-language interoperability
- The `common` crate provides shared utilities and types that reduce duplication across `ast-find` and `web-get`
- Language modules in `ast-find/src/languages/` implement a common trait/interface, allowing the processor to treat all languages uniformly while delegating specifics to specialized handlers

## Data Flow

- **AST Query Flow**: Source code files → tree-sitter parser → language-specific adapter → DSL query processor → filtered AST nodes → formatted output
- **Web Fetch Flow**: URL input → HTTP fetch → HTML extraction → Markdown conversion → metadata enrichment → structured response
- **SDK Integration**: Agent request → TypeScript SDK → Rust CLI invocation (subprocess) → parsed result → typed response to agent
- External dependencies include tree-sitter grammar repositories (for parsing) and HTTP content sources (for web-get); no persistent storage or databases are used

## Diagram

## Diagram

```mermaid
graph TD
    SDK[TypeScript SDK] --> AST[ast-find CLI]
    SDK --> WEB[web-get CLI]
    AST --> ADP[Language Adapters]
    ADP --> PY[Python Parser]
    ADP --> JS[JavaScript Parser]
    ADP --> RS[Rust Parser]
    ADP --> GO[Go Parser]
    WEB --> FETCH[HTTP Fetcher]
    WEB --> CONV[HTML→Markdown]
    AST --> CMN[common lib]
    WEB --> CMN
    AGENT[AI Agent] --> SDK
    FETCH --> EXT[External Web]
```
