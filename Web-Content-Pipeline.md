# Web Content Pipeline

## Overview

The Web Content Pipeline is a high-performance, concurrent system for fetching web pages, extracting their main content, and converting them to clean Markdown. Built as the `web-get` tool, it processes URLs through a three-stage pipeline: **fetch** → **extract** → **convert**, outputting structured NDJSON events for downstream consumption.

**Primary responsibilities:**
- Fetch HTML content from URLs with configurable timeouts and size limits
- Extract meaningful content using CSS selectors or readability heuristics
- Convert sanitized HTML to Markdown with link extraction
- Handle character encoding detection and PDF stubs
- Process multiple URLs concurrently with bounded parallelism

## Key Components

### Core Modules

| Module | Path | Responsibility |
|--------|------|----------------|
| **Main** | `crates/web-get/src/main.rs` | CLI orchestration, concurrency control, event emission |
| **Fetch** | `crates/web-get/src/fetch.rs` | HTTP client operations, size/timeout enforcement |
| **Extract** | `crates/web-get/src/extract.rs` | Content extraction via selectors or heuristics |
| **Convert** | `crates/web-get/src/convert.rs` | HTML sanitization, Markdown conversion, link extraction |
| **Common** | `crates/common/src/lib.rs` | Shared `Event` types and NDJSON output |

### Data Flow

```
URLs (args/stdin) → Concurrent Tasks → [Fetch → Extract → Convert] → Event::Document → NDJSON
                                                                    ↓ (on error)
                                                                Event::Error
```

## How It Works

### 1. URL Collection and Concurrency (`main.rs`)

The tool accepts URLs via command-line arguments or stdin (one per line). It spawns async tasks using `FuturesUnordered` with bounded concurrency:

```rust
while tasks.len() >= opt.concurrency {
    if let Some(result) = tasks.next().await {
        let event = result??;
        write_ndjson(&event)?;
    }
}
```

Default concurrency is **6** parallel requests. Each task is independent and produces exactly one `Event`.

### 2. Fetch Stage (`fetch.rs`)

**Responsibilities:**
- Execute HTTP GET with custom user agent (`web-get/0.1`)
- Follow up to 10 redirects (configured in `reqwest::Client`)
- Enforce timeout (default: 15s) and max response size (default: 10MB)
- Track whether response was truncated

**Implementation details:**
- Reads entire response into `Bytes` buffer via `resp.bytes().await`
- Truncates after download if `body.len() > max_bytes` (does not stream)
- Returns `FetchResult` with original URL, final URL (after redirects), content type, and body

**Parser utilities:**
- `parse_size()`: Converts `"10MB"` → `10485760` (supports KB/MB/GB)
- `parse_duration()`: Converts `"15s"` → `Duration::from_secs(15)` (supports s/m/h)

### 3. Extract Stage (`extract.rs`)

**Two extraction modes:**

#### Manual Selector (Priority)
When `--selector` is provided, finds all matching elements and selects the one with the most text:

```rust
fn extract_by_selector(document: &Html, selector_str: &str) -> Result<String> {
    let selector = Selector::parse(selector_str)?;
    let mut best_el = None;
    let mut best_len = 0;
    
    for el in document.select(&selector) {
        let len = el.text().collect::<String>().trim().len();
        if len > best_len {
            best_len = len;
            best_el = Some(el);
        }
    }
    // Returns el.html()
}
```

#### Heuristic Mode (Fallback)
Tries common content container selectors in order:
1. `article`
2. `main`
3. `[role='main']`
4. `.main-content`, `.article-content`, `.post-content`
5. `#content`, `#main`
6. `body` (last resort)

Requires minimum 200 characters of text to accept a match.

**Metadata extraction:**
- **Title**: `<title>` tag, fallback to `<meta property="og:title">`
- **Byline**: `<meta name="author">`, fallback to elements with `class*="author"` or `class*="byline"`
- **Canonical URL**: `<link rel="canonical">`, resolved to absolute URL

### 4. Convert Stage (`convert.rs`)

#### HTML Sanitization (`sanitize_html`)
Uses `ammonia` crate to strip unsafe tags/attributes. Allowed tags:
- **Structure**: `p`, `br`, `h1`-`h6`, `blockquote`, `pre`
- **Formatting**: `strong`, `em`, `u`, `s`, `code`
- **Lists**: `ul`, `ol`, `li`
- **Links/Tables**: `a`, `table`, `thead`, `tbody`, `tr`, `th`, `td`
- **Conditional**: `img` (only if `--keep-images`)

Rewrites relative URLs to absolute using `ammonia::UrlRelative::RewriteWithBase`.

#### Markdown Conversion
Delegates to `html2md::parse_html()` for HTML-to-Markdown transformation.

#### Link Extraction (`extract_links`)
- Parses sanitized HTML for `<a href>` tags
- Resolves relative URLs to absolute
- Filters to `http://` and `https://` schemes only
- Returns deduplicated, sorted list

#### Content Hashing
Generates BLAKE3 hash of final Markdown for deduplication/caching.

#### Character Encoding (`decode_to_utf8`)
1. Attempts charset from `Content-Type` header (via `parse_charset`)
2. Falls back to `chardetng::EncodingDetector` for auto-detection
3. Decodes using `encoding_rs` with detected charset

### 5. Event Emission

All results emit `Event::Document` to stdout as NDJSON:

```json
{
  "type": "document",
  "url": "https://final.url/after/redirects",
  "title": "Page Title",
  "byline": "Author Name",
  "text_md": "# Markdown content...",
  "word_count": 1234,
  "links": ["https://link1.com", "https://link2.com"],
  "canonical_url": "https://canonical.url",
  "media_type": "text/html",
  "hash": "blake3_hex_digest"
}
```

Errors produce `Event::Error` with code `"E_FETCH"` and formatted error message.

## Important Functions/Classes

### `process_url()` → `main.rs:79`
Error-handling wrapper that catches failures and converts them to `Event::Error`. Ensures every URL produces exactly one event.

### `process_url_inner()` → `main.rs:89`
Core pipeline orchestrator. Handles PDF special case (returns stub with empty `text_md`), otherwise sequences fetch → extract → convert operations.

### `FetchOptions` → `fetch.rs:7`
Configuration for HTTP requests:
- `timeout: Duration`
- `max_bytes: usize`
- `user_agent: String`

### `ExtractedContent` → `extract.rs:9`
Intermediate result containing:
- `title`, `byline`, `canonical_url`: Metadata
- `main_html`: Raw HTML of extracted content region

### `ConvertedContent` → `convert.rs:11`
Final pipeline output containing:
- `markdown`: Clean Markdown text
- `links`: Extracted absolute URLs
- `hash`: BLAKE3 content hash

### `Event::Document` → `common/src/lib.rs:10`
Primary output event with 9 fields. Note that `media_type` is always `"text/html"` for HTML pages, `"application/pdf"` for PDF stubs.

## Developer Notes

### Gotchas

1. **Truncation After Download**: The `max_bytes` limit is enforced **after** downloading the entire response. For large files, consider streaming or HEAD request checks.

2. **Selector Ambiguity**: When multiple elements match `--selector`, the tool picks the one with the most text content, not the first match.

3. **PDF Handling**: PDFs return a stub `Event::Document` with empty `text_md` and `word_count: 0`. The `hash` is computed from the raw PDF bytes, not the (empty) Markdown.

4. **Charset Detection Order**: Header charset takes priority over auto-detection. Malformed `Content-Type` headers fall back to `chardetng`.

5. **Concurrency Bound**: The concurrency limit applies to **in-flight requests**, not total URLs. If processing 100 URLs with `--concurrency 6`, at most 6 HTTP requests run simultaneously.

6. **Link Deduplication**: Extracted links are deduplicated and sorted. Anchors (`#fragments`) are preserved in URLs.

### Best Practices

- **Use Selectors for Structured Sites**: If you know the site structure (e.g., `article.main-content`), use `--selector` to avoid heuristic misses.

- **Adjust Timeouts for Slow Sites**: Default 15s timeout may be insufficient for large pages or slow servers. Use `--timeout 30s` or higher.

- **Batch Processing**: Feed URLs via stdin for large-scale scraping:
  ```bash
  cat urls.txt | web-get --concurrency 10 > output.ndjson
  ```

- **Monitor Truncation**: The `FetchResult.truncated` field (not exposed in events) indicates size-limited responses. Consider increasing `--max-bytes` if content seems incomplete.

- **Error Handling**: Always filter for `"type": "error"` in NDJSON output. Network failures, DNS errors, and selector mismatches all produce `Event::Error`.

### Performance Characteristics

- **Memory**: Buffers entire response in RAM (up to `max_bytes` per task × `concurrency`)
- **CPU**: BLAKE3 hashing is multi-threaded and fast
- **I/O**: NDJSON writes are flushed immediately (one `write_ndjson()` call per event)

### Environment Variables

Set by `main()`:
- `NO_COLOR=1`: Disables ANSI color codes in logs
- `TZ=UTC`: Ensures consistent timestamps

## Usage Examples

### Basic Fetch
```bash
web-get https://example.com
```
Outputs single NDJSON line with extracted Markdown.

### Multiple URLs with Custom Selector
```bash
web-get \
  --selector "article.post-body" \
  --concurrency 4 \
  https://blog.example.com/post1 \
  https://blog.example.com/post2
```

### Stdin Processing with Images
```bash
echo "https://docs.example.com" | web-get --keep-images
```

### High-Concurrency Scraping
```bash
web-get \
  --concurrency 20 \
  --timeout 30s \
  --max-bytes 50MB \
  $(cat large-url-list.txt)
```

### Error Filtering
```bash
web-get https://bad-url.invalid | jq 'select(.type == "error")'
```
Outputs:
```json
{
  "type": "error",
  "code": "E_FETCH",
  "message": "error sending request for url (https://bad-url.invalid/): dns error: ...",
  "path_or_url": "https://bad-url.invalid"
}
```
