<div align="center">
  <img src="assets/akshutube-banner.svg" alt="AkshuTube AI — create, review and publish videos with AI" width="100%" />

  <p><strong>Your self-hosted AI video studio for YouTube.</strong><br />Turn an idea, article or GitHub repository into a narrated video, review every scene, create Shorts and publish only when you approve.</p>

  <p>
    <a href="https://github.com/Akshattomar2/Agentic-Youtube-Automation"><img src="https://img.shields.io/badge/GitHub-Akshattomar2-181717?logo=github" alt="GitHub repository" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2ea44f.svg" alt="MIT license" /></a>
    <img src="https://img.shields.io/badge/Node.js-18.17%2B-339933?logo=nodedotjs&logoColor=white" alt="Node.js 18.17 or newer" />
    <img src="https://img.shields.io/badge/Self--hosted-Yes-7c3aed" alt="Self-hosted" />
    <img src="https://img.shields.io/badge/Publishing-Approval--first-ff6b35" alt="Approval-first publishing" />
  </p>

  <p><a href="#-quick-start">Quick start</a> · <a href="#-what-you-can-do">Features</a> · <a href="#-setup-guide">Setup guide</a> · <a href="#-ai-providers-and-costs">Providers & costs</a> · <a href="#-documentation">Documentation</a></p>
</div>

---

## ✨ Welcome to AkshuTube AI

AkshuTube AI brings the video-production workflow into one local dashboard. Plan a channel, research ideas, generate scripts and narration, assemble videos, review the result, repurpose it into Shorts and track performance after publishing.

**You stay in control:** videos wait for human review and approval before publishing. Demo and simulated content is clearly separated from real productions.

## 🖥️ Take a look inside

### Your video command center

<p align="center">
  <a href="assets/screenshots/studio-overview.png"><img src="assets/screenshots/studio-overview.png" alt="AkshuTube AI dashboard overview with review queue, generation jobs and upcoming releases" width="100%" /></a>
</p>
<p align="center"><sub>Overview · Review queue · Generation progress · Upcoming releases</sub></p>

### Plan with the AI operator

<p align="center">
  <a href="assets/screenshots/studio-operator.png"><img src="assets/screenshots/studio-operator.png" alt="AI operator workspace for channel strategy and video planning" width="100%" /></a>
</p>
<p align="center"><sub>Set your channel goals and let the operator prepare a plan for your review.</sub></p>

### Review before you publish

<p align="center">
  <a href="assets/screenshots/studio-review.png"><img src="assets/screenshots/studio-review.png" alt="Video review studio with preview, quality checks and publishing controls" width="100%" /></a>
</p>
<p align="center"><sub>Inspect the video, scenes, metadata and quality checks before approving it.</sub></p>

### Sample visual assets

<p align="center">
  <img src="assets/demo/artwork/concorde.jpg" alt="Concorde aircraft above clouds" width="24%" />
  <img src="assets/demo/artwork/ocean.jpg" alt="Underwater data center concept" width="24%" />
  <img src="assets/demo/artwork/bridge.jpg" alt="Golden Gate Bridge in fog" width="24%" />
  <img src="assets/demo/artwork/subway.jpg" alt="Historic underground subway concept" width="24%" />
</p>
<p align="center"><sub>Bundled demo artwork used to preview the workflow. These are sample visuals, not proof of published channel results.</sub></p>

> **Screenshot and asset note:** The dashboard screenshots and demo artwork above are included in this repository's `assets/` folder and are retained from the upstream project. They illustrate the bundled interface and demo experience; they are not represented as original screenshots created by the maintainer.

---

## 🚀 Quick start

You can explore the dashboard in demo mode without an AI API key or YouTube account.

### 1. Install the prerequisites

- **Node.js 20 or newer** is recommended (the package declares Node.js `18.17+`).
- **npm**, included with Node.js.
- **Git** to clone the repository.

Check your installation:

```bash
node --version
npm --version
git --version
```

### 2. Download the project

```bash
git clone https://github.com/Akshattomar2/Agentic-Youtube-Automation.git
cd Agentic-Youtube-Automation
```

### 3. Install dependencies

```bash
npm ci
```

### 4. Launch the demo

```bash
npm run demo
```

Open **http://localhost:3456** in your browser. Explore the sample channel, review sample productions and navigate the dashboard. Demo mode uses temporary data and keeps YouTube publishing disabled.

To stop the server, return to the terminal and press **Ctrl + C**.

---

## 🧭 Setup guide: create your first real video

When you're ready to generate a real video, follow these steps.

### Step 1 — Install the browser renderer

The local video renderer uses Chromium and FFmpeg. Install the Playwright browser once:

```bash
npx playwright install chromium
```

The optional `ffmpeg-static` package is included as a dependency and normally provides FFmpeg. If your system cannot find it, install FFmpeg separately or set `FFMPEG_PATH` to its executable.

### Step 2 — Configure an AI provider

Run the interactive setup:

```bash
npm run walkthrough
```

Choose a text provider and enter its API key when prompted. You can skip YouTube connection during the first setup. A provider with text and speech support can cover script writing and narration; otherwise, configure a separate narration provider.

You can also copy `.env.example` to `.env` and configure the variables manually. **Never commit `.env`, API keys, OAuth credentials or `config/credentials.json` to GitHub.**

### Step 3 — Start AkshuTube AI

```bash
npm start
```

Open **http://localhost:3456**.

### Step 4 — Configure your channel

In the dashboard:

1. Open **Channel setup**.
2. Set your channel name, target audience, content style, voice and preferred language.
3. Choose your visual style, caption preferences and review settings.
4. Save your configuration.

### Step 5 — Generate a video

1. Select **Create video**.
2. Enter a topic or import a public article / supported URL.
3. Choose a content recipe and start generation.
4. Track progress from **Overview** or **Pipeline**.
5. Open the finished production to preview or download the MP4.

### Step 6 — Review and approve

Check the narration, visuals, captions, sources, metadata and media rights. Fix or regenerate anything that needs attention. The app is designed around an approval-first workflow: review the production and explicitly approve it before scheduling or publishing.

### Step 7 — Connect YouTube (optional)

You do **not** need YouTube OAuth to create and download an MP4. Connect a channel only when you want YouTube publishing, scheduling or channel analytics:

1. Create or select a project in Google Cloud Console.
2. Enable **YouTube Data API v3** and **YouTube Analytics API**.
3. Configure the OAuth consent screen and add your Google account as a test user if the app is in testing mode.
4. Create an OAuth client ID suitable for the app's documented local flow.
5. Complete the YouTube connection in the setup walkthrough and authorize the channel.

See the [provider guide](docs/providers.md), [HTTP API guide](docs/api.md) and [troubleshooting guide](docs/troubleshooting.md) for details.

---

## 🏗️ Application architecture

AkshuTube AI is a Node.js application with a browser dashboard and a local SQLite workspace. The existing implementation is organized around independent pipeline agents and shared services:

```mermaid
flowchart TD
  U[Creator] --> D[Dashboard]
  D --> API[Express API / index.js]
  API --> OP[AI Operator & Job Workflow]
  OP --> A[Strategy · Script · Thumbnail · SEO agents]
  A --> P[Production & Review Services]
  P --> R[Chromium + FFmpeg Renderer]
  P --> DB[(SQLite workspace database)]
  P --> H[Human approval gate]
  H --> Y[YouTube OAuth / Publishing]
  Y --> AN[Analytics & Learning]
  API --> MCP[MCP Server]
```

The dashboard and API are served by the same application process. Workspace-scoped services use isolated local data stores; the MCP server is an optional separate process. External AI, stock-media, video-generation and YouTube capabilities depend on the provider credentials and permissions configured by the operator.

## 🔁 Typical production workflow

1. **Plan:** configure a channel and create a strategy or select a channel recipe.
2. **Research and write:** use the strategy and script agents, optionally ingesting a public URL or repository.
3. **Create media:** generate narration, visuals and a thumbnail with configured providers; local slideshow rendering remains the baseline path.
4. **Render:** assemble the production locally with the configured Chromium/FFmpeg toolchain.
5. **Review:** inspect the preview, captions, metadata, evidence and readiness checks in Review Studio.
6. **Approve:** explicitly approve the production before it can enter the publishing workflow.
7. **Publish and learn:** connect YouTube OAuth for publishing/analytics, then review performance and approve future learning recommendations.

> Provider availability, model IDs, quotas and pricing change independently of this repository. Treat a configured provider as available only after a successful readiness probe or real request. Demo mode is isolated and does not validate paid-provider or YouTube connectivity.

## 🎬 What you can do

| Area | Capabilities |
|---|---|
| **Channel planning** | Manage separate channel workspaces, audience settings, content pillars, publishing cadence and ideas. |
| **AI operator** | Build an editorial plan, research opportunities and prepare video tasks for review. |
| **Video production** | Generate hooks, scripts, narration, visuals, titles, descriptions, tags and thumbnails. |
| **Local rendering** | Assemble MP4 videos using Chromium and FFmpeg; use generated clips in supported hybrid workflows. |
| **Review studio** | Inspect scenes, evidence, media rights, captions, metadata and quality checks; repair individual scenes. |
| **Shorts** | Repurpose long-form productions into vertical 9:16 clips with captions. |
| **Localization** | Translate metadata and captions and create dubbed editions with supported providers. |
| **Publishing** | Schedule and publish approved videos after YouTube is connected. |
| **Analytics & learning** | Review channel performance and approve evidence-based recommendations for future content. |
| **Engagement** | Organize comments and prepare suggested replies for human review. |
| **Multi-platform exports** | Prepare distribution packs for platforms such as Instagram Reels, TikTok, X and LinkedIn. External posting may still be manual. |

---

## 🧠 AI providers and costs

AkshuTube AI is self-hosted, but **self-hosted does not automatically mean every generation is free**. The dashboard and local rendering can run on your computer; hosted AI providers may charge for text, speech, image or video requests.

| Workflow | Options |
|---|---|
| Text and scripts | Google Gemini, OpenAI, OpenRouter, DeepSeek and other configured providers; local options such as Ollama are also documented. |
| Narration | Gemini TTS, OpenAI speech, ElevenLabs, Kokoro-compatible services, Piper and Edge-TTS. |
| Images and footage | Supported image providers, Pexels / Pixabay stock footage and bundled demo artwork. |
| Video clips | Supported third-party video-generation adapters; usage is provider-dependent and may be paid. |
| Video assembly | Local Chromium + FFmpeg rendering. |

**To keep initial costs low:** start with demo mode, then use a local text model and local narration setup where practical. Keep generated video providers disabled until you understand their pricing. Check each provider's current pricing, quotas and regional availability before adding a payment method.

See [AI provider setup](docs/providers.md) for provider-specific configuration and [`.env.example`](.env.example) for available environment variables.

---

## 🛠️ Useful commands

| Command | Purpose |
|---|---|
| `npm run demo` | Launch an isolated demo with publishing disabled. |
| `npm run walkthrough` | Configure providers and channel credentials interactively. |
| `npm start` | Start the normal dashboard and API server. |
| `npm test` | Run the project's system test suite. |
| `npm run test:dashboard` | Run dashboard tests. |
| `npm run lint` | Run ESLint. |
| `npm run docs:screenshots` | Capture dashboard screenshots from the local demo workflow. |
| `npm run mcp` | Start the MCP server. |

---

## 📚 Documentation

- [Feature guide](docs/features.md)
- [AI provider setup](docs/providers.md)
- [HTTP API](docs/api.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Changelog](CHANGELOG.md)
- [Contributing guide](CONTRIBUTING.md)

## 🔐 Security and responsible use

- Keep API keys, OAuth secrets, database files and generated private media out of public commits.
- Use `.env.example` as a template; create your own local `.env` file.
- Review factual claims, source evidence, media rights and synthetic-media disclosure requirements before publishing.
- Follow YouTube's Terms of Service, Community Guidelines and applicable copyright rules.
- Do not automate spam, impersonation, misleading content or unauthorized uploads.

## 🧩 Project structure

```text
.
├── agents/                 # Strategy, scripts, thumbnails, SEO and publishing agents
├── assets/                 # Dashboard screenshots and demo artwork
├── dashboard/              # Web dashboard UI
├── database/               # SQLite schema and data access
├── docs/                   # Feature, provider, API and troubleshooting guides
├── mcp/                    # Model Context Protocol server and agent definitions
├── routes/                 # API routes
├── schedules/              # Scheduled automation tasks
├── tests/                  # Automated tests
├── utils/                  # AI, media, rendering and automation services
├── .env.example            # Safe configuration template
├── index.js                # Application entry point
└── package.json            # Dependencies and npm scripts
```

## 👤 Maintainer and project attribution

Maintained and customized by **[Akshat Singh Tomar](https://github.com/Akshattomar2)**.

This repository is a customized adaptation of the open-source [youtube-automation-agent](https://github.com/darkzOGx/youtube-automation-agent). The upstream MIT license and relevant notices are retained in this distribution. The screenshots and demo artwork are included from the upstream project as part of the adapted codebase. This attribution does not imply that the maintainer authored the upstream project or created those original assets.

If you build on this adaptation, retain the applicable license and attribution notices and review third-party provider terms for your own use.

---

<div align="center">
  <strong>AkshuTube AI</strong><br />
  <sub>Plan smarter · Create faster · Review carefully · Publish with control</sub><br /><br />
  <a href="https://github.com/Akshattomar2/Agentic-Youtube-Automation">View repository</a>
</div>
