# AST Analysis Engine

## Overview

The AST Analysis Engine (`ast-find`) is a structure-aware code search tool that performs semantic searches across multiple programming languages using Tree-sitter for parsing. Unlike text-based tools like `grep` or `ripgrep`, it understands the syntactic structure of code, enabling precise queries for function calls, imports, and definitions based on their semantic meaning rather than raw text patterns.

**Core Responsibilities:**
- Parse source code into Abstract Syntax Trees (ASTs) using Tree-sitter
- Execute semantic queries via a custom DSL (Domain-Specific Language)
- Support boolean logic (AND, OR, NOT) for complex searches
- Provide language-agnostic search with adapters for JavaScript, TypeScript, Python, Rust, Go, Java, and C#
- Output structured results in NDJSON format for programmatic consumption

## Key Components

### `main.rs`
Entry point and orchestration layer. Handles CLI argument parsing, directory traversal with `.gitignore` support, parallel file processing, and deterministic result ordering. Uses Rayon for multi-threaded execution.

### `dsl.rs`
Implements the query DSL parser and AST representation. Defines the `Expr` enum for query expressions (`Node`, `And`, `Or`, `Not`) and `Pred` enum for predicates (`Callee`, `Name`, `Module`, `Prop`, `Arg`, `Text`). The parser converts query strings like `call(callee=/^axios\.get$/)` into executable expressions.

### `processor.rs`
Core evaluation engine. Contains `EvalContext` which manages Tree-sitter parsing, query compilation caching, and expression evaluation. Implements the semantic matching algorithm with predicate filtering and context extraction.

### `adapter.rs`
Defines the `LangAdapter` trait which language-specific implementations must satisfy. Provides the `CaptureBundle` type for managing captured text from Tree-sitter matches.

### `languages/`
Language-specific adapters that translate DSL expressions into Tree-sitter queries:
- **`javascript.rs`**: JavaScript and TypeScript adapters
- **`python.rs`**: Python adapter
- **`rust.rs`**: Rust adapter
- **`go.rs`**: Go adapter
- **`java.rs`**: Java adapter
- **`csharp.rs`**: C# adapter
- **`mod.rs`**: Language registry with extension-to-language mapping

## How It Works

### Query Execution Flow

1. **Parse Query**: The DSL string is parsed into an `Expr` tree (e.g., `call(callee=/regex/)` → `Expr::Node`)
2. **File Discovery**: Walk the directory tree using `ignore` crate, filtering by language extensions
3. **Parallel Processing**: Each file is processed independently via Rayon thread pool
4. **Per-File Evaluation**:
   - Parse file into Tree-sitter AST
   - Compile DSL expression to Tree-sitter queries (cached per expression)
   - Execute queries and collect captures
   - Apply predicate filters (regex matching on captured text)
   - Extract code excerpts with context lines
5. **Result Aggregation**: Collect matches in sorted order, deduplicate by chunk ID
6. **Output**: Emit NDJSON events (matches or errors)

### Expression Evaluation

The evaluation system uses a set-based approach:

- **Node expressions**: Execute Tree-sitter queries, apply predicates, return match set
- **AND**: Intersect match sets (retain only chunk IDs present in all operands)
- **OR**: Union match sets
- **NOT**: Subtract match set from universe (all possible matches in file)

### Caching Strategy

Two-level caching in `EvalContext`:
- **`query_cache`**: Maps `Expr` pointers to compiled Tree-sitter queries (compilation is expensive)
- **`node_cache`**: Maps `Expr` pointers to match results (evaluation is expensive)

Caching is per-file but reused when evaluating sub-expressions in boolean operations.

## Important Functions/Classes

### `process_file` (`processor.rs:176`)
Main entry point for processing a single file. Creates parser, builds AST, initializes evaluation context, computes universe for NOT operations, and evaluates the expression.

**Signature:**
```rust
pub fn process_file(
    adapter: &dyn LangAdapter,
    path: &Path,
    expr: &Expr,
    context_lines: u32,
) -> Result<Vec<MatchRecord>>
```

### `EvalContext::eval_expr` (`processor.rs:48`)
Recursive expression evaluator. Dispatches to specialized methods based on expression type. Core of the semantic search algorithm.

### `EvalContext::eval_node` (`processor.rs:83`)
Evaluates `Expr::Node` expressions. Executes Tree-sitter queries, collects captures, applies predicates, and constructs `MatchRecord` instances. Implements capture name normalization and multi-line text predicate support.

**Key Details:**
- Stores full node text as `__node_text` for multi-line regex predicates
- Calls `post_capture_filter` hook for language-specific filtering
- Applies DSL predicates via `apply_predicates`
- Constructs JSON capture metadata with normalized field names

### `apply_predicates` (`processor.rs:152`)
Applies DSL predicates to captured text. Handles predicate type dispatch and special cases like `callee` predicates matching either `callee_id` or `prop` captures.

### `parse_query` (`dsl.rs:38`)
DSL parser entry point. Constructs `Parser` instance and validates complete consumption of input.

**Example:**
```rust
let expr = parse_query("and(call(callee=/foo/), not(import(module=/bar/)))")?;
```

### `LangAdapter::compile` (`adapter.rs:13`)
Abstract method for translating DSL expressions into Tree-sitter query strings. Each language adapter implements this to map semantic constructs (calls, imports, definitions) to language-specific AST patterns.

**Example Implementation (JavaScript):**
```rust
fn compile(&self, expr: &Expr) -> Result<Vec<tree_sitter::Query>> {
    match expr {
        Expr::Node { kind, .. } => {
            let query_str = match kind {
                Kind::Call => r#"
                    (call_expression
                      function: (identifier) @callee_id
                    ) @call
                "#,
                // ...
            };
            let query = tree_sitter::Query::new(&self.language(), query_str)?;
            Ok(vec![query])
        }
        _ => bail!("Composite expressions handled in processor"),
    }
}
```

## Developer Notes

### Gotchas

1. **Multi-line Predicates**: Text predicates use `dot_matches_new_line(true)` for regex compilation. The full node text is stored as `__node_text` in the capture bundle specifically for this purpose.

2. **Pointer-Based Caching**: Caches use raw pointers (`*const Expr`) as keys. This works because expressions are immutable and live for the duration of file processing. Do not rely on this across file boundaries.

3. **Callee Matching**: The `Callee` predicate checks both `callee_id` and `prop` captures to handle standalone function calls (`foo()`) and method calls (`obj.foo()`). See `apply_predicates:155`.

4. **Universe Computation**: The `Not` operator requires computing the universe of all matches first. This is done via `compute_universe` which recursively collects all `Node` matches regardless of predicates.

5. **Determinism**: Results are sorted by `(path, start_line)` to ensure reproducible output. Environment variables `NO_COLOR` and `TZ=UTC` are set at startup.

6. **Binary Files**: Files detected as binary via `is_probably_binary` are skipped silently.

### Best Practices

- **Predicate Ordering**: Place more selective predicates first in DSL queries for better performance (though current implementation checks all predicates)
- **Language Extensions**: When adding new languages, update `LANG_BY_EXT` in `languages/mod.rs` and `parse_lang_list`
- **Query Patterns**: Keep Tree-sitter queries simple and rely on predicates for complex filtering. Query compilation errors are hard to debug.
- **Context Lines**: Default context is 2 lines. Increase for multi-line constructs but be aware of output size.

### Adding a New Language

1. Create `languages/your_lang.rs`
2. Implement `LangAdapter` trait with Tree-sitter queries for `Call`, `Import`, `Def`
3. Add to `languages/mod.rs`: enum variant, `LANG_BY_EXT` mapping, `get_adapter` match arm
4. Add Tree-sitter dependency to `Cargo.toml`
5. Test with sample files covering all query kinds

## Usage Examples

### Basic Function Call Search
```bash
ast-find --within ./src --lang js,ts \
  --query 'call(callee=/^axios\.(get|post)$/)'
```

### Import Detection
```bash
ast-find --within ./src --lang py \
  --query 'import(module=/^requests$/)'
```

### Complex Boolean Query
```bash
ast-find --within ./src --lang js \
  --query 'and(call(prop=/^fetch$/), not(call(callee=/^mockFetch$/)))'
```

### Multi-line Pattern Matching
```bash
ast-find --within ./src --lang js \
  --query 'call(text=/axios\.get\(.*Authorization/)'
```

### Definition Search
```bash
ast-find --within ./src --lang rs \
  --query 'def(name=/^process_file$/)'
```

### Output Format
Results are emitted as NDJSON:
```json
{
  "type": "match",
  "lang": "javascript",
  "path": "src/api.js",
  "start_line": 42,
  "end_line": 45,
  "chunk_id": "blake3:abc123...",
  "score": 1.0,
  "excerpt": "...",
  "capture": {
    "callee": "get",
    "object": "axios"
  }
}
```

Errors are reported as:
```json
{
  "type": "error",
  "code": "E_PARSE",
  "message": "parse error details",
  "path_or_url": "src/broken.js"
}
```
