# Language Adapters

## Overview

The Language Adapters subsystem provides a pluggable architecture for translating high-level DSL queries into Tree-sitter syntax queries across multiple programming languages. Each adapter encapsulates language-specific Tree-sitter grammar knowledge, enabling the AST search engine to support Python, JavaScript/TypeScript, and C# with a unified interface.

**Core Responsibilities:**
- Compile DSL expressions (`call`, `import`, `def`) into Tree-sitter query strings
- Provide language identification and file extension mapping
- Enable post-capture filtering for language-specific match refinement
- Abstract away Tree-sitter grammar differences between languages

## Key Components

### Core Trait: `LangAdapter` (`adapter.rs`)

The `LangAdapter` trait defines the contract all language adapters must implement:

```rust
pub trait LangAdapter: Send + Sync {
    fn name(&self) -> &'static str;
    fn language(&self) -> tree_sitter::Language;
    fn compile(&self, expr: &Expr) -> Result<Vec<tree_sitter::Query>>;
    fn post_capture_filter(&self, _caps: &CaptureBundle) -> bool { true }
}
```

**Key Methods:**
- `name()`: Returns language identifier ("python", "javascript", etc.)
- `language()`: Provides Tree-sitter language grammar object
- `compile()`: Translates DSL `Expr` into one or more Tree-sitter queries
- `post_capture_filter()`: Optional hook for filtering matches after capture (defaults to accepting all)

### Language Registry (`languages/mod.rs`)

Provides centralized language management through:

- **`LangId` enum**: Type-safe language identifiers
- **`LANG_BY_EXT`**: Compile-time perfect hash map (`phf`) mapping file extensions to languages
- **`get_adapter()`**: Factory function returning `Arc<dyn LangAdapter>` for a given language
- **`parse_lang_list()`**: Parses comma-separated language specifications (e.g., `"py,ts,js"`)

**Supported Extensions:**
```rust
"js|jsx" → JavaScript
"ts|tsx" → TypeScript  
"py"     → Python
"cs|csx" → C#
```

### Language Implementations

#### `PythonAdapter` (`languages/python.rs`)

Handles Python syntax patterns:
- **Calls**: Matches both `identifier()` and `object.attribute()` patterns
- **Imports**: Captures `import module` and `from module import ...`
- **Definitions**: Matches `function_definition` and `class_definition`

#### `JavaScriptAdapter` & `TypeScriptAdapter` (`languages/javascript.rs`)

Share identical query logic (TypeScript uses same AST structure):
- **Calls**: Handles `identifier()` and member expressions `obj.prop()`
- **Imports**: Matches ES6 `import` statements
- **Definitions**: Captures function declarations and arrow function assignments

#### `CSharpAdapter` (`languages/csharp.rs`)

Most complex adapter due to C# syntax diversity:
- **Calls**: Handles invocations, generic methods, member access, and null-conditional operators (`?.`)
- **Imports**: Matches `using` directives
- **Definitions**: Captures classes, structs, interfaces, records, enums, methods, constructors, and local functions

## How It Works

### Query Compilation Flow

1. **DSL Parsing**: User query (`call(callee=/^axios\.get$/)`) is parsed into `Expr` structure (see `dsl.rs`)
2. **Adapter Selection**: File extension maps to `LangId`, which retrieves appropriate adapter via `get_adapter()`
3. **Query Generation**: Adapter's `compile()` method pattern-matches on `Expr::kind` and returns Tree-sitter query strings
4. **Execution**: `processor.rs` runs compiled queries against parsed AST
5. **Filtering**: Captures populate `CaptureBundle`, which passes through `post_capture_filter()` and DSL predicate checks

### CaptureBundle Structure

Acts as a named capture registry for Tree-sitter matches:

```rust
pub struct CaptureBundle {
    pub texts: HashMap<String, String>,
}
```

**Common Capture Names:**
- `@callee_id`: Function/method name being called
- `@obj`: Object in member expression
- `@prop`/`@attr`: Property/attribute name
- `@module`: Import module path
- `@name`: Definition name

## Important Classes and Functions

### `compile(&self, expr: &Expr) -> Result<Vec<tree_sitter::Query>>`

**Location:** All adapter implementations  
**Purpose:** Translates DSL expression into Tree-sitter query syntax

**Example (Python calls):**
```rust
Kind::Call => {
    r#"
    (call
      function: (identifier) @callee_id
    ) @call

    (call
      function: (attribute
        object: (_) @obj
        attribute: (identifier) @attr
      )
    ) @call
    "#
}
```

Returns `Vec<Query>` to allow multi-pattern matching in a single pass.

### `process_file()` (`processor.rs:15`)

**Signature:** `fn process_file(adapter: &dyn LangAdapter, path: &Path, expr: &Expr, context_lines: u32) -> Result<Vec<Event>>`

**Workflow:**
1. Read file and skip if binary
2. Parse with Tree-sitter using adapter's language grammar
3. Compile DSL expression to Tree-sitter queries
4. Execute queries and collect matches
5. For each match:
   - Build `CaptureBundle` from query captures
   - Apply `post_capture_filter()`
   - Apply DSL predicates (`apply_predicates()`)
   - Extract position and context
   - Emit `Event::Match` with captures as JSON

### `apply_predicates()` (`processor.rs:100`)

Maps DSL predicates to capture names and validates matches:

```rust
Pred::Callee(re) => bundle.get("callee_id").map(|t| re.is_match(t))
    || bundle.get("prop").map(|t| re.is_match(t))
```

All predicates must match (AND logic) for result to be included.

## Developer Notes

### Adding a New Language

1. **Create adapter file** in `languages/`:
   ```rust
   pub struct NewLangAdapter;
   impl LangAdapter for NewLangAdapter { ... }
   ```

2. **Add `LangId` variant**:
   ```rust
   pub enum LangId {
       NewLang,
   }
   ```

3. **Register in `LANG_BY_EXT`** phf map

4. **Update `get_adapter()`** match statement

5. **Implement Tree-sitter queries** for `Call`, `Import`, `Def` kinds

### Gotchas

- **Regex escaping**: Tree-sitter query patterns use S-expressions, not regex. Adapters must know exact AST node names from grammar (e.g., `call_expression` vs `invocation_expression`).

- **Capture name conventions**: The system expects specific names (`@callee_id`, `@prop`, `@module`, `@name`). Deviating breaks predicate matching in `processor.rs`.

- **Multiple patterns per kind**: Use multi-pattern queries to handle syntax variations (e.g., C# generic vs non-generic invocations) rather than multiple `Query` objects.

- **TypeScript sharing**: `TypeScriptAdapter` currently duplicates JavaScript logic. If grammars diverge (TSX-specific patterns), implement separate queries.

- **Binary detection**: `is_probably_binary()` check happens before parsing. Ensure large generated files don't waste parse time.

### Best Practices

- **Test with real codebases**: Tree-sitter grammars vary. Validate queries against actual source files, not just documentation.

- **Use `(_)` wildcard judiciously**: Helps match any node type but can over-capture. Prefer specific node names when possible.

- **Leverage context lines**: The `context_lines` parameter in `process_file()` controls excerpt size. Useful for showing surrounding code.

- **Thread safety**: All adapters are `Send + Sync` and typically zero-sized structs. Safe for concurrent use via `Arc<dyn LangAdapter>`.

## Usage Examples

### Querying JavaScript Calls

```rust
use ast_find::languages::{LangId, get_adapter};
use ast_find::dsl::parse_query;

let adapter = get_adapter(LangId::JavaScript);
let expr = parse_query("call(callee=/^fetch$/)")?;
let queries = adapter.compile(&expr)?;

// queries[0] contains Tree-sitter query matching fetch() calls
```

### File Extension Lookup

```rust
use ast_find::languages::LANG_BY_EXT;

if let Some(&lang_id) = LANG_BY_EXT.get("tsx") {
    // lang_id == LangId::TypeScript
}
```

### Custom Post-Capture Filter

```rust
impl LangAdapter for CustomAdapter {
    fn post_capture_filter(&self, caps: &CaptureBundle) -> bool {
        // Example: Only include calls to methods starting with "test"
        caps.get("callee_id")
            .map(|name| name.starts_with("test"))
            .unwrap_or(false)
    }
}
```

### Parsing Language Lists

```rust
use ast_find::languages::parse_lang_list;

let langs = parse_lang_list("py,ts,c#");
// Returns: [LangId::Python, LangId::TypeScript, LangId::CSharp]
```
