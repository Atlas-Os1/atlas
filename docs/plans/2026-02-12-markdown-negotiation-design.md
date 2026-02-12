# Markdown Content Negotiation for web_fetch

**Date:** 2026-02-12
**Author:** Dev
**Status:** Implementing

## Problem

When fetching content from Cloudflare-powered sites (and others supporting [Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/)), we currently:
1. Request with `Accept: */*`
2. Get HTML response
3. Convert HTML → markdown via Readability

This loses structure (frontmatter, proper headings) and wastes processing.

## Solution

Use HTTP content negotiation to request markdown directly:

```
Accept: text/markdown, text/html;q=0.9, */*;q=0.8
```

Sites supporting "Markdown for Agents" will return:
- `Content-Type: text/markdown; charset=utf-8`
- `x-markdown-tokens: <count>` (token estimate)
- Clean markdown with frontmatter

Sites without support return HTML as usual → existing Readability fallback.

## Implementation

### Changes to `src/agents/tools/web-fetch.ts`

1. **Update Accept header** in fetch request
2. **Detect markdown response** via content-type check
3. **Skip extraction for markdown** - use response body directly
4. **Add `x-markdown-tokens` to response** when present

### Code Changes

```typescript
// In runWebFetch(), update headers:
headers: {
  Accept: "text/markdown, text/html;q=0.9, */*;q=0.8",
  "User-Agent": params.userAgent,
  "Accept-Language": "en-US,en;q=0.9",
},

// After getting response, check content type:
if (contentType.includes("text/markdown")) {
  // Native markdown - use directly
  const markdownTokens = res.headers.get("x-markdown-tokens");
  text = body;
  extractor = "native-markdown";
  // Include token count if available
}
```

### No Config Changes Needed

This is backward-compatible - sites without support just return HTML.

## Testing

```bash
# Should return native markdown
curl https://developers.cloudflare.com/workers/ -H "Accept: text/markdown"

# Non-CF site falls back to HTML → Readability
curl https://example.com -H "Accept: text/markdown"
```

## Benefits

1. **Cleaner content** - Native markdown preserves structure
2. **Token efficiency** - `x-markdown-tokens` header for budgeting
3. **Faster** - No HTML→markdown conversion needed
4. **Zero breaking changes** - Falls back gracefully
