# DSL Query System

## Overview

The DSL Query System provides a structure-aware code search capability across multiple programming languages. It allows developers to search for specific code patterns using a domain-specific language (DSL) that translates high-level queries into Tree-sitter queries. The system supports searching for function calls, imports, and definitions using regex patterns, making it significantly more precise than text-based search tools.

**Supported Languages**: JavaScript, TypeScript, Python, C#

**Core Capabilities**:
- Structure-aware pattern matching (calls, imports, definitions)
- Regex-based filtering on specific code elements
- Multi-language support through adapter pattern
- Parallel file processing for performance
- Context-aware excerpt extraction

## Key Components

### DSL Parser (`dsl.rs`)

Defines the query language and parsing logic. The DSL supports three primary search kinds:

- **`Kind`**: Enum representing search types (`Call`, `Import`, `Def`)
- **`Pred`**: Predicates for filtering matches (`Callee`, `Name`, `Module`, `Prop`, `Arg`)
- **`Expr`**: Query expression tree (currently supports `Node` with plans for combinators)

**Key Function**: `parse_query(input: &str) -> Result<Expr>`

Parses DSL strings like `call(callee=/^axios\.(get|post)$/)` into structured expressions.

### Language Adapter System (`adapter.rs`)

Defines the `LangAdapter` trait that enables language-specific query compilation:

```rust
pub trait LangAdapter: Send + Sync {
    fn name(&self) -> &'static str;
    fn language(&self) -> tree_sitter::Language;
    fn compile(&self, expr: &Expr) -> Result<Vec<tree_sitter::Query>>;
    fn post_capture_filter(&self, _caps: &CaptureBundle) -> bool;
}
```

**`CaptureBundle`**: Container for Tree-sitter capture results, mapping capture names to extracted text.

### File Processor (`processor.rs`)

Orchestrates file parsing and matching:

**`process_file(adapter, path, expr, context_lines) -> Result<Vec<Event>>`**

1. Reads and validates file content (skips binaries)
2. Parses file using Tree-sitter
3. Compiles DSL query to Tree-sitter query
4. Executes query and collects matches
5. Applies predicate filters
6. Extracts context and builds result events

### Language Adapters (`languages/`)

Each adapter translates DSL queries into language-specific Tree-sitter queries:

- **`javascript.rs`**: JavaScript/TypeScript adapter
- **`python.rs`**: Python adapter  
- **`csharp.rs`**: C# adapter

**`languages/mod.rs`**: Provides language detection via file extension mapping and adapter instantiation.

### CLI Entry Point (`main.rs`)

Command-line interface that:
1. Parses arguments (directory, language filter, query, context)
2. Walks directory tree respecting `.gitignore`
3. Filters files by language
4. Processes files in parallel using Rayon
5. Outputs NDJSON events in deterministic order

## How It Works

### Query Execution Flow

```
DSL Query → Parser → Expr Tree
                       ↓
          Language Adapter → Tree-sitter Query
                       ↓
          File Walker → Parallel Processing
                       ↓
          Tree-sitter Parse → Match & Filter
                       ↓
          Extract Context → Event Output
```

### DSL Syntax

Queries follow the pattern: `kind(predicate=regex, ...)`

**Examples**:
- `call(callee=/^axios\.(get|post)$/)`
- `import(module=/^requests$/)`
- `def(name=/^verifyJwt$/)`
- `call(callee=/foo/, arg=/bar/)` (multiple predicates)

### Predicate Filtering

The system applies two layers of filtering:

1. **Tree-sitter Query**: Initial structural matching
2. **Predicate Filter**: Regex validation against captured text

In `processor.rs:apply_predicates()`, each predicate is matched against the corresponding capture:

- `Pred::Callee` → checks `callee_id` or `prop` captures
- `Pred::Name` → checks `name` capture
- `Pred::Module` → checks `module` capture
- `Pred::Prop` → checks `prop` capture

All predicates must match (AND logic) for a result to be included.

### Language-Specific Query Compilation

Each adapter defines Tree-sitter queries for the three search kinds. For example, JavaScript call queries match both simple calls (`foo()`) and member expressions (`obj.prop()`):

```javascript
// Matches: foo()
(call_expression
  function: (identifier) @callee_id
) @call

// Matches: obj.prop()
(call_expression
  function: (member_expression
    object: (_) @obj
    property: (property_identifier) @prop
  )
) @call
```

## Important Functions/Classes

### `dsl::parse_query`

**Location**: `crates/ast-find/src/dsl.rs:56`

Parses DSL query strings into `Expr` trees. Handles regex delimiter escaping in comma-separated predicates via `split_predicates()`.

**Error Cases**:
- Unknown kind names
- Missing closing parenthesis
- Invalid regex patterns
- Unknown predicate fields

### `processor::process_file`

**Location**: `crates/ast-find/src/processor.rs:11`

Core processing function that coordinates parsing, matching, and result extraction.

**Returns**: `Vec<Event>` containing matches or errors

**Event Structure**:
```json
{
  "lang": "python",
  "path": "src/api.py",
  "start_line": 42,
  "end_line": 44,
  "chunk_id": "src/api.py:42-44",
  "score": 1.0,
  "excerpt": "...",
  "capture": {
    "callee": "requests.get",
    "object": "requests",
    "attr": "get",
    "module": null,
    "name": null
  }
}
```

### `processor::apply_predicates`

**Location**: `crates/ast-find/src/processor.rs:67`

Validates DSL predicates against Tree-sitter captures. Currently, `Pred::Arg` always returns `true` (not implemented).

### `LangAdapter::compile`

**Location**: Implemented in each language adapter

Translates abstract DSL expressions into concrete Tree-sitter queries. Critical for language-specific syntax handling.

**C# Example**: Handles multiple invocation patterns including generics and null-conditional operators (`obj?.Method()`).

## Developer Notes

### Adding New Languages

1. Create adapter in `languages/` implementing `LangAdapter`
2. Add language to `LangId` enum
3. Map file extensions in `LANG_BY_EXT`
4. Update `get_adapter()` match expression
5. Add language identifier to `parse_lang_list()`

### Extending the DSL

**Current Limitation**: Only `Expr::Node` is implemented. Future extensions (noted in code):
- Logical combinators: `Or`, `And`, `Not`
- More complex query composition

**Adding New Predicates**:
1. Add variant to `Pred` enum in `dsl.rs`
2. Update `parse_query()` to recognize new field name
3. Implement matching logic in `processor::apply_predicates()`
4. Update language adapters to capture required data

### Performance Considerations

- Files are processed in parallel using Rayon
- Binary files are detected and skipped early (`is_probably_binary()`)
- Results are collected in a `BTreeMap` for deterministic ordering
- `max_results` limit prevents unbounded memory growth

### Deterministic Output

The system enforces determinism for testing:
- Files sorted by path before processing
- Results keyed by `(path, start_line)` in `BTreeMap`
- Environment variables set: `NO_COLOR=1`, `TZ=UTC`

### Gotchas

1. **Regex Delimiters**: Predicates must use `/pattern/` syntax, not bare strings
2. **Capture Naming**: Language adapters must use specific capture names (`callee_id`, `prop`, `attr`, `module`, `name`) for predicate filtering to work
3. **Argument Matching**: `Pred::Arg` is not yet implemented (always passes)
4. **Post-Capture Filter**: The `post_capture_filter()` hook exists but defaults to `true`—useful for language-specific validation logic

## Usage Examples

### Basic Call Search

Search for Axios HTTP calls:

```bash
ast-find \
  --within ./src \
  --lang js,ts \
  --query 'call(callee=/^axios\.(get|post)$/)'
```

### Import Detection

Find all requests module imports in Python:

```bash
ast-find \
  --within . \
  --lang py \
  --query 'import(module=/^requests$/)'
```

### Function Definition Search

Locate JWT verification functions:

```bash
ast-find \
  --within ./auth \
  --query 'def(name=/^verifyJwt$/)'
```

### Multiple Predicates

Search with multiple constraints:

```bash
ast-find \
  --query 'call(callee=/^fetch$/, arg=/api\//)'
```

### Context and Limits

Control output verbosity and size:

```bash
ast-find \
  --query 'call(callee=/^console\.log$/)' \
  --context 5 \
  --max-results 100
```
