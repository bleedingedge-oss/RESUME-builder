# ATS Resume Optimizer

Paste a job description and a resume. Get an ATS score, the keyword gaps, and a rewrite you approve one change at a time — then download the result as a Word file that keeps your original formatting.

Runs as a static page plus one small serverless function that holds your API key.

```
index.html                 the whole app — no build step, no dependencies
functions/api/claude.js    proxy for Cloudflare Pages
api/claude.js              proxy for Vercel (ignore if using Cloudflare)
```

Both proxies answer the same URL (`/api/claude`), so `index.html` works unchanged on either platform.

---

## Deploy on Cloudflare Pages (recommended, free tier is plenty)

1. Push this repo to GitHub.
2. In the Cloudflare dashboard: **Workers & Pages → Create → Pages → Connect to Git**, and pick the repo.
3. Build settings: **no build command**, and leave the output directory as the repo root. It's a static file.
4. Deploy. It will fail to analyze anything until you do step 5.
5. **Settings → Variables and Secrets → Add**, type **Secret**:
   - Name: `ANTHROPIC_API_KEY`
   - Value: your key from [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)
6. Redeploy so the function picks up the secret.

Open the site and run a resume through it.

## Deploy on Vercel

1. Push to GitHub, then **Add New → Project** and import the repo.
2. Framework preset: **Other**. No build command.
3. **Settings → Environment Variables**: add `ANTHROPIC_API_KEY`.
4. Redeploy.

## Deploy anywhere else

Any host that serves static files *and* runs a server-side function will work. The proxy is about 40 lines — port it to whatever your host uses. A pure static host (GitHub Pages, S3) is **not** enough on its own: there would be nowhere safe to keep the key.

---

## The rule that matters

**Never put the API key in `index.html`.** Anyone can read it with View Source and spend your money. That's the entire reason the proxy exists.

Both proxies read the key from an environment secret and refuse to start without one.

## Before you share the URL publicly

- Set a **spending limit** in the Anthropic console. A public proxy is a public tab on your card.
- The proxies already restrict which models can be requested and cap `max_tokens`, so a stranger can't point your endpoint at something expensive.
- Add rate limiting if the link spreads. On Cloudflare this is a WAF rule; you don't need to write code.
- If you'd rather it stay private, put Cloudflare Access in front of the site — it's free for small teams and takes a couple of minutes.

---

## The same file also runs inside Claude.ai

No edit needed. On its first request the page tries `/api/claude`; if no proxy answers there — which is what happens in a Claude.ai artifact — it falls back to the direct endpoint and remembers that for the session. Upload `index.html` to a chat and it just works.

## Tuning

| What | Where |
|---|---|
| Model | `const MODEL` in `index.html`, and `ALLOWED_MODELS` in the proxy |
| Endpoint | `PROXY_URL` / `DIRECT_URL` — only if your proxy lives at a different path |
| Requests at once | `await pool(jobs, 4)` |
| Max roles analyzed | `.slice(0,4)` in `findBlocks` |
| Changes offered per role | "Return at most 3 changes" in `rewritePrompt` |
| Scoring strictness | `scorePrompt` — it's plain English, edit freely |

The prompts are the product. If the feedback doesn't fit your field, rewrite them in your own words before touching any code.

## Limits worth knowing

- PDF upload isn't supported — browsers can't extract resume text reliably. Use .docx or paste.
- Scores are modelled estimates, not a reading from any employer's real system. Useful for "did this change help", not as a literal probability.
- Verify every claim before sending. Rewrites can insert `[X%]` placeholders — fill those with real numbers, and never ship a bullet you can't defend in an interview.
