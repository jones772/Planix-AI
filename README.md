# Planix v2 — AI Construction Planner

Planix is a polished, animated 3-step wizard that generates detailed, structured construction plans using AI. It runs **100% in your browser** — no backend, no server, no data leaves your machine.

---

## What's New in v2

| Feature | v1 | v2 |
|---|---|---|
| AI Providers | OpenAI only | OpenAI + Gemini + Mistral |
| UI | Single form | 3-step animated wizard |
| Language | English only | English + Romanian (bilingual) |
| Output | Numbered list | Structured JSON with KPIs, timeline, phases |
| Export | None | PDF export via window.print() |
| Key validation | None | Live validation with visual states |
| Notifications | Inline error | Animated toast notifications |

---

## How It Works

**Step 1 — Setup**
- Choose your preferred language (English / Romanian)
- Select an AI provider (OpenAI, Gemini, or Mistral)
- Enter your API key — it is validated live before proceeding
- Keys are stored in `sessionStorage` and auto-cleared when the tab closes

**Step 2 — Project Details**
- Project type, surface area, region, budget range, and optional notes

**Step 3 — Results**
- KPI strip: total cost range, duration, effort
- Vertical timeline with phase cards (animated stagger)
- Each phase: name, description, key activities, cost bar, duration, effort
- Collapsible assumptions panel
- Export to PDF with a formatted print layout

---

## Getting an API Key

### OpenAI
1. Go to [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Sign in or create an account, then click **Create new secret key**
3. Key starts with `sk-...`
4. Model used: `gpt-4o-mini`

### Google Gemini
1. Go to [https://aistudio.google.com](https://aistudio.google.com)
2. Sign in with a Google account, then click **Get API key**
3. Key starts with `AIza...`
4. Model used: `gemini-2.0-flash`

### Mistral
1. Go to [https://console.mistral.ai/api-keys](https://console.mistral.ai/api-keys)
2. Create an account, then generate a key
3. Model used: `mistral-small-latest`

---

## Running Locally

No build step, no npm, no Node.js required.

```bash
# Option 1 — open directly
open index.html         # macOS
start index.html        # Windows
xdg-open index.html     # Linux

# Option 2 — serve locally (recommended, avoids CORS edge cases)
python3 -m http.server 8080
# then open http://localhost:8080
```

---

## Deploying to GitHub Pages

1. Push this folder to a GitHub repository
2. Go to **Settings → Pages**
3. Under **Source**, select **Deploy from a branch**
4. Choose **main** branch, **/ (root)** folder
5. Click **Save**

Live at `https://<your-username>.github.io/<repo-name>/` within ~1 minute.

---

## Project Structure

```
planix/
├── index.html   — full 3-step wizard markup, print view
├── style.css    — design system, animations, responsive layout, print styles
├── app.js       — i18n, API integrations, wizard logic, rendering, PDF export
├── README.md    — this file
└── .gitignore
```

---

## Security Notes

- **Never hardcode your API key** in any file
- Keys are stored in `sessionStorage` only — automatically cleared when the tab closes
- **Never commit your API key** — if you accidentally do, rotate it immediately
- `.gitignore` already excludes `.env` files and common key files

---

## Tech Stack

| Layer    | Technology                                  |
|----------|---------------------------------------------|
| Frontend | Pure HTML · CSS · Vanilla JS (no framework) |
| AI       | OpenAI gpt-4o-mini / Gemini 2.0 Flash / Mistral Small |
| Hosting  | GitHub Pages (static)                       |
| Backend  | None                                        |
