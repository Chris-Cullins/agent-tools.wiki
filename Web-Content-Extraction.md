# Web Content Extraction

## Web Content Extraction (`web-get`)

## Overview

The `web-get` tool provides HTTP-based web content extraction with intelligent sanitization and Markdown conversion. It fetches web pages, extracts main content using Readability-inspired heuristics or CSS selectors, and converts the result to clean Markdown suitable for LLM consumption or documentation workflows.

**Core Responsibilities:**
- HTTP fetching with configurable size/timeout limits
- Character encoding detection and normalization
- Content extraction (heuristic or selector-based)
- HTML sanitization and Markdown conversion
- Bounded concurrency for batch processing
- Deterministic NDJSON output for agent integration

## Key Components

### `main.rs` — CLI & Orchestration

Entry point that handles argument parsing, URL collection (from args or stdin), and orchestrates concurrent processing using Tokio's `FuturesUnordered`.

**Key Structures:**
- `Opt`: CLI arguments (URLs, selector, max_bytes, timeout, keep_images, concurrency)
- `process_url()`: Error-boundary wrapper that catches failures and emits `Event::Error`
- `process_url_inner()`: Main processing pipeline (fetch → extract → convert)

**Flow:** Reads URLs → spawns tasks with bounded concurrency → processes each URL through the pipeline → emits NDJSON events.

### `fetch.rs` — HTTP Client & Resource Limits

Handles HTTP requests with strict size and timeout enforcement. Provides utilities for parsing human-readable duration/size strings.

**Key Types:**
- `FetchOptions`: Configuration (timeout, max_bytes, user_agent)
- `FetchResult`: Response data (url, final_url, content_type, body, truncated flag)

**Functions:**
- `fetch_url()`: Performs GET request with 10-redirect limit, enforces max_bytes by slicing response
- `parse_size()`: Converts strings like "10MB" to bytes (supports B/KB/MB/GB)
- `parse_duration()`: Converts strings like "15s" to `Duration` (supports s/m/h)

### `extract.rs` — Content Extraction

Implements a lightweight Readability-style algorithm to extract the main content from HTML documents.

**Key Types:**
- `ExtractOptions`: Configuration (optional CSS selector)
- `ExtractedContent`: Extracted metadata and main HTML (title, byline, canonical_url, main_html)

**Functions:**
- `extract_content()`: Main entry point, delegates to selector or heuristic extraction
- `extract_title()`: Tries `<title>` tag, then `og:title` meta tag
- `extract_byline()`: Tries `meta[name="author"]`, then class-based heuristics
- `extract_canonical()`: Extracts `<link rel="canonical">` and resolves to absolute URL
- `extract_by_selector()`: Finds elements matching CSS selector, returns the one with most text
- `extract_by_heuristic()`: Tries common content selectors (`article`, `main`, `.main-content`, etc.), falls back to `<body>` if none match

### `convert.rs` — Sanitization & Markdown Conversion

Sanitizes HTML using `ammonia`, converts to Markdown using `html2md`, and extracts all HTTP(S) links.

**Key Types:**
- `ConvertOptions`: Configuration (keep_images, base_url)
- `ConvertedContent`: Final output (markdown, links, blake3 hash)

**Functions:**
- `convert_to_markdown()`: Main entry point (sanitize → extract links → convert → hash)
- `sanitize_html()`: Configures `ammonia::Builder` with allowed tags/attributes, rewrites relative URLs to absolute
- `extract_links()`: Parses `<a href>` tags, resolves to absolute URLs, deduplicates and sorts
- `decode_to_utf8()`: Handles charset detection using `encoding_rs` or `chardetng`
- `parse_charset()`: Extracts charset from `Content-Type` header

## How It Works

### Processing Pipeline

Each URL flows through four stages:

```
1. FETCH (fetch.rs)
   ├─ HTTP GET with timeout/size limits
   ├─ Follow up to 10 redirects
   └─ Slice response if > max_bytes

2. EXTRACT (extract.rs)
   ├─ Decode bytes to UTF-8 (charset detection)
   ├─ Parse HTML with scraper
   ├─ Extract title, byline, canonical URL
   └─ Extract main content (selector or heuristic)

3. CONVERT (convert.rs)
   ├─ Sanitize HTML (ammonia)
   ├─ Extract all links
   ├─ Convert to Markdown (html2md)
   └─ Hash with blake3

4. OUTPUT (main.rs)
   └─ Emit Event::Document or Event::Error as NDJSON
```

### Concurrency Model

Uses `FuturesUnordered` with bounded concurrency:

```rust
while tasks.len() >= opt.concurrency {
    if let Some(result) = tasks.next().await {
        // Process completed task
    }
}
```

This ensures at most `--concurrency` tasks are in-flight, preventing resource exhaustion when processing thousands of URLs.

### Content Extraction Strategies

**Selector Mode** (`--selector "article, .post-content"`):
- Parses selector, finds all matching elements
- Returns the element with the most text content
- Fails if no matches found

**Heuristic Mode** (default):
- Tries candidates in order: `article`, `main`, `[role='main']`, `.main-content`, `.article-content`, `.post-content`, `#content`, `#main`
- Returns first element with >200 characters of text
- Falls back to `<body>` if no candidates match

### HTML Sanitization

Uses `ammonia` to strip dangerous tags/attributes while preserving structure:

**Allowed tags:**
- Text: `p`, `br`, `h1-h6`, `strong`, `em`, `u`, `s`, `code`, `pre`, `blockquote`
- Lists: `ul`, `ol`, `li`
- Links: `a` (with rewritten URLs)
- Tables: `table`, `thead`, `tbody`, `tr`, `th`, `td`
- Images: `img` (only if `--keep-images` is set)

**URL Rewriting:**
All relative URLs are resolved to absolute using the `base_url` (final URL after redirects).

### Character Encoding

Encoding detection follows a fallback chain:

1. Try charset from `Content-Type` header
2. Use `chardetng` detector to guess encoding
3. Decode with detected encoding to UTF-8

This handles pages with missing/incorrect charset declarations.

## Important Functions/Classes

### `process_url_inner()` (main.rs:94)

The core processing function. Returns `Event::Document` on success or propagates errors.

**Key behaviors:**
- Handles PDF responses specially (returns stub with hash, no text)
- Uses `blake3` for content hashing (deterministic, fast)
- Counts words by splitting Markdown on whitespace
- Media type defaults to `application/octet-stream` if unparseable

### `fetch_url()` (fetch.rs:30)

HTTP client wrapper with safety guarantees.

**Important details:**
- Uses `reqwest::redirect::Policy::limited(10)` to prevent redirect loops
- Timeout applies to entire request (connection + read)
- Truncation is indicated via `truncated` field, but does NOT error
- Returns final URL after redirects (critical for URL rewriting)

### `extract_by_heuristic()` (extract.rs:93)

Readability-lite implementation.

**Heuristic criteria:**
- >200 characters of text (prevents matching nav/footer)
- Prioritizes semantic tags (`article`, `main`) over class-based selectors
- Falls back to `<body>` rather than failing (ensures robustness)

**Limitations:**
- No scoring algorithm (unlike full Readability)
- No DOM manipulation to remove boilerplate
- Single-element extraction (no multi-section merging)

### `sanitize_html()` (convert.rs:27)

Security-critical sanitization.

**Key decisions:**
- `link_rel(None)` removes all `rel` attributes (prevents `rel="noopener"` issues)
- `url_relative(RewriteWithBase)` ensures all links are absolute
- Default whitelist is conservative (no `<script>`, `<style>`, `<iframe>`, etc.)
- Images are opt-in via `--keep-images` (reduces token usage for LLM workflows)

### `decode_to_utf8()` (convert.rs:68)

Robust encoding detection.

**Fallback logic:**
1. Trust `Content-Type` charset if present and valid
2. Use `chardetng::EncodingDetector` (Mozilla's detector, handles CJK well)
3. Always returns UTF-8 `String` (lossy conversion if necessary)

**Gotcha:** Some sites serve incorrect charset headers. The detector approach handles this gracefully.

## Developer Notes

### Gotchas & Edge Cases

**1. PDF Handling**
PDFs return a stub document with `text_md: ""` and `word_count: 0`. The hash is computed from the raw bytes. No text extraction is performed (see Roadmap for future work).

**2. Truncation Behavior**
If a response exceeds `--max-bytes`, the body is silently truncated. No error is raised, but the `truncated` field is set. Downstream processing continues normally, which may result in incomplete HTML.

**3. Selector Failures**
If `--selector` is provided but matches nothing, the tool emits `Event::Error`. Heuristic mode never errors (falls back to `<body>`).

**4. Link Extraction Timing**
Links are extracted from *sanitized* HTML, not original HTML. This means links in stripped tags (e.g., `<script>`) won't appear in the output.

**5. Concurrency vs. Rate Limiting**
High `--concurrency` can trigger rate limiting on some servers. Consider lowering concurrency or adding delays for batch workflows.

### Best Practices

**For Agent Workflows:**
- Use `--selector` when scraping known sites (faster, more accurate)
- Set `--max-bytes` conservatively (reduces memory usage)
- Always handle `Event::Error` in downstream processing
- Use `hash` field for deduplication/caching

**For Batch Processing:**
- Pipe URLs via stdin for large lists (avoids shell argument limits)
- Set `--concurrency` to 2-4x CPU cores for I/O-bound workloads
- Monitor `truncated` field in output if working with large pages

**For Debugging:**
- Check `final_url` in output (may differ from input after redirects)
- Verify `media_type` for unexpected content types
- Inspect `canonical_url` for duplicate detection

### Performance Characteristics

**Bottlenecks:**
- Network latency (dominant factor)
- HTML parsing (scraper is fast, but large DOMs can be slow)
- Markdown conversion (html2md is single-threaded)

**Memory Usage:**
- Bounded by `max_bytes * concurrency` for response bodies
- HTML parsing creates in-memory DOM (can be 2-3x body size)

**Optimizations:**
- Uses `bytes::Bytes` for zero-copy slicing
- Clones `Client` (cheap, uses Arc internally)
- Sorts links only once (avoids redundant work)

### Testing Strategy

**Unit Tests:**
- `parse_size()` and `parse_duration()` have test coverage (fetch.rs:95)
- Add tests for `extract_title()`, `extract_byline()` when modifying extraction logic

**Integration Tests:**
- Use `mockito` or `wiremock` to test HTTP edge cases (redirects, timeouts, charsets)
- Create fixtures for known HTML structures (Wikipedia, Medium, GitHub README)

**Manual Testing:**
```bash
# Test redirect handling
web-get "http://example.com" | jq '.final_url'

# Test charset detection
web-get "https://example.jp" | jq '.text_md' | head -20

# Test selector fallback
web-get "https://news.ycombinator.com" --selector ".nosuchclass" 2>&1
```

## Usage Examples

### Basic Fetch

```bash
web-get "https://en.wikipedia.org/wiki/Rust_(programming_language)"
```

Output:
```json
{"type":"document","url":"https://en.wikipedia.org/wiki/Rust_(programming_language)","title":"Rust (programming language) - Wikipedia","byline":null,"text_md":"# Rust (programming language)\n\nRust is a multi-paradigm...","word_count":4523,"links":["https://www.rust-lang.org/","..."],"canonical_url":"https://en.wikipedia.org/wiki/Rust_(programming_language)","media_type":"text/html","hash":"abc123..."}
```

### Batch Processing from Stdin

```bash
cat << EOF | web-get --concurrency 4
https://docs.rs/tokio
https://docs.rs/reqwest
https://docs.rs/scraper
EOF
```

### Extract with CSS Selector

```bash
web-get "https://blog.example.com/post/123" --selector "article.post, .entry-content"
```

### Keep Images for Documentation

```bash
web-get "https://github.com/foo/bar/README.md" --keep-images | \
  jq -r '.text_md' > README_snapshot.md
```

### Error Handling in Scripts

```bash
web-get "https://invalid.example.com" | \
  jq -r 'if .type == "error" then "FAIL: " + .message else .title end'
```

### Combine with `ast-find` for Doc Retrieval

```bash
# Find all doc URLs in codebase comments
ast-find --lang rs --query 'comment(/https?:\/\//)' | \
  jq -r '.excerpt' | grep -oP 'https?://[^\s]+' | \
  web-get --selector "article, main" > docs_snapshot.ndjson
```

### Resource Limits

```bash
# Fetch large pages with timeout
web-get "https://example.com/huge-page" --max-bytes 5MB --timeout 30s

# Low concurrency for rate-limited APIs
cat api_docs_urls.txt | web-get --concurrency 2
```

---

**Related Documentation:**
- [AGENTS.md](../AGENTS.md) — Complete usage guide for AI agents
- [agent_tools_ast-find_web-get_blueprint.md](../agent_tools_ast-find_web-get_blueprint.md) — Implementation blueprint
- [Event Types](crates/common/src/lib.rs:10) — Shared NDJSON event schema
