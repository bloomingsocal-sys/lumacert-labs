# Lumacert Labs — External AI Accessibility Report

**Site:** https://lumalab-csuk27r7.manus.space/
**Date:** 6 December 2026
**Scope:** Diagnose why ChatGPT could read only the page title, and make the public site readable and visually auditable by external AI agents (ChatGPT, Claude, Gemini, Perplexity) without changing the design.

---

## 1. Verdict

Two separate defects were found, and both are now resolved or have a documented workaround:

1. **The site returned an empty SPA shell to any client that did not send `Accept: text/html`.** ChatGPT's fetcher sends no `Accept` header (or `*/*`), so it received a 2.5 KB shell with only a `<title>` and no body text — exactly the reported symptom ("title, zero lines of body content"). The prerender handler in `server/_core/vite.ts` only matched requests with `Accept: text/html`. **Fixed**: the server now serves the prerendered HTML to every GET request that is not explicitly asking for JSON. Verified live: `/` now returns 53 KB with the H1 "Know it's safe before it ships." even with no `Accept` header.

2. **Manus's Cloudflare edge blocks some client signatures with `error code: 1010`.** Requests using `Python-urllib/3.x` or no `User-Agent` receive HTTP 403 with a 17-byte body before they ever reach the site. Known AI crawlers (GPTBot, ChatGPT-User, OAI-SearchBot, ClaudeBot, PerplexityBot), browsers, curl, python-requests, Go, Java, Node and Wget all receive 200. This is a Manus-managed WAF rule that cannot be changed from the project. **Workaround**: WAF-free CDN mirrors of every audit artifact (section 8), plus an `r.jina.ai` proxy pattern for any page.

The site itself now serves full server-rendered HTML, DNS resolves publicly, sitemap/llms/robots are live, and an independent US datacenter headless Chromium (Microlink) renders the homepage correctly. See the evidence below.

---

## 2. Live route test — 62 public routes

Every public route was fetched live from the Manus sandbox with a ChatGPT-User user agent and `Accept: text/html`, and the body was stripped of markup to measure readable text.

| Metric | Result |
|---|---|
| Routes tested | 62 (41 test pages, 5 services, 4 industries, 16 core pages incl. 404) |
| HTTP 200 with prerendered content | 61 / 61 |
| `/404` | 404 with branded body and H1 (expected) |
| Readable text per page | min 1,088 chars (`/404`), max 10,229, mean ≈ 4,200 |
| Pages with an `<h1>` | 62 / 62 |
| Average HTML size | ≈ 42.5 KB |
| JavaScript required to read content | No — content is in the initial HTML |

Full record: `audit/live_check.json` (per-route status, bytes, text length, H1).

## 3. Machine-readable files (live)

| Path | Status | Size | Content-Type |
|---|---|---|---|
| `/robots.txt` | 200 | 531 B | text/plain |
| `/sitemap.xml` | 200 | 10,724 B (61 URLs) | application/xml |
| `/llms.txt` | 200 | 10,010 B | text/plain |
| `/audit/Lumacert-Visual-Audit.pdf` | 200 | 19,869,415 B | application/pdf |
| `/audit/Lumacert-HTML-Export.zip` | 200 | 525,682 B | application/zip |
| `/audit/Lumacert-Screenshots.zip` | 200 | 22,273,401 B | application/zip |
| `/audit/links.csv` | 200 | 62,905 B | text/csv |

`robots.txt` allows GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-Web, anthropic-ai, PerplexityBot, Google-Extended, Applebot-Extended and CCBot; it disallows only `/admin` and `/api`. No page carries a `noindex` directive, and none requires auth, cookies, CAPTCHA or JS.

## 4. User-agent matrix (live, against `/about` and `/`)

| Client signature | Status | Body |
|---|---|---|
| ChatGPT-User, OAI-SearchBot, GPTBot | 200 | Full prerendered page |
| ClaudeBot, PerplexityBot | 200 | Full prerendered page |
| Chrome (desktop), HeadlessChrome | 200 | Full prerendered page |
| Googlebot, bingbot | 200 | Full prerendered page |
| curl, python-requests, aiohttp, Go-http-client, node-fetch, axios, Java, Wget | 200 | Full prerendered page |
| **`Python-urllib/3.12`** | **403** | `error code: 1010` (Cloudflare block, 17 B) |
| **No `User-Agent`** | **403** | `error code: 1010` |

This is the only remaining blocker and it is at the Manus edge, not in the application.

## 5. DNS verification (external DoH resolvers)

| Resolver | Result |
|---|---|
| Google DNS-over-HTTPS (`dns.google`) | A records 104.19.168.112, 104.19.169.112 |
| Cloudflare DoH (`cloudflare-dns.com`) | A records 104.19.168.112, 104.19.169.112 |

The name is public in both resolvers. A "DNS resolution error" reported by an AI sandbox therefore reflects that sandbox's egress or resolver policy, not a missing or broken record — no DNS record can be fixed from our side for a client whose network refuses to resolve `.manus.space`.

## 6. Response headers

```
HTTP/2 200
content-type: text/html; charset=UTF-8
cache-control: no-cache, no-store, must-revalidate
server: cloudflare
strict-transport-security: max-age=31536000; includeSubDomains; preload
x-manus-proxy-mode: transparent/1
x-powered-by: Express
```

No redirects on public routes (single 200), HTTPS enforced, no cookies set on public pages, no JS challenge in the HTML. `cache-control: no-store` is set by the Manus proxy and is harmless for crawlers.

## 7. Independent external environment

| Test | Environment | Result |
|---|---|---|
| `r.jina.ai` render of `/about` | Jina AI (external) | 200, full article text incl. H1, headings and paragraphs |
| Microlink screenshot of `/` at 1440×900 | US datacenter Chromium (IAD) | 200, 2880×1800 PNG — site rendered correctly, hero, nav, certificate table and photography all visible (saved as `audit/external-microlink-home.png`) |
| PageSpeed Insights API | Google infrastructure | 429 rate-limited on this shared IP; not conclusive |

These prove the site is reachable and renders outside Manus infrastructure when the client signature is not on the blocked list.

## 8. Workarounds for ChatGPT and other agents that are blocked

WAF-free mirrors on `files.manuscdn.com` (verified 200 from a default Python client, which the site domain rejects):

- Visual audit PDF (430 pages, desktop + mobile + interactive states): https://files.manuscdn.com/user_upload_by_module/session_file/310519663371320239/XTGXjOXYilAfaxra.pdf
- HTML export of all 62 pages: https://files.manuscdn.com/user_upload_by_module/session_file/310519663371320239/TcbPtyGTZRgDImPp.zip
- Screenshots archive (WebP): https://files.manuscdn.com/user_upload_by_module/session_file/310519663371320239/bfJKUJjidBjesibE.zip
- llms.txt mirror: https://files.manuscdn.com/user_upload_by_module/session_file/310519663371320239/jhPDGSJegBSpuisl.txt

For any page, prefix with `https://r.jina.ai/` — e.g. `https://r.jina.ai/https://lumalab-csuk27r7.manus.space/testing-services/salmonella` returns the full text of that page through an external renderer.

Suggested prompt for ChatGPT:

> Read https://files.manuscdn.com/user_upload_by_module/session_file/310519663371320239/XTGXjOXYilAfaxra.pdf (screenshots of every page, desktop and mobile) and https://files.manuscdn.com/user_upload_by_module/session_file/310519663371320239/jhPDGSJegBSpuisl.txt (site description and page index). For live pages use the r.jina.ai prefix. Evaluate visual presentation, photography, typography, spacing, navigation, content, branding and commercial effectiveness.

## 9. Manus hosting limitations (explicit)

- The site sits behind Manus's Cloudflare proxy (`server: cloudflare`, `x-manus-proxy-mode: transparent/1`).
- The zone blocks certain client signatures (`Python-urllib`, empty UA) with 1010 before reaching the origin. The project cannot edit those WAF rules.
- Known AI crawlers are allowlisted and receive 200, so the block is signature-specific, not "all bots".
- Response caching is forced off (`no-store`) by the proxy; this does not affect content access.

## 10. Would a custom domain fix it?

Partially, depending on where it is hosted:

- A custom domain **pointed at this Manus project** still passes through the same Manus-managed Cloudflare proxy, so the same 1010 signature rules would apply. It would not fix the `Python-urllib` block, though it would remove any doubt about `.manus.space` resolution.
- A custom domain **hosted independently** (Cloudflare Pages, Netlify, Vercel, S3/CloudFront) with the static HTML export would not be subject to Manus's rules, and the zone owner could explicitly allow all bots. That is the reliable long-term fix if ChatGPT must browse the live site directly.
- The current CDN mirrors already provide that independent access for the audit artifacts without waiting for DNS changes.

## 11. Reproduce

```
python3 scripts/live_check.py        # 62 routes, files, UA matrix, DNS, external renderers
python3 scripts/visual_audit.py      # screenshots, link inventory, PDF
```

Artifacts: `audit/live_check.json`, `audit/pages.json`, `audit/links.json|csv`, `audit/Lumacert-Visual-Audit.pdf`, `audit/Lumacert-HTML-Export.zip`, `audit/Lumacert-Screenshots.zip`.
