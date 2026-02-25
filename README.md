# Jashn Blog Reverse Proxy (Cloudflare Worker)

This Worker proxies `https://www.jashnindiancuisine.com/blog*` to the GHL blog origin (`https://blog.jashnindiancuisine.com`).

## What it does

- Keeps the main site on Next.js (`www.jashnindiancuisine.com`)
- Serves blog URLs from GHL under `/blog/*`
- Supports upstream blog base path (`/blog`) for GHL blog-site slug setups
- Maps friendly URLs:
  - `/blog` -> `https://blog.jashnindiancuisine.com/blog`
  - `/blog/new-blog-post` -> `https://blog.jashnindiancuisine.com/blog/post/new-blog-post`
  - `/blog/post/new-blog-post` -> passthrough
- Rewrites upstream redirects back to `/blog/*`
- Rewrites upstream absolute/root HTML links to stay under `/blog/*`

## Files

- `wrangler.toml`
- `src/index.js`

## Setup

1. Install dependencies

```bash
cd /Users/abdullahsaeed/freelance/jashn/cloudflare/blog-proxy-worker
npm install
```

2. Login to Cloudflare (once)

```bash
npx wrangler login
```

3. Set API token in shell

```bash
export CLOUDFLARE_API_TOKEN='YOUR_TOKEN'
```

4. Dry run (optional)

```bash
npm run check
```

5. Deploy

```bash
npm run deploy
```

## Required Cloudflare config

### Worker Route

Configured in `wrangler.toml`:

- `www.jashnindiancuisine.com/blog*`
- `jashnindiancuisine.com/blog*`

### WAF / Bot challenge bypass for upstream blog origin

Your upstream blog domain currently serves a Cloudflare challenge to server-side fetches. To avoid challenge loops, add a WAF rule on `blog.jashnindiancuisine.com` that skips managed challenge when this header exists:

- Header name: `x-jashn-proxy`
- Header value: `1`

The Worker injects this header before forwarding.

## Customization via `wrangler.toml` vars

- `UPSTREAM_ORIGIN`: upstream blog origin (`https://blog.jashnindiancuisine.com`)
- `UPSTREAM_BLOG_BASE_PATH`: upstream path prefix (`/blog` for your current GHL slug)
- `PUBLIC_BLOG_PREFIX`: public prefix (default `/blog`)
- `FORCE_PUBLIC_HOST`: canonical host used in rewritten links (`www.jashnindiancuisine.com`)
- `PROXY_BYPASS_HEADER`: header key for WAF bypass
- `PROXY_BYPASS_VALUE`: header value for WAF bypass
