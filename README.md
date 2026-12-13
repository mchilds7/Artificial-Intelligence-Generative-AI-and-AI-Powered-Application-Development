# Chatbot proxy setup (about 10 minutes, free)

The chatbot on `ai.html` needs a real AI model to hold normal conversations.
A public website cannot safely contain an API key, so the page talks to a tiny
proxy (`worker.js`) that holds the key privately and forwards the chat to the AI.

```
Browser (ai.html)  →  Your proxy (Cloudflare Worker, holds the key)  →  AI provider
```

**Never paste an API key into `ai.html` or any file you upload to GitHub.**

## 1. Get an API key (pick one provider)

| Provider | Where | Notes |
|---|---|---|
| Google Gemini | aistudio.google.com → "Get API key" | Has a free tier, good for a class project |
| OpenAI | platform.openai.com → API keys | Paid usage |
| Anthropic | console.anthropic.com → API keys | Paid usage |

Ask your instructor which providers are approved.

## 2. Find a model ID

Open your provider's model list and copy the ID of a current, fast, low-cost model.
Model names change often, so look it up instead of guessing. Examples at the time
of writing: Gemini `gemini-3.8-flash`, Anthropic `claude-haiku-5-5`.

## 3. Create the Cloudflare Worker

1. Make a free account at dash.cloudflare.com.
2. Go to **Workers & Pages → Create → Create Worker**, give it a name (for example `ai-chat`), and deploy.
3. Select **Edit code**, delete the sample, paste in everything from `worker.js`, and deploy.
4. Open the Worker's **Settings → Variables and Secrets** and add:
   - `PROVIDER` (text): `gemini`, `openai`, or `anthropic`
   - `MODEL` (text): the model ID from step 2
   - `API_KEY` (**Secret**): your key
   - `ALLOWED_ORIGIN` (text): your site's address with no path or trailing slash, such as `https://yourname.github.io`
5. Deploy again. Copy the Worker's URL (it ends in `.workers.dev`).

## 4. Connect the page

In `ai.html`, find this line near the chatbot script and paste your Worker URL:

```js
var CHAT_API_URL = "";   // e.g. "https://ai-chat.yourname.workers.dev"
```

Upload `ai.html` again. The chat status badge should now say **AI mode**.

## Testing and troubleshooting

- Open the page, send "hi", then ask a follow-up like "can you give an example?". The answer should refer to the earlier message.
- Press F12 and open the Console if something fails. A 403 means `ALLOWED_ORIGIN` does not match your site address exactly. A provider status of 400/401/404 usually means a wrong model ID or key.
- The `worker.js` file is safe to put in your repository because it contains no secrets.

## Cost and abuse protection

- Keep `ALLOWED_ORIGIN` set so other websites cannot use your proxy.
- The worker limits message length and history. In Cloudflare you can also add a rate-limiting rule to the Worker.
- If you ever expose a key by accident, delete it at the provider and create a new one.
