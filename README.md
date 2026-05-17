# profile-ai-worker

Cloudflare Worker backend for the profile assistant on `ytkim4558.github.io`.

The public GitHub Pages site stays static. This Worker owns the OpenAI API call so
the browser never receives an API key.

## Why This Exists

The profile assistant only needs to answer from a small public profile context, so
`gpt-5.5` with medium reasoning is usually unnecessary. The default is set to a
lower-cost model:

- Model: `gpt-5.4-mini`
- Reasoning effort: `low`

If the assistant needs stronger synthesis later, override these in
`wrangler.toml` or Cloudflare environment variables:

```toml
OPENAI_MODEL = "gpt-5.5"
OPENAI_REASONING_EFFORT = "medium"
```

## Endpoints

- `GET /health`
- `POST /ask-profile`

Request:

```json
{
  "question": "What does Yongtak Kim work on?"
}
```

Response:

```json
{
  "answer": "...",
  "source": "openai",
  "model": "gpt-5.4-mini"
}
```

## Deploy

```powershell
npm install
npx wrangler login
npx wrangler secret put OPENAI_API_KEY
npm run deploy
```

After deployment, set the Worker URL in the Jekyll site config:

```yaml
profile_assistant_api: https://profile-ai-worker.<account>.workers.dev
```

Then rebuild and publish `GitHubPageMaker`.

## Safety Rules

- Do not commit `.dev.vars`, API keys, Cloudflare tokens, or copied chat logs.
- Keep answers grounded in `src/profile-context.js`.
- Do not expose internal ticket names, customer details, private Slack/Outlook
  content, or confidential AWS information.
- If no Worker URL is configured on the static site, the frontend should fall back
  to local public-profile facts.
