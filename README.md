# VisionOS 2027 — AI-Powered Personal Growth Dashboard

![VisionOS 2027 promotional cover](assets/cover.png)

VisionOS transforms aspirations into measurable goals with a personal vision board, quarterly milestones, progress tracking, and weekly reflection.

**Live demo:** https://visionos-2027-growth-dashboard.finitekoala128.chatgpt.site/

Built for the Handshake AI Skills Studio × OpenAI 2027 Vision Board Challenge.

## Features
- Create, update, and delete goals in seven categories.
- Track quarterly milestones and overall completion.
- Generate a planning prompt, use ChatGPT to produce a JSON goal plan, preview it, and import it.
- Keep a weekly reflection journal.
- Export goals and reflections as JSON.

## Technology
HTML5, CSS3, vanilla JavaScript, browser localStorage. No installation, build pipeline, or API keys required.

## Run locally
From the repository root:

```powershell
python -m http.server 8000
```

Open http://localhost:8000 in your browser.

## Deploy with GitHub Pages
Push to the main branch, then in the repository open Settings → Pages → Build and deployment → Deploy from a branch. Select main and / (root), then Save.

## Privacy and AI
Data is stored locally in the browser, not synced across devices. Export before clearing browser data. The AI workflow uses ChatGPT with an explicit copy-and-paste prompt/JSON handoff, not a direct OpenAI API call. No API key is included or needed. Avoid sharing sensitive personal or work information in prompts.

The cover image is promotional artwork, not an exact application screenshot.
