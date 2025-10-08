# SDK Integration Layer

The SDK Integration Layer provides a plug-and-play bridge between the Rust-based command-line tools (`ast-find` and `web-get`) and the Claude Agent SDK, enabling AI agents to perform structure-aware code search and web content retrieval through the Model Context Protocol (MCP).

## Overview

This layer transforms two specialized CLI tools into MCP-compatible agent tools that Claude can invoke during conversations. It handles process spawning, NDJSON parsing, error handling, and response formatting—allowing agents to search codebases and fetch web content without manual command-line intervention.

**Key Responsibilities:**
- Expose `ast-find` and `web-get` as MCP tools via the Claude Agent SDK
- Spawn child processes and manage stdin/stdout/stderr streams
- Parse NDJSON output from CLI tools into structured TypeScript types
- Format search results and web documents as Markdown for Claude's consumption
- Provide type-safe parameter validation using Zod schemas
- Handle errors gracefully and surface them to the agent

## Key Components

### `sdk/src/index.ts`

The main entry point defining the MCP server, tool schemas, and CLI integration logic.

**Core Exports:**
- `createAgentToolsServer()`: Factory function returning a configured MCP server with both tools
- `AgentToolEvent` types: TypeScript interfaces matching Rust NDJSON output (`MatchEvent`, `DocumentEvent`, `ErrorEvent`)
- `execCommand()`: Low-level process spawning and NDJSON parsing
- `formatMatchEvents()` / `formatDocumentEvents()`: Markdown formatters for Claude

### `sdk/example.ts`

Demonstration code showing three usage patterns: code search, documentation retrieval, and combined workflows. Serves as both integration test and developer reference.

### `sdk/package.json`

Package manifest declaring peer dependencies (`@anthropic-ai/claude-agent-sdk`, `zod`) and build configuration. Consumers must provide these dependencies to avoid version conflicts.

### CLI Binaries

The integration assumes `ast-find` and `web-get` are installed via `install.sh` and available in `$PATH`. Custom paths can be specified via `createAgentToolsServer({ astFindPath, webGetPath })`.

## How It Works

### Tool Registration Flow

1. **Server Creation**: `createAgentToolsServer()` constructs an MCP server with two tools:
   - `ast_find`: Wraps the `ast-find` CLI for AST-based code search
   - `web_get`: Wraps the `web-get` CLI for web content extraction

2. **Schema Definition**: Each tool defines a Zod schema for parameters:
   - `ast_find`: `query`, `languages`, `directory`, `maxResults`, `context`
   - `web_get`: `urls`, `selector`, `maxBytes`, `timeout`, `concurrency`, `keepImages`

3. **Agent Invocation**: When Claude decides to use a tool:
   - SDK validates parameters against the Zod schema
   - Tool handler constructs CLI arguments from validated params
   - `execCommand()` spawns the child process with `spawn()`
   - NDJSON output is accumulated and parsed line-by-line
   - Formatter converts structured events into Markdown
   - Result is returned to Claude for interpretation

### Process Lifecycle

```typescript
execCommand(command, args, stdin?) → Promise<AgentToolEvent[]>
  ├─ spawn(command, args, { stdio: ["pipe", "pipe", "pipe"] })
  ├─ Write stdin (if provided, e.g., URL list for web-get)
  ├─ Accumulate stdout/stderr
  ├─ On close:
  │   ├─ Exit code ≠ 0 → Reject with stderr
  │   └─ Exit code = 0 → Parse NDJSON lines → Resolve
  └─ On error (e.g., ENOENT) → Reject
```

**Error Handling:**
- Non-zero exit codes surface stderr to Claude as error text
- JSON parse failures include the raw line in the error message
- Missing binaries (`ENOENT`) suggest installation via `install.sh`

### Output Formatting

Both formatters produce Markdown sections designed for Claude's context:

**`formatMatchEvents()` Output:**
```markdown
# Code Search Results (5 matches)

## src/api.ts:42

**Language:** typescript
**Call:** `axios.get`

```typescript
const data = await axios.get(url);
```

---
```

**`formatDocumentEvents()` Output:**
```markdown
# Web Content (1 documents)

## API Documentation

**URL:** https://example.com/docs
**Word Count:** 1234

---

[Markdown content from web-get]

### Links (15)
- https://example.com/guide
...
```

## Important Functions

### `createAgentToolsServer(options?)`

Factory function returning a configured MCP server instance.

**Parameters:**
- `options.astFindPath` (optional): Custom path to `ast-find` binary (default: `"ast-find"`)
- `options.webGetPath` (optional): Custom path to `web-get` binary (default: `"web-get"`)

**Returns:** MCP server object for use in `query()` options

**Example:**
```typescript
const server = createAgentToolsServer({
  astFindPath: "/opt/bin/ast-find",
  webGetPath: "/opt/bin/web-get"
});
```

### `execCommand(command, args, stdin?)`

Spawns a child process and parses its NDJSON output into typed events.

**Parameters:**
- `command`: Binary name or path
- `args`: Array of CLI arguments
- `stdin` (optional): String to write to process stdin

**Returns:** `Promise<AgentToolEvent[]>` — parsed NDJSON lines

**Error Cases:**
- Process exits non-zero → Rejects with stderr
- ENOENT (binary not found) → Rejects with spawn error
- Invalid NDJSON → Rejects with parse error

**Implementation Notes:**
- Buffers all stdout before parsing (assumes finite output)
- Uses `split("\n")` and `JSON.parse()` per line
- Filters empty lines before parsing

### `formatMatchEvents(events)` / `formatDocumentEvents(events)`

Transform structured CLI output into Markdown suitable for Claude.

**Parameters:**
- `events`: Array of `AgentToolEvent` (may include errors)

**Returns:** Formatted Markdown string

**Behavior:**
- Separates matches/documents from errors
- Groups errors into a dedicated section
- Returns `"No matches found."` / `"No documents retrieved."` for empty results
- Limits link lists to 20 entries with overflow indicator

## Developer Notes

### Prerequisites

1. **Binary Installation**: CLI tools must be installed before SDK use:
   ```bash
   ./install.sh --prefix /usr/local
   ```

2. **Peer Dependencies**: Consumers must install:
   ```bash
   npm install @anthropic-ai/claude-agent-sdk zod
   ```

### Tool Naming Convention

MCP tools exposed to Claude follow the pattern:
```
mcp__<server-name>__<tool-name>
```

For this server:
- `mcp__agent-tools__ast_find`
- `mcp__agent-tools__web_get`

Specify these in `allowedTools` when calling `query()`.

### Context Size Management

**ast-find:**
- Default `maxResults: 100` limits output size
- `context: 2` controls lines before/after each match
- Large codebases may produce substantial output—adjust limits based on token budget

**web-get:**
- Default `maxBytes: "10MB"` prevents oversized responses
- Multiple URLs accumulate in context—consider `concurrency` and `timeout` for batch operations
- Markdown conversion expands HTML—monitor actual token usage

### Language Support

`ast-find` supports:
- JavaScript (`.js`, `.jsx`)
- TypeScript (`.ts`, `.tsx`)
- Python (`.py`)
- C# (`.cs`, `.csx`)

Specify via `languages` parameter: `"js,ts,py,cs"` (comma-separated, no spaces).

### Query DSL Reference

The `query` parameter for `ast_find` uses a custom DSL compiled into Tree-sitter queries:

| Pattern | Example | Matches |
|---------|---------|---------|
| `call(callee=/regex/)` | `call(callee=/^fetch$/)` | Function calls |
| `call(prop=/regex/)` | `call(prop=/^get$/)` | Method calls on objects |
| `import(module=/regex/)` | `import(module=/^axios$/)` | Import statements |
| `def(name=/regex/)` | `def(name=/^handle/)` | Function/class definitions |

**Regex Notes:**
- Always use forward-slash delimiters: `/pattern/`
- Anchors (`^`, `) recommended for precision
- Alternation: `/(get|post|put)/`

### Error Surface Area

Common failure modes:

1. **Binary Not Found**: Verify installation and `$PATH`
   ```
   Error running ast-find: Failed to spawn ast-find: ENOENT
   ```

2. **Invalid Query Syntax**: DSL parsing errors surface from Rust
   ```
   Error running ast-find: ast-find exited with code 1:
   Error: Invalid query: expected '(' at position 5
   ```

3. **Network Failures**: `web-get` HTTP errors include status codes
   ```
   Error running web-get: E_FETCH: HTTP 404 (https://example.com/missing)
   ```

4. **Timeout Exceeded**: Increase `timeout` parameter for slow endpoints

### Type Safety

All CLI output conforms to `AgentToolEvent` discriminated union:
- `type: "match"` → `MatchEvent` with `capture` object
- `type: "document"` → `DocumentEvent` with `text_md`, `links`, etc.
- `type: "error"` → `ErrorEvent` with `code`, `message`, `path_or_url`

TypeScript enforces exhaustive handling via discriminated unions.

## Usage Examples

### Example 1: Find Deprecated API Calls

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";
import createAgentToolsServer from "@agent-tools/claude-sdk";

const agentTools = createAgentToolsServer();

async function* findDeprecated() {
  yield {
    role: "user" as const,
    content: "Find all calls to functions starting with 'legacy' in src/"
  };
}

for await (const message of query({
  prompt: findDeprecated(),
  options: {
    mcpServers: { "agent-tools": agentTools },
    allowedTools: ["mcp__agent-tools__ast_find"],
    maxTurns: 5
  }
})) {
  if (message.type === "text") {
    console.log(message.text);
  }
}
```

**Expected Tool Invocation:**
```json
{
  "name": "ast_find",
  "input": {
    "query": "call(callee=/^legacy/)",
    "directory": "src",
    "languages": "js,ts",
    "maxResults": 100,
    "context": 2
  }
}
```

### Example 2: Fetch Migration Documentation

```typescript
async function* fetchDocs() {
  yield {
    role: "user" as const,
    content: "Get the migration guide from https://docs.example.com/v2-migration"
  };
}

for await (const message of query({
  prompt: fetchDocs(),
  options: {
    mcpServers: { "agent-tools": agentTools },
    allowedTools: ["mcp__agent-tools__web_get"],
    maxTurns: 3
  }
})) {
  if (message.type === "text") {
    console.log(message.text);
  }
}
```

**Expected Tool Invocation:**
```json
{
  "name": "web_get",
  "input": {
    "urls": ["https://docs.example.com/v2-migration"],
    "maxBytes": "10MB",
    "timeout": "15s",
    "concurrency": 6,
    "keepImages": false
  }
}
```

### Example 3: Combined Workflow

```typescript
async function* migrateAPI() {
  yield {
    role: "user" as const,
    content: `Find all axios calls in src/, fetch the latest Fetch API guide 
    from MDN, and suggest migration steps.`
  };
}

for await (const message of query({
  prompt: migrateAPI(),
  options: {
    mcpServers: { "agent-tools": agentTools },
    allowedTools: [
      "mcp__agent-tools__ast_find",
      "mcp__agent-tools__web_get"
    ],
    maxTurns: 10
  }
})) {
  console.log(message);
}
```

Claude will autonomously:
1. Invoke `ast_find` with `call(prop=/^(get|post)$/)`
2. Invoke `web_get` for MDN documentation URL
3. Synthesize migration recommendations from both tool results

### Example 4: Custom Binary Paths (CI/Docker)

```typescript
const agentTools = createAgentToolsServer({
  astFindPath: "/app/bin/ast-find",
  webGetPath: "/app/bin/web-get"
});
```

Useful in containerized environments where binaries are installed to non-standard locations.

---

**Related Documentation:**
- [CLI Tools Overview](./CLI-Tools.md) — `ast-find` and `web-get` architecture
- [Query DSL Reference](./Query-DSL.md) — DSL syntax and examples
- [Claude Agent SDK Docs](https://docs.claude.com/en/api/agent-sdk) — SDK fundamentals
