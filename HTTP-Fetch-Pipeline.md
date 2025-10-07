# HTTP Fetch Pipeline

## Overview

The HTTP Fetch Pipeline is a web content extraction system that fetches URLs, extracts meaningful content, and converts HTML to Markdown. It handles character encoding detection, content sanitization, link extraction, and concurrent processing of multiple URLs. The pipeline is designed for reliable web scraping with configurable size and timeout limits, outputting structured NDJSON events compatible with the agent tools framework.

**Key Responsibilities:**
- Fetch HTTP resources with timeout and size constraints
- Extract main content from HTML using heuristics or CSS selectors
- Convert sanitized HTML to clean Markdown
- Detect and handle character encodings
- Parse and normalize embedded links
- Process multiple URLs concurrently with bounded parallelism

## Key Components

### `fetch.rs` – HTTP Client Layer
Handles raw HTTP requests with configurable limits. Provides utilities for parsing human-readable size and duration strings (e.g., "10MB", "15s").

**Key Types:**
- `FetchOptions`: Configuration for timeout, size limits, and user agent
- `FetchResult`: Contains fetched content, final URL after redirects, content type, and truncation status

### `extract.rs` – Content Extraction
Implements a Readability-lite heuristic to identify and extract the main content from HTML pages. Falls back to common content selectors or allows custom CSS selectors.

**Key Types:**
- `ExtractOptions`: Allows specifying a custom CSS selector
- `ExtractedContent`: Contains title, byline, canonical URL, and main HTML fragment

### `convert.rs` – HTML Sanitization and Markdown Conversion
Sanitizes HTML using ammonia, converts it to Markdown using html2md, and extracts absolute URLs from links. Handles character encoding detection and UTF-8 conversion.

**Key Types:**
- `ConvertOptions`: Controls image retention and base URL for link resolution
- `ConvertedContent`: Contains Markdown output, extracted links, and content hash

### `main.rs` – CLI and Orchestration
Provides the command-line interface and coordinates the fetch → extract → convert pipeline with concurrent processing.

## How It Works

### Processing Flow

```
Input URLs (args or stdin)
    ↓
[HTTP Fetch] (fetch.rs)
    ├─ Apply timeout and size limits
    ├─ Follow redirects (max 10)
    └─ Return bytes + metadata
    ↓
[Charset Detection] (convert.rs)
    ├─ Parse Content-Type header
    ├─ Detect encoding if needed
    └─ Decode to UTF-8
    ↓
[Content Extraction] (extract.rs)
    ├─ Extract title, byline, canonical URL
    ├─ Apply custom selector or heuristic
    └─ Return main content HTML
    ↓
[HTML Sanitization] (convert.rs)
    ├─ Whitelist safe tags and attributes
    ├─ Rewrite relative URLs to absolute
    └─ Optionally keep images
    ↓
[Markdown Conversion] (convert.rs)
    ├─ Convert HTML to Markdown
    ├─ Extract and normalize links
    └─ Hash content with BLAKE3
    ↓
[Output] (main.rs)
    └─ Emit Document or Error event as NDJSON
```

### Concurrency Model

The CLI processes URLs with bounded concurrency using `FuturesUnordered`. Each URL is spawned as a separate task, and the main loop limits active tasks to the `--concurrency` value (default: 6). Results are written to stdout as they complete.

### Error Handling

Errors at any stage are caught and converted to `Event::Error` with code `E_FETCH`, preserving the URL for debugging. This ensures partial failures don't interrupt batch processing.

## Important Functions and Classes

### `fetch::fetch_url(client, url, opts) -> Result<FetchResult>`
`crates/web-get/src/fetch.rs:34`

Performs the HTTP GET request with configured timeout and user agent. Enforces `max_bytes` by slicing the response body and setting the `truncated` flag if content exceeds limits.

**Key Details:**
- Uses `error_for_status()` to fail on HTTP errors
- Captures final URL after redirects via `resp.url()`
- Defaults Content-Type to `application/octet-stream` if missing

### `extract::extract_content(html, base_url, opts) -> Result<ExtractedContent>`
`crates/web-get/src/extract.rs:17`

Extracts structured content from HTML using a two-phase approach: metadata extraction (title, byline, canonical URL) followed by main content selection.

**Extraction Strategy:**
1. **Title**: Tries `<title>` tag, falls back to `og:title` meta property
2. **Byline**: Checks `meta[name="author"]` or elements with `author`/`byline` in class name
3. **Canonical URL**: Parses `link[rel="canonical"]` and resolves to absolute URL
4. **Main Content**: 
   - If `selector` is provided, finds the element with the most text matching that selector
   - Otherwise, tries common content containers in order: `article`, `main`, `[role='main']`, `.main-content`, etc.
   - Falls back to `<body>` if no container has >200 characters

### `convert::convert_to_markdown(html, opts) -> Result<ConvertedContent>`
`crates/web-get/src/convert.rs:16`

Orchestrates HTML sanitization, Markdown conversion, and link extraction.

**Pipeline:**
1. Sanitize with `ammonia` using a whitelist of semantic tags (`p`, `h1-h6`, `strong`, `em`, `code`, `pre`, `ul`, `ol`, `a`, `table`, etc.)
2. Rewrite relative URLs to absolute using `base_url` via `ammonia::UrlRelative::RewriteWithBase`
3. Convert sanitized HTML to Markdown with `html2md`
4. Extract all `a[href]` links, resolve to absolute URLs, filter to HTTP(S) only
5. Hash the final Markdown with BLAKE3

### `convert::decode_to_utf8(bytes, header_charset) -> Result<String>`
`crates/web-get/src/convert.rs:78`

Decodes byte content to UTF-8 with fallback charset detection.

**Strategy:**
1. If `Content-Type` header specifies a charset, use `encoding_rs` to decode
2. Otherwise, use `chardetng` to detect encoding heuristically
3. Always returns a valid UTF-8 string (using replacement characters if needed)

### `fetch::parse_size(s) -> Result<usize>`
`crates/web-get/src/fetch.rs:63`

Parses human-readable size strings into bytes. Supports units: `B`, `KB`, `MB`, `GB`. Case-insensitive. Unitless values treated as bytes.

**Examples:**
- `"1024"` → 1024
- `"10MB"` → 10,485,760
- `"1gb"` → 1,073,741,824

### `fetch::parse_duration(s) -> Result<Duration>`
`crates/web-get/src/fetch.rs:82`

Parses human-readable duration strings into `std::time::Duration`. Supports units: `s`/`sec`, `m`/`min`, `h`/`hour`. Defaults to seconds if no unit specified.

**Examples:**
- `"15s"` → 15 seconds
- `"1m"` → 60 seconds
- `"2h"` → 7200 seconds

## Developer Notes

### Content Extraction Heuristic
The extraction logic in `extract::extract_by_heuristic()` is intentionally simple and may not work for all sites. For problematic pages, use `--selector` to specify a custom CSS selector. The heuristic requires at least 200 characters of text to consider a container valid.

### PDF Handling
PDFs are detected by media type and returned as stub documents with empty content but a valid BLAKE3 hash of the raw bytes. This prevents conversion errors while maintaining document tracking.

### Character Encoding Edge Cases
The charset detection fallback (`chardetng`) is statistical and may misidentify rare encodings. Always prefer Content-Type headers when available. The decoder uses lossy conversion, so malformed sequences become replacement characters.

### Link Normalization
Only HTTP and HTTPS links are extracted. Relative links are resolved against `base_url` (the final URL after redirects, not the original request URL). Invalid or unparseable URLs are silently dropped.

### Sanitization Scope
The `ammonia` configuration allows a broad set of semantic HTML tags but strips scripts, styles, forms, and most attributes. If `--keep-images` is false, `<img>` tags are removed entirely. This may affect Markdown quality for image-heavy content.

### Redirect Handling
The HTTP client follows up to 10 redirects automatically. The `FetchResult.final_url` reflects the URL after all redirects, which is used as the base for link resolution.

### Concurrency and Resource Limits
Each concurrent task holds an HTTP connection and buffers response bytes in memory (up to `max_bytes`). Be mindful of total memory usage when processing many large URLs. The default concurrency of 6 is conservative; increase with caution.

### Truncation Behavior
When a response exceeds `max_bytes`, the body is sliced to the limit and `truncated` is set to true. This truncation happens at the byte level, potentially mid-character, but UTF-8 decoding handles this gracefully. Truncated content may result in incomplete HTML and parsing errors.

## Usage Examples

### Fetch a Single URL
```bash
web-get https://example.com/article
```
Outputs a single NDJSON `Document` event with Markdown content.

### Fetch Multiple URLs from Stdin
```bash
cat urls.txt | web-get --concurrency 10
```
Processes URLs in parallel with up to 10 concurrent requests.

### Use a Custom CSS Selector
```bash
web-get --selector ".post-body" https://blog.example.com/post
```
Extracts only the content matching `.post-body`.

### Increase Timeout and Size Limits
```bash
web-get --timeout 30s --max-bytes 50MB https://large-site.example.com
```
Waits up to 30 seconds and downloads up to 50MB.

### Preserve Images in Markdown
```bash
web-get --keep-images https://photo-essay.example.com
```
Retains `<img>` tags in the sanitized HTML, which are converted to Markdown image syntax.

### Handle Errors Gracefully
```bash
web-get https://valid.com https://broken.com https://timeout.com
```
Outputs a mix of `Document` and `Error` events. Failed URLs emit `E_FETCH` errors with diagnostic messages.
