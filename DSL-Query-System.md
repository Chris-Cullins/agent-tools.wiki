# DSL & Query System

## Overview

The DSL & Query System provides structure-aware code search capabilities across multiple programming languages. It enables developers to query codebases using a domain-specific language (DSL) that expresses semantic patterns like function calls, imports, and definitions. The system translates these high-level queries into Tree-sitter queries, executes them against parsed syntax trees, and returns structured results with context.

**Core Responsibilities:**
- Parse DSL query syntax into abstract syntax trees
- Translate DSL expressions into language-specific Tree-sitter queries
- Process source files using language adapters
- Filter and rank results based on predicate matching
- Generate structured output with code excerpts and metadata

## Key Components

### `dsl.rs` - Query Language Parser

Defines the DSL types and parsing logic. Supports queries like `call(callee=/^axios\.(get|post)$/)` or `import(module=/^requests$/)`.

**Key Types:**
- `Kind`: Query type enum (`Call`, `Import`, `Def`)
- `Pred`: Predicate enum with regex matchers (`Callee`, `Name`, `Module`, `Prop`, `Arg`)
- `Expr`: Query expression structure containing kind and predicates
- `parse_query()`: Main entry point for parsing DSL strings

### `adapter.rs` - Language Abstraction

Defines the `LangAdapter` trait that enables language-specific query compilation and filtering.

**Key Types:**
- `LangAdapter`: Trait for language-specific behavior
- `CaptureBundle`: HashMap wrapper for Tree-sitter capture results

### `processor.rs` - File Processing Engine

Orchestrates the query execution pipeline: parsing files, running Tree-sitter queries, applying filters, and generating events.

**Key Functions:**
- `process_file()`: Main processing pipeline for a single file
- `apply_predicates()`: Filters results based on DSL predicates
- `node_text()`: Extracts source text from Tree-sitter nodes

### `languages/` - Language Adapters

Implements `LangAdapter` for supported languages:
- `javascript.rs`: JavaScript/TypeScript support
- `python.rs`: Python support
- `csharp.rs`: C# support

Each adapter translates DSL queries into language-specific Tree-sitter query patterns.

### `main.rs` - CLI Entry Point

Command-line interface that orchestrates file discovery, parallel processing, and output generation.

## How It Works

### Query Processing Pipeline

1. **DSL Parsing** (`dsl.rs:parse_query`)
   - Parses query string into `Expr` structure
   - Extracts kind (call/import/def) and predicates
   - Compiles regex patterns from predicate values

2. **File Discovery** (`main.rs`)
   - Walks repository using `ignore` crate (respects `.gitignore`)
   - Filters files by extension using `LANG_BY_EXT` map
   - Applies optional language filter from `--lang` flag
   - Sorts files for deterministic output

3. **Parallel Processing** (`main.rs` + `processor.rs`)
   - Processes files in parallel using Rayon
   - For each file:
     - Reads and validates content (skips binary files)
     - Parses with Tree-sitter
     - Executes compiled queries
     - Applies filters and extracts results

4. **Query Compilation** (`languages/*.rs`)
   - Adapter translates DSL `Expr` into Tree-sitter query strings
   - Queries capture relevant nodes with named captures (e.g., `@callee_id`, `@prop`)
   - Returns compiled `tree_sitter::Query` objects

5. **Match Filtering** (`processor.rs:apply_predicates`)
   - Extracts capture bundle from Tree-sitter matches
   - Applies adapter-specific post-capture filters
   - Applies DSL predicate filters (regex matching)
   - Only matching results proceed to output

6. **Result Generation**
   - Extracts position information (line numbers)
   - Generates chunk IDs for deduplication
   - Extracts code excerpts with context lines
   - Builds structured JSON capture metadata
   - Emits `Event::Match` objects

### Predicate Matching Strategy

The system uses a two-stage filtering approach:

**Stage 1: Tree-sitter Queries**
- Broad structural matching via Tree-sitter patterns
- Captures all potentially relevant nodes
- Language-specific patterns handle syntax variations

**Stage 2: Predicate Filtering** (`processor.rs:apply_predicates`)
- Applies regex predicates from DSL
- Maps predicates to capture bundle fields
- Special handling for `Callee` (checks both `callee_id` and `prop`)
- All predicates must match (AND logic)

## Important Functions/Classes

### `parse_query(input: &str) -> Result<Expr>` (`dsl.rs:69`)

Parses DSL query strings into structured expressions.

**Algorithm:**
1. Extract kind from prefix (before `(`)
2. Parse predicates between parentheses
3. Split predicates by commas (respecting regex delimiters with `/`)
4. For each predicate:
   - Split on `=` to get field and value
   - Extract regex pattern from `/pattern/` syntax
   - Compile regex and create appropriate `Pred` variant
5. Return `Expr::Node` with kind and predicates

**Error Handling:**
- Unknown kinds → bail with descriptive error
- Missing closing `)` → bail
- Invalid regex → bubble up regex error
- Non-regex values → require `/pattern/` format

### `LangAdapter::compile(&self, expr: &Expr) -> Result<Vec<Query>>` (`adapter.rs:12`)

Translates DSL expressions into Tree-sitter queries. Each language adapter implements this differently based on AST structure.

**Example (JavaScript Call):**
```rust
Kind::Call => r#"
  (call_expression
    function: (identifier) @callee_id
  ) @call
  
  (call_expression
    function: (member_expression
      object: (_) @obj
      property: (property_identifier) @prop
    )
  ) @call
"#
```

The query matches both direct calls (`foo()`) and member calls (`obj.method()`), capturing different node types with distinct capture names.

### `process_file()` (`processor.rs:11`)

Main processing pipeline with error resilience and context extraction.

**Key Steps:**
1. Read file and check if binary (fast binary detection)
2. Parse with Tree-sitter (fails gracefully on parse errors)
3. Compile queries via adapter
4. Execute queries with `QueryCursor`
5. For each match:
   - Build capture bundle from named captures
   - Apply adapter post-filter (optional hook)
   - Apply DSL predicate filters
   - Extract position and excerpt
   - Generate `Event::Match`

**Output Format:**
```rust
Event::Match {
    lang: Some("javascript"),
    path: "src/api.js",
    start_line: 42,
    end_line: 44,
    chunk_id: "src/api.js:42-44",
    score: 1.0,
    excerpt: "...\n  axios.get('/users')\n...",
    capture: {
        "callee": "get",
        "object": "axios",
        "module": null,
        // ...
    }
}
```

### `apply_predicates(preds: &[Pred], bundle: &CaptureBundle) -> bool` (`processor.rs:68`)

Implements AND-logic predicate filtering with special handling for different predicate types.

**Matching Logic:**
- `Pred::Callee`: Checks `callee_id` OR `prop` (handles both call styles)
- `Pred::Name`: Checks `name` field
- `Pred::Module`: Checks `module` field
- `Pred::Prop`: Checks `prop` field
- `Pred::Arg`: Currently always returns `true` (TODO)

Returns `false` on first non-match (short-circuit evaluation).

### `split_predicates(s: &str) -> Vec<String>` (`dsl.rs:112`)

Tokenizes predicate strings while respecting regex delimiters.

**Algorithm:**
- Track `in_regex` state based on `/` characters
- Only split on `,` when not inside regex
- Handles nested patterns like `call(callee=/foo,bar/, arg=/baz/)`

## Developer Notes

### Language Adapter Implementation

When adding a new language adapter:

1. **Create adapter struct** in `languages/your_lang.rs`
2. **Implement `LangAdapter`:**
   - `name()`: Return language identifier
   - `language()`: Return Tree-sitter language object
   - `compile()`: Map each `Kind` to Tree-sitter query patterns
3. **Register in `languages/mod.rs`:**
   - Add `LangId` enum variant
   - Add extension mappings to `LANG_BY_EXT`
   - Add case in `get_adapter()`
   - Add alias in `parse_lang_list()`

**Critical:** Ensure capture names match those expected by `processor.rs:apply_predicates()`:
- Calls: `@callee_id`, `@prop`, `@obj`
- Imports: `@module`
- Definitions: `@name`

### Predicate Field Mapping

The system maps DSL predicates to capture bundle fields:

| DSL Predicate | Bundle Fields Checked | Used For |
|--------------|----------------------|----------|
| `callee=`    | `callee_id`, `prop`  | Function/method calls |
| `name=`      | `name`               | Definitions |
| `module=`    | `module`             | Import statements |
| `prop=`      | `prop`               | Member expressions |
| `arg=`       | (not implemented)    | Function arguments |

### Gotchas

**Binary File Detection:** Uses heuristic in `is_probably_binary()` (from `agent_tools_common`). May occasionally skip valid text files with unusual byte patterns.

**Regex Escaping:** DSL patterns are passed directly to Rust's `regex` crate. Remember to escape special regex characters (`.` → `\.`, ` → `\).

**Result Ordering:** Results are deterministic when using `--max-results`, sorted by `(path, start_line)`. Without limit, order depends on Rayon's parallel execution.

**Context Lines:** The `--context` flag affects excerpt size but not matching logic. Large context values can bloat output.

**Argument Matching:** The `Pred::Arg` variant exists but is not yet implemented. It always returns `true` in `apply_predicates()`.

### Performance Considerations

- **Parallel Processing:** Uses Rayon for parallelism. CPU-bound workload scales well with cores.
- **Early Exit:** `max_results` stops processing when limit is reached (per-file granularity).
- **Shared State:** Results use `Arc<Mutex<BTreeMap>>` for thread-safe collection. BTreeMap ensures deterministic ordering.
- **Binary Skip:** Fast binary detection avoids parsing large binary assets.

## Usage Examples

### Finding Specific API Calls

Search for Axios HTTP calls:
```bash
ast-find --within ./src --lang js,ts \
  --query "call(callee=/^axios\.(get|post)$/)" \
  --context 3
```

### Finding Import Statements

Find all requests library imports in Python:
```bash
ast-find --within . --lang py \
  --query "import(module=/^requests$/)"
```

### Finding Function Definitions

Find JWT verification functions:
```bash
ast-find --within ./auth --lang py,js,ts,cs \
  --query "def(name=/^verifyJwt$/)" \
  --max-results 100
```

### Multiple Predicates

Find specific method calls on specific objects:
```bash
ast-find --query "call(callee=/^send$/, prop=/^emailClient$/)"
```

### Output Processing

Results are NDJSON (newline-delimited JSON). Process with `jq`:
```bash
ast-find --query "call(callee=/^fetch$/)" | \
  jq -r 'select(.event == "match") | "\(.path):\(.start_line)"'
```
