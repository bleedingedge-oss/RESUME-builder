# Keeping the ATS Resume Optimizer

Everything is in one file: `ats-resume-optimizer.html`. No build step, no dependencies to install, no database. Save that file and you have the whole app.

---

## The one thing you need to know

The app asks Claude to do the analysis. Inside Claude.ai, those requests are **authenticated for you automatically** — that's why it works right now without you configuring anything.

Download the file and open it from your desktop, and the analysis will fail. Not because the file is broken — the browser just has no credentials to send. Everything else (uploading your .docx, the review flow, the Word export) still works offline; only the six analysis steps need the connection.

So "keeping this" splits into two very different jobs.

---

## Option A — Just keep using it here (5 seconds, free)

Open the artifact in this conversation whenever you need it. It works, it's authenticated, and there is nothing to maintain.

**Getting back to it later:** the conversation stays in your chat history — find it in the sidebar and the artifact is still there, working. To use it in a *fresh* chat instead, upload the HTML file and ask Claude to open it as an artifact. Same file, no edits: it detects that there's no proxy and calls the model directly.

**Do this if:** it's for your own job search and you use it a few times a week.

Also download the `.html` file as a backup. If the conversation ever gets lost, you still have the app, and you can paste the file back into a new chat to keep working on it.

---

## Option B — Run it anywhere (about 20 minutes, costs pennies per run)

Do this if you want it on your own domain, want to use it without opening Claude.ai, or want to share it with other people.

### Why you can't just paste in an API key

You could add a key directly to the HTML and it would work. **Don't.** Anyone who opens the page can hit View Source and read it, then run up charges on your account. Browsers cannot keep a secret.

The fix is a tiny server that holds the key and forwards requests. The page calls your server; your server calls Claude. The key never reaches the browser.

### Step 1 — Get an API key

Create one at **console.anthropic.com/settings/keys**. You'll need billing set up; usage is charged per token, and one full resume analysis is a small fraction of a cent at current Sonnet pricing.

### Step 2 — Deploy a proxy

**Cloudflare Workers** has a free tier that's more than enough. Create a Worker and paste this in:

```js
export default {
  async fetch(request, env) {
    const cors = {
      "Access-Control-Allow-Origin": "*",          // lock this to your domain in production
      "Access-Control-Allow-Methods": "POST, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type"
    };
    if (request.method === "OPTIONS") return new Response(null, { headers: cors });
    if (request.method !== "POST")    return new Response("POST only", { status: 405, headers: cors });

    const upstream = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: {
        "content-type": "application/json",
        "x-api-key": env.ANTHROPIC_API_KEY,   // set as a secret, never in the code
        "anthropic-version": "2023-06-01"
      },
      body: await request.text()
    });

    return new Response(await upstream.text(), {
      status: upstream.status,
      headers: { ...cors, "content-type": "application/json" }
    });
  }
};
```

Then add your key as a secret named `ANTHROPIC_API_KEY` (in Cloudflare: Settings → Variables → Add secret). Do not paste the key into the code itself.

The same 25 lines work as a Vercel or Netlify function with minor syntax changes.

### Step 3 — Point the app at it

If you deploy the ready-made repo (`ats-optimizer-repo.zip`), skip this — the proxy already sits at `/api/claude` and the page finds it automatically.

If you're using a Worker on a different domain, open the config block near the top of the `<script>` and set `PROXY_URL` to your Worker's URL:

```js
const PROXY_URL  = "/api/claude";
const DIRECT_URL = "https://api.anthropic.com/v1/messages";
```

The page tries `PROXY_URL` first and falls back to `DIRECT_URL` if nothing answers, which is how the same file works both self-hosted and inside Claude.ai.

### Step 4 — Host the page

Any static host works, since it's one file: Cloudflare Pages, GitHub Pages, Netlify, or your own web server. Drop the HTML in and you're done.

### Before sharing it publicly

- Change `Access-Control-Allow-Origin` from `*` to your actual domain.
- Add a spending limit in the Anthropic console. An open proxy is an open tab on your credit card.
- Consider rate limiting if the URL is public.

---

## Backing it up

Put the file in a git repo, even a private one-file repo. You'll want the history the first time an edit breaks something. Failing that, keep dated copies — `ats-optimizer-2026-07-29.html` — so you can always roll back.

---

## Things you might want to tune

All of these are single-line changes in the `<script>` block.

| What | Where | Notes |
|---|---|---|
| Which model | `const MODEL` | A larger model gives better rewrites and costs more |
| Requests at once | `await pool(jobs, 4)` | Raise for speed, lower if you see rate-limit errors |
| Max roles analyzed | `.slice(0,4)` in `findBlocks` | Raise if your resume has 5+ jobs worth rewriting |
| Changes per role | "Return at most 3 changes" in `rewritePrompt` | Raise carefully — too high and replies get truncated |
| Keyword count | "Give 10 terms" in `keywordPrompt` | |
| Scoring strictness | `scorePrompt` | The whole rubric is plain English; edit it freely |

The prompts are the actual product. If the feedback isn't landing right for your field, rewrite them in your own words — that will do more than any code change.

---

## Known limits

- **PDF upload isn't supported.** Browsers can't extract resume text from PDFs reliably enough to trust. Export to .docx or paste the text.
- **The scores are estimates**, modelled on how a typical keyword-and-parsing filter reads a resume. No employer's actual system is being queried. Treat them as relative — useful for "did this change help", not as a literal probability.
- **Changes that can't be matched** back to a line in your document are listed at the bottom of the export stage rather than dropped silently. Paste those in yourself.
- **Verify every claim before sending.** The rewrites tighten your language and can insert `[X%]` placeholders. Fill those in with real numbers, and never ship a bullet you can't defend in an interview.

---

## If you want to keep building

Reasonable next features, roughly in order of value:

1. **Save runs.** Right now everything is lost on refresh. Persisting each job application, its score, and the resume version you sent would let you track what's working across an entire search.
2. **A cover letter step**, using the gap analysis you've already paid for.
3. **Side-by-side diff view** of original vs. final, rather than reviewing changes one at a time.
4. **Batch mode** — one resume against five postings, to see which role you're closest to qualifying for.
