<div align="center">
  <img src="assets/akshutube-banner.svg" alt="AkshuTube AI" width="100%" />

  <h1>AkshuTube AI</h1>
  <p><strong>Plan Smarter. Create Faster. Automate YouTube with AI.</strong></p>
  <p>A self-hosted YouTube production platform concept built around AI-assisted planning, media generation, review, and publishing workflows.</p>

  <p>
    <a href="https://github.com/Akshattomar2/Agentic-Youtube-Automation"><img src="https://img.shields.io/badge/GitHub-Repository-181717?logo=github" alt="GitHub repository" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-2ea44f.svg" alt="MIT License" /></a>
    <img src="https://img.shields.io/badge/Node.js-%3E%3D18.17.0-339933?logo=nodedotjs&logoColor=white" alt="Node.js 18.17 or newer" />
    <img src="https://img.shields.io/badge/Express-4.x-000000?logo=express" alt="Express 4" />
    <img src="https://img.shields.io/badge/JavaScript-CommonJS-f7df1e?logo=javascript&logoColor=222" alt="JavaScript" />
  </p>

  <p>
    <a href="#project-status">Project status</a> ·
    <a href="#overview">Overview</a> ·
    <a href="#features">Features</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#configuration">Configuration</a> ·
    <a href="#testing">Testing</a>
  </p>
</div>

---

> [!WARNING]
> **Repository completeness notice:** The current `main` branch is an incomplete source snapshot. It contains the application entry point and package metadata, but it does not contain several directories and modules imported by the entry point or targeted by npm scripts. As a result, the normal application, demo, and test workflows cannot currently be verified and are expected to fail until the missing source files are restored. This README intentionally distinguishes the project's intended capabilities from functionality that can be confirmed in this checkout.

## Project status

AkshuTube AI is documented as an AI-assisted YouTube production system. The repository metadata and `index.js` describe a Node.js/Express application with SQLite, AI-provider integrations, video-production services, and channel-management workflows.

However, a source-tree audit of the current `main` branch found only the root-level project files and one SVG banner. The following implementation directories referenced by `index.js` or `package.json` are not present:

- `agents/`
- `database/`
- `utils/`
- `routes/`
- `schedules/`
- `mcp/`
- `scripts/`
- `tests/`
- `dashboard/`
- `docs/`

The entry point imports modules such as `./utils/logger`, `./database/db`, `./agents/content-strategy-agent`, and `./routes/workspaces-routes`. Those imports cannot resolve in the current branch.

**What this means:** You can inspect the project metadata, configuration template, entry-point code, setup/authentication helper files, and project history. You should not treat the current branch as a verified, runnable release until the missing implementation is restored and the checks below pass.

## Overview

The intended product brings several stages of YouTube production into one self-hosted workspace:

- Plan channel content and research video topics.
- Draft scripts and prepare metadata.
- Generate or source visual and audio assets.
- Assemble and render video projects.
- Review production output before publishing.
- Manage publishing and evaluate channel performance.

The project is designed around human review rather than silently publishing unreviewed generated content. These are the product goals described by the repository's entry point, configuration template, and changelog; the underlying agent and service implementations are not included in the current branch, so their behavior cannot be independently confirmed here.

## Dashboard showcase

The repository currently contains one visual asset:

- [AkshuTube AI banner](assets/akshutube-banner.svg)

There are no tracked dashboard screenshots or demo-artwork files in the current branch. In particular, the paths `assets/screenshots/` and `assets/demo/artwork/` referenced by earlier documentation are absent. No fabricated or remotely sourced screenshots are used in this README.

When genuine screenshots are added to the repository, this section can be expanded to show the dashboard, AI operator, and video-review experience.

## Features and implementation status

The following table separates declared project intent from what can be verified in this checkout.

| Area | Evidence in the current branch | Status |
|---|---|---|
| Node.js application entry point | `index.js` and `package.json` | Present; imports missing modules |
| Express application | Express dependency and `index.js` | Declared; runtime not verified |
| SQLite persistence | `sqlite3` dependency and database imports | Database implementation missing |
| AI content agents | Agent imports and npm script declarations | Agent source files missing |
| AI provider configuration | `.env.example` | Provider adapters not included |
| Video generation and rendering | Media-service imports and configuration examples | Service implementations missing |
| YouTube OAuth and publishing | `googleapis`, `modern-auth.js`, `oauth-server.js` | Full credential and publishing workflow not verified |
| Browser dashboard | Dashboard-related application references | Dashboard assets/source directory missing |
| MCP integration | `mcp` npm script and entry-point references | MCP server source missing |
| Automated tests | `test.js` and npm test scripts | Referenced test modules missing |

The changelog and application entry point refer to capabilities such as content strategy, script writing, thumbnail design, SEO, video production, Shorts repurposing, localization, analytics, audience engagement, and multi-channel workspaces. They are **intended or previously documented capabilities**, not verified working features in the current source snapshot.

## Architecture

The diagram below represents the repository state that can be verified today. It is deliberately not a diagram of an assumed production system.

```mermaid
flowchart TD
    User[Developer or operator] --> Scripts[package.json scripts]
    Scripts --> Entry[index.js]
    Config[.env.example] --> Entry
    Deps[Installed npm dependencies] --> Entry
    Entry --> Express[Express application setup]
    Entry -. imports unavailable .-> Agents[agents/]
    Entry -. imports unavailable .-> Services[utils/]
    Entry -. imports unavailable .-> Database[database/]
    Entry -. imports unavailable .-> Routes[routes/]
    Entry -. imports unavailable .-> Scheduler[schedules/]
    Scripts -. target unavailable .-> MCP[mcp/server.js]
    Scripts -. target unavailable .-> Tests[tests/]
    style Missing fill:#fff4e5,stroke:#b7791f,color:#663c00
    style Agents fill:#fff4e5,stroke:#b7791f,color:#663c00
    style Services fill:#fff4e5,stroke:#b7791f,color:#663c00
    style Database fill:#fff4e5,stroke:#b7791f,color:#663c00
    style Routes fill:#fff4e5,stroke:#b7791f,color:#663c00
    style Scheduler fill:#fff4e5,stroke:#b7791f,color:#663c00
    style MCP fill:#fff4e5,stroke:#b7791f,color:#663c00
    style Tests fill:#fff4e5,stroke:#b7791f,color:#663c00
```

### Technology declared by the package

| Component | Package/configuration evidence |
|---|---|
| Runtime | Node.js `>=18.17.0` |
| Application framework | Express 4 |
| Language/module format | JavaScript / CommonJS |
| Database library | `sqlite3` |
| AI SDKs | OpenAI SDK and Google GenAI SDK |
| Other integrations | Google APIs, Replicate |
| Browser automation/rendering dependency | Playwright |
| Image processing | Sharp |
| Scheduling dependency | node-cron |
| Logging | Winston |

A dependency being present in `package.json` does not by itself prove that a complete feature is wired up or usable.

## Intended production workflow

The product documentation describes the following end-to-end workflow. It is a description of intended behavior, not a runnable tutorial for the incomplete branch.

1. **Configure a channel** — set channel identity, target audience, region, and publishing defaults.
2. **Plan content** — prepare a content strategy and identify topics.
3. **Research a topic** — collect source material and verify factual claims.
4. **Draft a script** — create a structured script for human editing.
5. **Prepare a thumbnail** — create or select visual artwork.
6. **Generate narration and visuals** — configure the chosen speech, image, stock-footage, or video provider.
7. **Render the video** — assemble assets using the intended local media pipeline.
8. **Review the result** — inspect the video, scenes, metadata, and quality checks.
9. **Approve the production** — retain a human approval step before publishing.
10. **Publish or schedule** — connect YouTube credentials and choose the intended publishing settings.
11. **Review analytics** — use performance data to inform future content decisions.

The current branch does not include the agent, database, route, or media-service modules needed to validate these steps. Do not connect production credentials or rely on automated publishing until the implementation is restored and tested.

## Installation

### Prerequisites

- Node.js **18.17.0 or newer**, as declared in `package.json`.
- npm (included with Node.js).
- Git.
- FFmpeg and a compatible browser runtime may be required by the intended media workflow; the exact runtime setup cannot be confirmed from the missing renderer source.

Check your tools:

```bash
node --version
npm --version
git --version
```

### Clone the repository

```bash
git clone https://github.com/Akshattomar2/Agentic-Youtube-Automation.git
cd Agentic-Youtube-Automation
```

### Install locked dependencies

```bash
npm ci
```

The repository includes both `package.json` and `package-lock.json`, so `npm ci` is the reproducible dependency-install command.

### Starting the application

The package declares these commands:

```bash
npm start
npm run demo
```

**Current limitation:** Both commands execute `index.js`. That file imports modules from the missing `utils/`, `database/`, `agents/`, `schedules/`, and `routes/` directories. Therefore, the application and demo are not expected to start successfully from the current branch. These commands are documented as declared scripts, not as verified working launch instructions.

The default port in `.env.example` is `3456`. If the application is restored and a port conflict occurs, change `PORT` in your local `.env` file.

## Configuration

The configuration template is [`.env.example`](.env.example). Create a local copy before adding credentials:

```bash
cp .env.example .env
```

On Windows Command Prompt:

```bat
copy .env.example .env
```

The template contains defaults and commented examples. Uncomment and configure only the variables needed by the implementation you restore. The presence of a variable in the template does not establish that its provider adapter is available in this branch.

### Application settings

| Variable | Template value / purpose |
|---|---|
| `NODE_ENV` | Defaults to `production` |
| `PORT` | Defaults to `3456` |
| `LOG_LEVEL` | Defaults to `info` |
| `CHANNEL_NAME` | Channel display name placeholder |
| `DEFAULT_AUTHOR` | Author name placeholder |
| `TARGET_AUDIENCE` | Audience description placeholder |
| `YOUTUBE_REGION` | Defaults to `US` |
| `DEFAULT_PRIVACY_STATUS` | Defaults to `private` |
| `API_KEY` | Optional API protection key, as described in the template |
| `ANALYTICS_DB_PATH` | Defaults to `./data/analytics.db` |
| `UPLOAD_PATH` | Defaults to `./uploads` |
| `MAX_FILE_SIZE` | Defaults to `52428800` bytes |

### AI and media provider variables

The template includes configuration examples for:

- **Text models:** `OPENAI_API_KEY`, `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, `DEEPSEEK_API_KEY`, `MOONSHOT_API_KEY`, `GLM_API_KEY`, `MIMO_API_KEY`, and `MINIMAX_TEXT_API_KEY`.
- **Local text models:** `OLLAMA_BASE_URL`, `OLLAMA_MODEL`, `LOCAL_LLM_BASE_URL`, and `LOCAL_LLM_MODEL`.
- **Speech:** `TTS_PROVIDER`, `KOKORO_TTS_URL`, `LOCAL_TTS_URL`, `ELEVENLABS_API_KEY`, and related voice settings.
- **Stock media:** `PEXELS_API_KEY` and `PIXABAY_API_KEY`.
- **Video generation:** `REPLICATE_API_TOKEN`, `MINIMAX_API_KEY`, `KLING_ACCESS_KEY`, `KLING_SECRET_KEY`, and `DASHSCOPE_API_KEY`.
- **Media tools:** `FFMPEG_PATH`, `VIDEO_PROVIDER`, and video output settings.
- **YouTube OAuth:** `YOUTUBE_REDIRECT_URI`; the template notes that desktop application credentials are required.

These are configuration examples from the checked-in template. Provider support, model availability, pricing, quotas, and authentication behavior must be confirmed against the corresponding provider implementation and current provider documentation after the missing source modules are restored.

## AI provider guide

The environment template advertises both local and hosted provider options.

| Category | Examples in `.env.example` | Cost note |
|---|---|---|
| Local text inference | Ollama, OpenAI-compatible local endpoint | May avoid per-request hosted API charges; local hardware and setup still have costs |
| Hosted text inference | OpenAI, Gemini, OpenRouter, DeepSeek and others | Provider pricing and quotas apply |
| Local speech | Kokoro-compatible service, Piper, Edge-TTS | Availability and operating costs depend on the chosen service |
| Hosted speech | ElevenLabs and cloud provider speech options | May incur usage charges |
| Stock media | Pexels, Pixabay | Check each service's current API terms and limits |
| Generated video | Replicate, MiniMax, Kling, Gemini, DashScope/Wan | Often usage-based; verify pricing before enabling |

No provider is guaranteed to be free. The adapter source files are not present in this branch, so this table should be treated as a guide to the variables advertised by the configuration template—not a compatibility guarantee.

A provider-specific guide does not currently exist at `docs/providers.md`. Do not rely on older links to that missing file.

## Video generation tutorial

A real, step-by-step generation tutorial cannot be verified until the missing application modules are restored. The intended workflow is:

1. Configure channel settings in the application.
2. Choose a topic and review its sources.
3. Generate and edit the script.
4. Create or select a thumbnail.
5. Configure narration and visual-generation providers.
6. Render the video with the local media pipeline.
7. Inspect the rendered output and scene quality.
8. Approve the production.
9. Connect YouTube OAuth credentials and publish or schedule.
10. Review analytics after publication.

Hosted AI, speech, image, stock-media, and video providers may require separate credentials. YouTube publishing requires valid Google/YouTube OAuth credentials. Do not assume these integrations are operational in the current checkout.

## Demo and screenshots

The package declares `npm run demo`, and `.env.example` contains a commented `DEMO_MODE` setting describing an isolated demo mode. The demo implementation and dashboard assets are absent from the current branch, so demo behavior cannot be confirmed.

Only the banner SVG is currently tracked under `assets/`. Add real, locally stored screenshots before documenting dashboard screens or sample generated artwork. Clearly caption sample artwork as sample material, not as a generated or published video.

## Testing

The following commands are declared in `package.json`:

| Command | Declared purpose | Current source status |
|---|---|---|
| `npm ci` | Install exact locked dependencies | Lockfile is present; installation not run as part of this audit |
| `npm run lint` | Run `eslint .` | Script exists; not executed in this audit |
| `npm test` | Run `node test.js` | `test.js` imports missing modules |
| `npm run test:dashboard` | Run `tests/dashboard.test.js` | Target file is absent |
| `npm run demo` | Run `node index.js --demo` | Entry point imports missing modules |

**No tests are reported as passing.** The commands above were inspected in `package.json`; they were not executed during this documentation audit. Restore the missing implementation and test files before treating the test suite as a release gate.

## Project structure

This is the tracked file layout of the current `main` branch (not an aspirational architecture tree):

```text
.
├── assets/
│   └── akshutube-banner.svg
├── .dockerignore
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── Dockerfile
├── LICENSE
├── README.md
├── docker-compose.yml
├── eslint.config.js
├── index.js
├── modern-auth.js
├── oauth-server.js
├── package-lock.json
├── package.json
├── render.yaml
├── setup.js
└── walkthrough.js
```

The application entry point and several scripts refer to directories that are not currently tracked. Restore those directories from the intended source before using the package scripts.

## Documentation

The following project documents exist in the current branch:

- [Contributing guide](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)
- [MIT license](LICENSE)
- [Environment template](.env.example)
- [Dockerfile](Dockerfile)
- [Docker Compose configuration](docker-compose.yml)
- [Render deployment configuration](render.yaml)

The following links appeared in earlier documentation but do **not** exist in the current branch:

- `docs/features.md`
- `docs/providers.md`
- `docs/api.md`
- `docs/troubleshooting.md)

They have intentionally not been linked as if they were available.

## Security

- Never commit API keys, OAuth client secrets, access tokens, or private credentials.
- Keep local `.env` files out of version control. The checked-in `.gitignore` excludes `.env`, `.env.local`, and `.env.production`.
- The ignore rules also cover credential/token files, database files, logs, uploads, and generated media.
- Use placeholder values in examples; never paste real secrets into README files, issues, or screenshots.
- Keep YouTube publishing approval under human control and review the final video, metadata, permissions, and visibility before publishing.
- Follow YouTube policies, copyright rules, provider terms, and applicable synthetic-media disclosure requirements.
- If exposing a local instance beyond localhost, review the host binding and API-key configuration first.

## Troubleshooting

Because the core modules are absent, the most important current troubleshooting step is to verify that the source tree is complete.

| Symptom | What to check |
|---|---|
| `Cannot find module './utils/...'` | The referenced `utils/` source directory is missing from this branch. Restore the intended source files. |
| `Cannot find module './database/db'` | Restore the database implementation; the `sqlite3` dependency alone is not the database layer. |
| Agent or route import errors | Restore the `agents/` and `routes/` directories referenced by `index.js`. |
| `npm run test:dashboard` cannot find its test file | The declared `tests/dashboard.test.js` target is absent. |
| `npm run mcp` cannot find its entry point | The declared `mcp/server.js` target is absent. |
| Port already in use | After restoring the app, set an unused `PORT` value in your local `.env`. The template default is `3456`. |
| Provider authentication fails | Check the selected provider's API key, endpoint, model availability, and current account limits once its adapter is restored. |
| YouTube OAuth fails | Verify the Google OAuth application type, redirect URI, and authorized test users. The full credential manager is not present in this branch. |
| FFmpeg or browser rendering fails | Verify that FFmpeg and the required Playwright browser are installed and that the restored renderer's configured paths are valid. |

Do not work around missing source imports by creating empty placeholder modules; restore the real implementations so the application behavior remains intact.

## Contributing

Contributions are welcome. Before submitting a change:

1. Fork the repository.
2. Create a focused branch.
3. Install dependencies with `npm ci`.
4. Make a small, reviewable change.
5. Run the relevant lint and test commands when the source tree is complete.
6. Include reproduction steps for bug fixes and screenshots only when they show the real application.
7. Open a pull request describing the change and its verification status.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the repository's contribution guidance. Because the current checkout is incomplete, restore the missing project modules before attempting feature development or relying on the documented test scripts.

## Maintainer and attribution

Maintained and customized by **[Akshat Singh Tomar](https://github.com/Akshattomar2)**.

This repository identifies itself as a customized adaptation of the open-source [youtube-automation-agent](https://github.com/darkzOGx/youtube-automation-agent). The MIT license and attribution notice are retained in this distribution. The current branch contains the [LICENSE](LICENSE) file; review upstream and third-party notices when restoring or redistributing source and assets.

---

<div align="center">
  <strong>AkshuTube AI</strong><br />
  <sub>Plan smarter · Create faster · Review carefully · Publish with control</sub><br /><br />
  <a href="https://github.com/Akshattomar2/Agentic-Youtube-Automation">View repository</a>
</div>
