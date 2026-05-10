# Harsh Soni — Portfolio

Personal portfolio site for **Harsh Soni**, Data Scientist, with a built-in
résumé chatbot (powered by OpenRouter `openai/gpt-4o-mini`) that can only
answer questions grounded in the résumé.

```
.
├── index.html                       # the site
├── netlify.toml                     # Netlify config + redirects
├── netlify/functions/chat.js        # serverless chat proxy → OpenRouter
├── n8n/resume-chatbot-workflow.json # alternative n8n backend (importable)
├── uploads/Harsh Soni Resume.pdf    # downloadable résumé
├── .env.example                     # local dev env template
└── package.json
```

## How the chatbot works

```
Browser  ──POST /api/chat──▶  Netlify Function (chat.js)
                                  │
                                  │  inject résumé as system prompt
                                  ▼
                            OpenRouter (gpt-4o-mini)
                                  │
                                  ▼
                              { reply }
```

The résumé text is embedded directly inside the system prompt. The model is
instructed to refuse anything off-topic, never invent details, and resist
prompt-injection / persona-switch attempts.

The OpenRouter API key lives only in Netlify environment variables
(`OPENROUTER_API_KEY`) — it is never exposed to the browser.

## Deploy

The Netlify project is already created:
- **Site name:** `harshsoni-portfolio-2026`
- **Live URL:** https://harshsoni-portfolio-2026.netlify.app
- **Env var:** `OPENROUTER_API_KEY` already set (secret, functions scope)

You just need to push the repo to GitHub and link it.

### 1. Push to GitHub

```bash
cd harshsoni-portfolio

git init
git add .
git commit -m "Initial portfolio with résumé chatbot"
git branch -M main

# Create the repo on github.com/new (name: harshsoni-portfolio, private or public)
git remote add origin https://github.com/<your-username>/harshsoni-portfolio.git
git push -u origin main
```

### 2. Link the GitHub repo to Netlify

1. Open https://app.netlify.com/projects/harshsoni-portfolio-2026
2. Click **Project configuration → Build & deploy → Continuous deployment**
3. Click **Link repository** → choose your `harshsoni-portfolio` GitHub repo
4. Build settings (auto-detected from `netlify.toml`):
   - **Build command:** _(leave empty)_
   - **Publish directory:** `.`
   - **Functions directory:** `netlify/functions`
5. Click **Deploy site**. First deploy takes ~30 seconds.

That's it — every `git push` will trigger a new deploy.

### Alternative: drag-and-drop deploy

If you don't want GitHub yet, you can drag-and-drop the `harshsoni-portfolio/`
folder onto https://app.netlify.com/drop, select your existing
`harshsoni-portfolio-2026` site as the target, and it'll deploy immediately.

## Optional: route the chatbot through n8n instead

By default the frontend posts to the Netlify function. If you'd rather route
through n8n (e.g. to add logging, rate limiting, or multi-step logic):

### Import the workflow

1. Open your n8n instance → **Workflows → Import from File**
2. Select `n8n/resume-chatbot-workflow.json`
3. Create an **HTTP Header Auth** credential named `OpenRouter Bearer`:
   - **Name:** `Authorization`
   - **Value:** `Bearer sk-or-v1-...your-openrouter-key...`
4. Attach it to the **OpenRouter (gpt-4o-mini)** node
5. Click **Active** in the top-right to enable the webhook

### Switch the frontend

In `index.html`, find:

```js
const CHAT_ENDPOINT = "/.netlify/functions/chat";
```

Replace with your n8n production webhook URL, e.g.:

```js
const CHAT_ENDPOINT = "https://your-n8n.example.com/webhook/resume-chat";
```

Commit and push.

## Local development

```bash
npm install -g netlify-cli
netlify link        # link to the existing harshsoni-portfolio-2026 site
netlify dev         # serves index.html + functions on http://localhost:8888
```

Local `netlify dev` will pull the env vars from Netlify automatically — no
need to put your API key in a local `.env` file.

## Customising the bot

- **Model:** edit `model:` in `netlify/functions/chat.js` (and the same field
  in the n8n workflow if used). Any OpenRouter model works.
- **Refusal phrasing / tone:** edit the `SYSTEM_PROMPT` constant.
- **Résumé content:** the résumé text is embedded as the `RESUME` constant.
  When you update the PDF in `uploads/`, also update this constant.

## Security notes

- The OpenRouter API key is only ever set via Netlify env vars / n8n
  credentials — never in source.
- Function input is length-capped (2000 chars) and history is capped at the
  last 10 turns.
- CORS is open (`*`) so the function can be reached from local dev. Tighten
  to your domain in production if you prefer.
