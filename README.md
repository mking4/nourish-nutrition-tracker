Nourish — Personal Nutrition Tracker

Nourish is a calm, privacy-first, single-file nutrition tracker built with HTML, Tailwind CSS, and vanilla JavaScript. Designed to prioritize protein and fiber alongside neutral macro and micronutrient references, it runs completely in your browser with zero backend required.

Live Demo

Host it directly via GitHub Pages:
https://<your-username>.github.io/<repo-name>/

Features

Natural-Language Quick Log — Type meals naturally (e.g., "1 packet of oatmeal and an orange" or "2% milk") with an editable Review before saving card showing exact portion assumptions and confidence levels.

Smart LLM Parsing (Optional, Free Tier) — Connect a free Google Gemini API key (gemini-3-flash-preview) in Settings for structured natural-language parsing and up to 2 tappable follow-up questions when portion sizes materially affect protein, fiber, or calories.

Live USDA FoodData Central Lookup (Optional, Free) — Connect a free USDA API key to search hundreds of thousands of Foundation, SR Legacy, Survey (FNDDS), and Branded foods, or swap between top matches right in the review card. Includes a built-in local food database fallback when offline or unconfigured.

Protein & Fiber First — Primary goal cards track daily protein and fiber progress calculated automatically from your profile (with optional manual overrides). Calories, carbs, fat, and 7 DRI micronutrients are tracked neutrally.

One-Tap Re-logging — Save meal templates, re-log yesterday's breakfast, or tap recent foods directly from the Today view.

History & Calendar — Browse past days on a monthly calendar, flag partial days, search entries by name or original text, and edit or delete immutable nutrient snapshots.

Trends & Insights — View 7-, 30-, or 90-day averages (excluding unlogged days), protein distribution by meal, top protein/fiber sources, and micronutrient summaries.

Backup & Export — Full JSON backup/restore and CSV export built into the History tab.

Privacy & Data Storage

Nourish is 100% local and private:

All meal logs, profile metrics, saved meals, and optional API keys are stored strictly in your browser's localStorage (with a window.name fallback for sandboxed iframes).

No data is ever sent to a third-party backend or committed to this repository.

API calls go directly from your browser to Google Gemini and/or USDA FoodData Central using your own personal keys.

Getting Started

Deploy with GitHub Pages

Fork or clone this repository containing index.html.

Go to Settings → Pages → Build and deployment.

Select the main branch and / (root) folder, then click Save.

Or Run Locally

Download index.html and open it directly in any modern browser—no build step, Node.js, or server required.

Optional API Keys

Open the Settings tab in Nourish to paste a free Gemini API key (aistudio.google.com) and/or USDA FoodData Central API key (api.data.gov/signup).

Tech Stack

Frontend: HTML5, Vanilla JavaScript (ES6+), Tailwind CSS (CDN)

Typography: Inter (Google Fonts)

Storage: Browser localStorage (JSON/CSV export)

Optional APIs: Google Gemini API (gemini-3-flash-preview), USDA FoodData Central API

License

MIT — feel free to fork, customize, and use for your own personal tracking or portfolio.
