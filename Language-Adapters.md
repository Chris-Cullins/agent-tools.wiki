# Language Adapters

## Overview

The Language Adapters subsystem provides a pluggable architecture for translating domain-specific query language (DSL) expressions into Tree-sitter queries across multiple programming languages. This system enables structure-aware code search by abstracting language-specific syntax differences behind a common interface.

**Core Responsibilities:**
- Translate DSL queries (`call`, `import`, `def`) into Tree-sitter query syntax
- Provide language-specific Tree-sitter grammar bindings
- Support filtering and validation of syntax tree matches
- Map file extensions to language adapters
- Handle language-specific AST node patterns

## Key Components

### Core Trait & Types

**`adapter.rs`** - Defines the adapter interface
- `LangAdapter` trait: Core abstraction for language-specific query compilation
- `CaptureBundle`: Container for Tree-sitter capture groups with convenient access methods
- Post-capture filtering hook for language-specific match validation

**`languages/mod.rs`** - Adapter registry and discovery
- `LangId` enum: Type-safe language identifiers
- `LANG_BY_EXT`: Static extension-to-language mapping (PHF map)
- `get_adapter()`: Factory function returning trait objects
- `parse_lang_list()`: CLI input parser for language specifications

### Language Implementations

Each adapter (`python.rs`, `javascript.rs`, `rust.rs`, `go.rs`, `java.rs`, `csharp.rs`) follows the same pattern:
- Implements `LangAdapter` trait
- Provides Tree-sitter grammar binding via `language()` method
- Maps DSL `Kind` variants to language-specific Tree-sitter query patterns
- Handles syntax variations (e.g., method calls vs. free function calls)

### Supporting Modules

**`dsl.rs`** - Query language definition
- `Expr`: AST for boolean combinations of queries (`And`, `Or`, `Not`, `Node`)
- `Kind`: Query types (`Call`, `Import`, `Def`)
- `Pred`: Predicates with regex patterns (`Callee`, `Name`, `Module`, `Prop`, `Arg`, `Text`)
- Parser for query strings with regex and combinator support

**`processor.rs`** - Query execution engine
- `process_file()`: Entry point for running queries against files
- `EvalContext`: Evaluation context with caching and universe computation
- Predicate application and capture bundle validation
- Result deduplication via chunk IDs

## How It Works

### Adapter Registration Flow

```
File extension (.py, .rs, .ts) 
    ↓
LANG_BY_EXT lookup
    ↓
LangId enum variant
    ↓
get_adapter() factory
    ↓
Arc<dyn LangAdapter> instance
```

### Query Compilation Pipeline

1. **DSL Parsing** (`dsl.rs`): User query string → `Expr` AST
   ```
   "call(callee=/^axios\.get$/)" 
       → Expr::Node { kind: Call, preds: [Callee(regex)] }
   ```

2. **Adapter Compilation** (`LangAdapter::compile()`): `Expr` → Tree-sitter `Query`
   - Matches `Kind` to language-specific node patterns
   - Returns one or more Tree-sitter query objects
   - Handles multiple patterns per kind (e.g., identifier calls vs. member calls)

3. **Query Execution** (`processor.rs`): Tree-sitter query → filtered matches
   - Runs compiled queries against syntax tree
   - Collects captures into `CaptureBundle`
   - Applies DSL predicates (regex matching on captures)
   - Invokes `post_capture_filter()` hook
   - Deduplicates by chunk ID

### Boolean Expression Evaluation

The processor uses set-based evaluation with caching:

- **Universe Computation**: All `Node` expressions evaluated first to establish the universal set
- **And**: Set intersection of child results
- **Or**: Set union of child results  
- **Not**: Complement relative to universe
- **Caching**: Expression results memoized by pointer address

## Important Functions/Classes

### `LangAdapter::compile()`

Translates DSL expressions into Tree-sitter queries. Must handle language-specific syntax variations.

**Pattern**: Match on `Expr::Node { kind, .. }`, return query strings for that kind.

**Example** (JavaScript calls):
```rust
Kind::Call => {
    r#"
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
}
```

**Key Considerations**:
- Return multiple query patterns to handle syntax variations
- Use consistent capture names across languages (`@callee_id`, `@prop`, `@obj`, `@module`, `@name`)
- Composite expressions (`And`/`Or`/`Not`) handled by processor, not adapters

### `CaptureBundle`

Wrapper around `HashMap<String, String>` for Tree-sitter captures.

**Special Keys**:
- `__node_text`: Full node text stored automatically for `text=` predicates
- Standard captures: `callee_id`, `prop`, `obj`, `attr`, `module`, `name`

**Methods**:
- `insert(key, value)`: Add capture (auto-converts to String)
- `get(key) -> Option<&str>`: Retrieve capture text

### `process_file()`

Main entry point for query execution.

```rust
pub fn process_file(
    adapter: &dyn LangAdapter,
    path: &Path,
    expr: &Expr,
    context_lines: u32,
) -> Result<Vec<MatchRecord>>
```

**Flow**:
1. Read file, check for binary content
2. Parse with Tree-sitter
3. Build `EvalContext` with caches
4. Compute universe (all Node matches)
5. Evaluate expression recursively
6. Return deduplicated records

### `apply_predicates()`

Matches DSL predicates against capture bundles.

**Special Cases**:
- `Pred::Callee`: Checks both `callee_id` and `prop` captures
- `Pred::Text`: Matches against `__node_text` (full node content, multiline-aware)
- `Pred::Arg`: Currently stub (returns true)

## Developer Notes

### Adding a New Language

1. **Create adapter file**: `crates/ast-find/src/languages/your_lang.rs`
   ```rust
   pub struct YourLangAdapter;
   
   impl LangAdapter for YourLangAdapter {
       fn name(&self) -> &'static str { "your_lang" }
       fn language(&self) -> tree_sitter::Language {
           tree_sitter_your_lang::language()
       }
       fn compile(&self, expr: &Expr) -> Result<Vec<tree_sitter::Query>> {
           // Map Kind to query patterns
       }
   }
   ```

2. **Add to registry** (`languages/mod.rs`):
   - Export adapter in module declaration
   - Add `LangId` variant
   - Add extensions to `LANG_BY_EXT`
   - Add case to `get_adapter()`
   - Add aliases to `parse_lang_list()`

3. **Add dependency** (`Cargo.toml`):
   ```toml
   tree-sitter-your-lang = "x.y.z"
   ```

### Capture Naming Conventions

Use these standard names for cross-language consistency:

| Capture | Purpose | Example |
|---------|---------|---------|
| `@callee_id` | Identifier being called | `foo()` → "foo" |
| `@prop` | Property/method name | `obj.method()` → "method" |
| `@obj` | Object/receiver | `obj.method()` → "obj" |
| `@attr` | Attribute (Python) | `obj.attr` → "attr" |
| `@module` | Import module | `import foo` → "foo" |
| `@name` | Definition name | `def foo():` → "foo" |

### Gotchas

**Composite Expressions**: Adapters should return `anyhow::bail!("Composite expressions are handled in the processor")` for non-`Node` variants. The processor handles `And`/`Or`/`Not`.

**Multi-line Text Predicates**: The `text=` predicate uses `__node_text` which contains the full node content. Regex must be compiled with `dot_matches_new_line(true)` (handled in `dsl.rs:build_regex()`).

**Query Multiplicity**: Return multiple queries in the `Vec` when a kind has several syntax forms. Don't try to combine with alternation if capture names differ.

**Caching**: `EvalContext` caches both compiled queries (`query_cache`) and match results (`node_cache`) by expression pointer. This is safe because expressions are immutable after parsing.

**Universe Semantics**: `Not` expressions require computing the "universe" of all positive matches first. The universe is the union of all `Node` expressions in the query tree.

## Usage Examples

### Basic Adapter Usage

```rust
use ast_find::languages::{LangId, get_adapter};
use ast_find::dsl::parse_query;
use ast_find::processor::process_file;
use std::path::Path;

// Get adapter by extension
let lang_id = LangId::Python;
let adapter = get_adapter(lang_id);

// Parse query
let expr = parse_query("call(callee=/^requests\\.get$/)")?;

// Process file
let matches = process_file(
    adapter.as_ref(),
    Path::new("example.py"),
    &expr,
    2  // context lines
)?;

for m in matches {
    println!("Match at {}:{}", m.path, m.start_line);
}
```

### Extension-Based Lookup

```rust
use ast_find::languages::LANG_BY_EXT;

if let Some(lang_id) = LANG_BY_EXT.get("ts") {
    let adapter = get_adapter(*lang_id);
    // Use adapter...
}
```

### Custom Post-Capture Filter

```rust
impl LangAdapter for CustomAdapter {
    // ... other methods ...
    
    fn post_capture_filter(&self, caps: &CaptureBundle) -> bool {
        // Reject captures with specific patterns
        if let Some(name) = caps.get("name") {
            return !name.starts_with("test_");
        }
        true
    }
}
```

### Complex Query Example

```rust
// Find axios GET calls with Authorization headers, excluding test files
let expr = parse_query(
    "and(call(text=/axios\\.get\\(.*Authorization/), not(def(name=/^test/)))"
)?;

let matches = process_file(&adapter, path, &expr, 3)?;
```
