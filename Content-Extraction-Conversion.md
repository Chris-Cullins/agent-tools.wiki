# Content Extraction & Conversion

## Overview

The `web-get` crate implements a web scraping pipeline that fetches URLs, extracts meaningful content from HTML pages, sanitizes the markup, and converts it to Markdown. It handles character encoding detection, content heuristics, link extraction, and concurrent processing of multiple URLs.

**Primary responsibilities:**
- Fetch HTML content with configurable timeouts and size limits
- Extract article title, author, and main content using heuristics or custom selectors
- Sanitize HTML and convert to clean Markdown
- Extract and normalize all links from content
- Generate content hashes for deduplication
- Output structured NDJSON events compatible with the agent tools pipeline

## Key Components

### `fetch.rs`
HTTP client operations with safety guardrails. Handles URL fetching, redirect following, size limiting, and provides utilities for parsing human-readable size/duration strings.

### `extract.rs`
Content extraction using Readability-style heuristics. Implements metadata extraction (title, author, canonical URL) and intelligent content selection via either custom CSS selectors or fallback heuristics.

### `convert.rs`
HTML-to-Markdown conversion pipeline. Sanitizes HTML using allowlists, converts to Markdown, extracts links, handles character encoding detection, and generates content hashes.

### `main.rs`
CLI orchestration. Manages argument parsing, concurrent URL processing, task scheduling, and NDJSON output formatting.

## How It Works

### Pipeline Flow

1. **Fetching** (`fetch.rs`):
   - HTTP GET with timeout and User-Agent headers
   - Follow up to 10 redirects
   - Stream response body up to `max_bytes` limit
   - Capture final URL and Content-Type header

2. **Decoding** (`convert.rs:decode_to_utf8`):
   - Parse charset from Content-Type header if present
   - Fall back to `chardetng` detection for ambiguous encodings
   - Decode bytes to UTF-8 string

3. **Extraction** (`extract.rs:extract_content`):
   - Parse HTML document tree with `scraper`
   - Extract metadata: title (from `<title>` or `og:title`), byline (from `meta[name="author"]` or class patterns), canonical URL
   - Select main content via custom selector or heuristic fallback
   - Return extracted HTML fragment

4. **Conversion** (`convert.rs:convert_to_markdown`):
   - Sanitize HTML using `ammonia` with allowlist of safe tags
   - Rewrite relative URLs to absolute using base URL
   - Convert sanitized HTML to Markdown via `html2md`
   - Extract all `href` attributes and normalize to absolute URLs
   - Hash Markdown content with BLAKE3

5. **Output**:
   - Emit `Event::Document` with all extracted fields
   - Include word count, links, hash, and media type
   - Handle errors as `Event::Error` with context

### Concurrency Model

The CLI processes URLs with bounded concurrency (default: 6 simultaneous requests):

```rust
// From main.rs:72-85
let mut tasks = FuturesUnordered::new();
for url in urls {
    tasks.push(tokio::spawn(async move {
        process_url(...).await
    }));
    
    // Limit concurrency
    while tasks.len() >= opt.concurrency {
        if let Some(result) = tasks.next().await {
            write_ndjson(&event)?;
        }
    }
}
```

This ensures memory stays bounded while maximizing throughput.

## Important Functions

### `fetch_url(client, url, opts) -> FetchResult`
**Location:** `fetch.rs:31`

Performs HTTP GET with configurable limits. Returns the final URL (after redirects), content type, body bytes, and truncation flag.

**Key parameters:**
- `timeout`: Request timeout (default: 15s)
- `max_bytes`: Maximum response size (default: 10MB)
- `user_agent`: User-Agent header value

**Truncation behavior:** If response exceeds `max_bytes`, the body is sliced to the limit and `truncated` flag is set to `true`. This prevents memory exhaustion on large responses.

### `extract_content(html, base_url, opts) -> ExtractedContent`
**Location:** `extract.rs:19`

Extracts structured content from raw HTML using either a custom CSS selector or fallback heuristics.

**Extraction strategies:**

1. **Custom selector** (`extract.rs:120`): If `opts.selector` is provided, finds all matching elements and returns the one with the most text content. Useful for targeting specific site layouts.

2. **Heuristic fallback** (`extract.rs:141`): Tries common content selectors in order:
   ```rust
   ["article", "main", "[role='main']", ".main-content", 
    ".article-content", ".post-content", "#content", "#main"]
   ```
   Returns the first match with >200 characters of text. Falls back to `<body>` if nothing matches.

**Metadata extraction:**
- **Title**: `<title>` tag, then `meta[property="og:title"]`
- **Byline**: `meta[name="author"]`, then elements with class containing "author" or "byline"
- **Canonical URL**: `link[rel="canonical"]` with relative URL resolution

### `convert_to_markdown(html, opts) -> ConvertedContent`
**Location:** `convert.rs:19`

Converts HTML to Markdown with sanitization and link extraction.

**Sanitization** (`convert.rs:35`):
- Allowlist approach: only safe tags pass through (`p`, `h1-h6`, `strong`, `em`, `code`, `pre`, `ul`, `ol`, `li`, `a`, `table`, etc.)
- Optionally preserves `<img>` tags if `keep_images` is true
- Rewrites relative URLs to absolute using `ammonia::UrlRelative::RewriteWithBase`

**Link extraction** (`convert.rs:60`):
- Parses sanitized HTML for all `a[href]` elements
- Normalizes to absolute URLs
- Filters to `http://` and `https://` schemes only
- Returns deduplicated, sorted list

**Hash generation**: BLAKE3 hash of final Markdown for content deduplication.

### `decode_to_utf8(bytes, header_charset) -> String`
**Location:** `convert.rs:90`

Decodes byte stream to UTF-8 with charset detection.

**Strategy:**
1. If `Content-Type` header specifies charset, use `encoding_rs` to decode
2. Otherwise, use `chardetng` to detect encoding from byte patterns
3. Decode with detected encoding to UTF-8 string

This handles pages with incorrect/missing charset declarations robustly.

### `parse_size(s) -> usize`
**Location:** `fetch.rs:60`

Parses human-readable size strings like `"10MB"`, `"1GB"`, `"512KB"` into byte counts. Supports units: B, KB, MB, GB.

### `parse_duration(s) -> Duration`
**Location:** `fetch.rs:77`

Parses human-readable duration strings like `"15s"`, `"1m"`, `"2h"` into `std::time::Duration`. Supports units: s/sec, m/min, h/hour.

## Developer Notes

### Character Encoding Gotchas

The `decode_to_utf8` function handles many edge cases, but be aware:
- Some sites declare wrong charset in headers
- `chardetng` detection is heuristic-based and can misidentify short content
- Always test with international content (CJK, Cyrillic, etc.)

### Content Extraction Heuristics

The heuristic selectors in `extract_by_heuristic` (`extract.rs:144`) work well for common CMSs (WordPress, Medium, etc.) but may fail on:
- Single-page applications with client-side rendering
- Sites with unconventional HTML structure
- Pages where main content is <200 characters

**Solution:** Use `--selector` flag to specify custom CSS selectors for problematic sites.

### Sanitization Trade-offs

The `ammonia` sanitizer is conservative by design:
- JavaScript, CSS, and potentially dangerous attributes are stripped
- This may break some visual formatting in the Markdown output
- Images are excluded by default (use `--keep-images` to preserve)

The allowlist in `sanitize_html` (`convert.rs:42`) can be extended, but exercise caution—additional tags may introduce XSS risks if the Markdown is later rendered as HTML.

### PDF Handling

PDFs are detected by media type (`application/pdf`) and returned as stub documents with empty content but a valid hash (`main.rs:174`). This allows the pipeline to track PDF URLs without attempting HTML parsing.

### Error Handling

Individual URL failures don't halt the pipeline. Errors are converted to `Event::Error` events with code `"E_FETCH"` and the original URL preserved in `path_or_url` (`main.rs:110`). This allows batch processing to continue and errors to be filtered/retried downstream.

### Concurrency Tuning

The `--concurrency` flag controls simultaneous HTTP requests. Guidelines:
- Default (6) is conservative for public web scraping
- Increase for internal/resilient servers
- Decrease if hitting rate limits or connection errors
- Each task holds full response in memory until completion

## Usage Examples

### Basic URL Fetching

```bash
web-get https://example.com
```

Outputs NDJSON event with Markdown content, title, links, and hash.

### Batch Processing from File

```bash
cat urls.txt | web-get --concurrency 10
```

Reads URLs from stdin (one per line) and processes 10 concurrently.

### Custom Content Selector

```bash
web-get https://news.ycombinator.com --selector ".fatitem"
```

Extracts content from elements matching `.fatitem` instead of using heuristics.

### Image Preservation

```bash
web-get https://blog.example.com/post --keep-images
```

Preserves `<img>` tags in the sanitized HTML (converted to Markdown image syntax).

### Size and Timeout Limits

```bash
web-get https://example.com --max-bytes 5MB --timeout 30s
```

Sets custom limits for response size and request timeout.

### Programmatic Integration

```rust
use web_get::{fetch, extract, convert};

let client = reqwest::Client::new();
let fetch_opts = fetch::FetchOptions::default();
let result = fetch::fetch_url(&client, "https://example.com", &fetch_opts).await?;

let extract_opts = extract::ExtractOptions { selector: None };
let extracted = extract::extract_content(
    &html, 
    &result.final_url, 
    &extract_opts
)?;

let convert_opts = convert::ConvertOptions {
    keep_images: false,
    base_url: result.final_url.clone(),
};
let converted = convert::convert_to_markdown(&extracted.main_html, &convert_opts)?;

println!("Title: {}", extracted.title);
println!("Word count: {}", converted.markdown.split_whitespace().count());
println!("Hash: {}", converted.hash);
```
