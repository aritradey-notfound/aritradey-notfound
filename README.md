<div align="center">
  <img src="https://raw.githubusercontent.com/aritradey-notfound/aritradey-notfound/output/profile-pixel-transition.gif" width="128" alt="Pixel-block transition animation of my GitHub profile picture">
  <h1>Hi, I'm Aritra 👋</h1>
  <p>I'm learning by building useful web apps, APIs, and AI-powered tools.</p>
  <p>
    <a href="https://github.com/aritradey-notfound">GitHub</a> ·
    <a href="https://github.com/aritradey-notfound?tab=repositories">Projects</a>
  </p>
</div>

## About

I enjoy working across the stack: shaping a clear interface, building backend services, connecting AI APIs, and thinking through data and deployment.

## Projects and technology

The table below summarizes technologies visible in each repository. AI models and providers marked configurable depend on environment settings.

| Project | Backend | Frontend | API / integrations | Database | AI models | Languages | Apps and tools |
|---|---|---|---|---|---|---|---|
| [LearnMate AI](https://github.com/hironbiswas57-droid/LEARNINGBUDDY) | Python standard-library HTTP server and service modules | React, Vite, Tailwind CSS; HTML/CSS/JavaScript landing page | Versioned REST API (`/api/v1`); configurable OpenAI-compatible tutor/reviewer adapter; optional Tally, Airtable, Slack, and Vapi integrations | SQLite, SQL migrations, FTS5 search | Mock provider by default; configurable tutor and reviewer model through environment settings (deployment can use Hugging Face's OpenAI-compatible endpoint) | Python, JavaScript, HTML, CSS, SQL | Docker, Render, GitHub Actions, Vite |
| [Stillwell](https://github.com/hironbiswas57-droid/mentalhealthmodel_) | Node.js 22+, Express | React, Vite, Lucide React | Express REST endpoints for accounts, chat, and memory; Hugging Face Inference Providers | SQLite via Node's built-in `node:sqlite`; encrypted account-scoped memory | `openai/gpt-oss-20b:fastest` via Hugging Face Inference Providers | JavaScript, JSX, HTML, CSS, SQL | Docker Compose, Caddy, Vite |

## Skills shown in my projects

These are areas I have been practicing through the code and features in the linked repositories.

| Skill area | LearnMate AI | Stillwell |
|---|---|---|
| Backend and API development | Python HTTP server, service modules, versioned REST routes | Express server and REST routes for chat, authentication, and memory |
| Frontend development | React learning workspace, Vite build, Tailwind styling | React interface, Vite, responsive chat and account screens |
| Database design | SQLite schema migrations, learner records, FTS5 search | SQLite schema, account-scoped records, encrypted message storage |
| AI integration | Provider-neutral tutor/reviewer adapter; configurable OpenAI-compatible chat completions | Hugging Face inference calls using the configured GPT-OSS model |
| Security and privacy | Authentication, authorization, rate limiting, evidence/reviewer status, private document retrieval | AES-256-GCM encryption, scrypt password hashing, secure sessions, consent controls |
| Deployment and tooling | Docker image, Render configuration, GitHub Actions workflows | Docker Compose, Caddy HTTPS proxy, environment-based setup |
| Research and retrieval | Curiosity and study flows, science library, lexical/FTS retrieval | Recent-message context for opted-in accounts |

## Skills I'm building

- Full-stack application design with React and Python/Node.js backends
- REST API design and integration with configurable AI providers
- SQL data modeling and SQLite-backed features
- Authentication, privacy, and application security fundamentals
- Containerized deployment and automated GitHub workflows

## GitHub contribution snake

The workflow in this repository refreshes the snake on a schedule and when `main` changes. The first image appears after the workflow completes successfully.

![GitHub contribution snake](https://raw.githubusercontent.com/aritradey-notfound/aritradey-notfound/output/github-contribution-grid-snake.svg)

---

*Project details are summarized from the repositories linked above; configurable services may differ between local development and deployment.*
