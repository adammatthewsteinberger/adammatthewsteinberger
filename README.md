<a href="https://github.com/the-vibey-project/vibey"><img src="assets/banner.png" width="100%" alt="vibey: your AI principal software engineer. pip install vibey-engine. Contributors welcome."></a>

# Adam Matthew Steinberger

**Staff Software Engineer — AI platforms, identity, and agent orchestration.** I build the infrastructure that lets AI run inside organizations that have to answer for it: secretless identity, policy-enforced model gateways, and audit trails that hold up to review. I also maintain **[vibey](https://github.com/the-vibey-project/vibey)**, a free and open-source AI principal software engineer: a copilot for your Claude Code or Codex session that takes work from the first question to reviewed code. I also make **[engineering-influence](https://github.com/the-vibey-project/engineering-influence)**, which turns an idea into a complete, publish-ready book in about 9 to 12 hours, and **[arcadia](https://github.com/the-vibey-project/arcadia)**, the engine behind my course site, [Learn with Adam](https://learnwithadam.matthewsteinberger.com).

[![pip install vibey-engine](https://img.shields.io/pypi/v/vibey-engine?style=flat-square&label=pip%20install%20vibey-engine&color=6f42c1)](https://pypi.org/project/vibey-engine/) [![engineering-influence on PyPI](https://img.shields.io/pypi/v/engineering-influence?style=flat-square&label=engineering-influence&color=b45309)](https://pypi.org/project/engineering-influence/) [![Learn with Adam](https://img.shields.io/badge/Learn%20with%20Adam-first%20chapter%20free-0e7490?style=flat-square)](https://learnwithadam.matthewsteinberger.com) [![Research paper](https://img.shields.io/badge/paper-HTML%20%C2%B7%20PDF-0a7ea4?style=flat-square)](https://the-vibey-project.github.io/vibey/main/paper/) [![Fixed-scope projects](https://img.shields.io/badge/freelance-fixed--scope%20projects-9a6700?style=flat-square)](https://vibewithadam.matthewsteinberger.com/freelance) [![Open to Staff+ roles](https://img.shields.io/badge/open%20to-Staff%2B%20roles-1a7f37?style=flat-square)](https://vibewithadam.matthewsteinberger.com/hire-me) [![Résumé (PDF)](https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-0969da?style=flat-square)](https://github.com/adammatthewsteinberger/resume/raw/HEAD/adam-steinberger-resume.pdf) [![LinkedIn](https://img.shields.io/badge/LinkedIn-adammatthewsteinberger-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adammatthewsteinberger/)

Albany, New York · Greenville, South Carolina · US remote · [adam@matthewsteinberger.com](mailto:adam@matthewsteinberger.com)

**Find your way in:** [FOSS developers](#contribute) · [freelancers](#fixed-scope-projects-built-from-work-already-delivered) · [universities and academia](#who-this-is-for) · [governments and militaries](#who-this-is-for) · [non-profit orgs](#who-this-is-for) · [industry teams](#open-to-staff-roles)

## vibey: your AI principal software engineer

AI coding agents write code fast. Shipping it well still takes an engineer. vibey is that engineer: free, open source, and a copilot for the Claude Code or Codex session you already use. It asks first, builds in isolation, checks its work, and leaves the last word to you. Version 1.0.1, released in December 2026, is the first stable release.

```bash
curl -fsSL https://raw.githubusercontent.com/the-vibey-project/vibey/main/scripts/install.sh | sh -s -- --full
vibey doctor    # says what is ready and what still needs you
vibey connect   # plugs vibey into the assistant you already use
```

macOS or Linux. The installer sets up vibey, PostgreSQL, RabbitMQ and a local model of roughly 12 GB, and takes about 15 minutes plus the download. Prefer to place each part yourself? Start from `uv tool install 'vibey-engine[hub]'` and the [install guide](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/install.md).

Then say it in one sentence: *"use vibey to build me a mobile app for ordering pizza online."* The [one-sentence guide](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/say-it-in-one-sentence.md) shows what happens next.

- **It asks before it builds.** vibey questions you until the specification is testable, then plans the work. Nothing is built until you accept the design.
- **It builds in isolation.** Each piece gets its own git worktree. vibey runs the checks, repairs what fails, and puts the result on an integration branch, never on your main branch.
- **Nothing is lost when an agent dies.** Every decision, finding and handoff is a row in an append-only PostgreSQL ledger, and workers claim jobs under `FOR UPDATE SKIP LOCKED` leases. The chaos test gives 8 workers 500 jobs, abandons about one claim in five, and passes only if no job is lost and none is committed twice.
- **The record can't be quietly rewritten.** The database refuses every update and delete on the ledger, and a SHA-256 hash chain over its events makes any edit visible.
- **You choose the model.** The default engine is the Claude Code CLI, on your own account; Codex is the other paid engine. A local model (GPT-OSS 20B on Ollama) is opt-in: [switch it on](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/local-models-ollama.md) and build work goes to it first, at no cost per token. It needs 24 GB of memory and is slower and weaker than the paid engines.
- **You set the spending cap.** There is none by default. Add `--max-cycle-dollars` and vibey stops for your answer before it starts another session past the cap.
- **It is held to its own gates.** Eight of vibey's nine code layers must keep 100% branch coverage (the terminal interface is the exception), every hard call is argued in an architecture decision record, and releases publish to PyPI through trusted publishing with no stored token.

One limit worth knowing first: the full pipeline was validated live on an earlier set of engines, and that run has not been repeated on today's. The README lists [the rest](https://github.com/the-vibey-project/vibey#limits).

**Read the design before the code:** [research paper](https://the-vibey-project.github.io/vibey/main/paper/) ([PDF](https://the-vibey-project.github.io/vibey/main/paper.pdf)) · [documentation book](https://the-vibey-project.github.io/vibey/main/) ([PDF](https://the-vibey-project.github.io/vibey/main/book.pdf)) · [architecture decisions](https://github.com/the-vibey-project/vibey/tree/develop/docs/architecture/decisions)

| One install, the whole family | What it does |
|---|---|
| [vibey](https://github.com/the-vibey-project/vibey/tree/develop/src/vibey) | The engineer itself: design, build, review, and opt-in deployment, from a chat, an editor or the command line. |
| [Engines](https://github.com/the-vibey-project/vibey/tree/develop/src/vibey/domain) | `claudeloop` (Claude Code, the default) and `codexloop` for the paid agents; `gptossloop` and `qwenloop` for local open-weight models, both opt-in. Each one tells an exhausted rate-limit window apart from exhausted credits. |
| [`vibey-gh`](https://github.com/the-vibey-project/vibey/tree/develop/docs/gh) | Release automation for any GitHub repository: provenance, exact-head AI review, a merge train, and branch promotion. This profile repo runs it. |
| [`vibey-skills`](https://github.com/the-vibey-project/vibey/tree/develop/plugins) | A Claude Code plugin marketplace of Agent Skills in which every claim cites its source. |
| [`vibey-bootstrap`](https://github.com/the-vibey-project/vibey/tree/develop/docs/bootstrap) | Azure, telemetry, configuration and Service Bus foundations, solved once. |

You don't have to live in the terminal. `vibey connect` works with Claude Code, Claude Desktop, Codex, Cursor, VS Code, Gemini CLI and Zed, and the questions come to you in that chat. Accepting the design and answering anything about money stay on your own computer.

### Contribute

The project is small enough that one good pull request gets noticed. The CI gates handle formatting, coverage and layering, so review can stay on your design.

1. **Say hello or ask anything** in [Discussions](https://github.com/the-vibey-project/vibey/discussions). No question is too basic.
2. **Pick something from the [open issues](https://github.com/the-vibey-project/vibey/issues).** Reports from a real project are the most useful ones: take something you care about from the first question to the review and say where it broke. Comment before you start anything large, so we can agree on the shape first.
3. **Set up with the [contributing guide](https://github.com/the-vibey-project/vibey/blob/develop/CONTRIBUTING.md):** fork, clone, then `uv run --extra dev vibey-gh setup` installs the dependencies and hooks and checks your local PostgreSQL. The [first-hour walkthrough](https://github.com/the-vibey-project/vibey/blob/develop/CONTRIBUTING.md#your-first-hour) goes command by command, from clone to pull request. A push runs the tests your change can affect; CI runs the full set.
4. **Open a pull request against `develop`.** Use Conventional Commits; the provenance hook adds the trailer for you.

Rather talk first? Email me or start at **[/join-me](https://vibewithadam.matthewsteinberger.com/join-me)**. Contributors in Albany, in Greenville, and anywhere in the US are welcome, and I'm glad to pair on a first change.

Also mine, and deliberately not serious: **[clippy-pet](https://github.com/the-vibey-project/clippy-pet)**, an animated paperclip for the ChatGPT desktop app and Codex CLI.

## Who this is for

Six tracks, in the order I give them my time:

1. **FOSS developers.** Help build vibey: clone it, run the gates, pick an issue, and open a pull request against `develop`. **[Start with Contribute →](#contribute)**
2. **Freelancers.** Fixed-scope packages built from work already delivered, and tooling to deliver for your own clients. **[See the packages →](#fixed-scope-projects-built-from-work-already-delivered)**
3. **Universities and academia.** A research paper that states the model formally, the whole documentation as a book, a citation file, and open-licensed code to reproduce, teach with, and extend. **[The paper and the book →](https://vibewithadam.matthewsteinberger.com/join-me#academia)**
4. **Governments and militaries.** An append-only ledger you can audit, provenance on every commit, review bound to the exact code it examined, and a local model you can switch on to keep model calls on your own hardware. **[What vibey offers →](https://vibewithadam.matthewsteinberger.com/join-me#governments)**
5. **Non-profit orgs.** MIT licensed with nothing to subscribe to, a spending cap you set, a local model you can switch on, your own hardware, and an append-only ledger that can answer to a board or a funder. **[What vibey offers nonprofits →](https://vibewithadam.matthewsteinberger.com/join-me#nonprofits)**
6. **Industry teams.** Staff+ roles in AI platform, identity, and forward-deployed engineering, including regulated and public-sector work. **[Open to Staff+ roles →](#open-to-staff-roles)**

Tracks 3 to 5 describe what vibey offers, and each claim on those pages links to its source in the repository. I claim no university, government, military, or non-profit customer, partnership, grant, contract, clearance, accreditation, or endorsement for vibey.

## engineering-influence: an idea in, a publish-ready book out

[**engineering-influence**](https://github.com/the-vibey-project/engineering-influence) is a finished, MIT-licensed pipeline that writes a complete book, non-fiction or a novel, with nobody in the loop. It takes about 9 to 12 hours per book and hands back the files Amazon KDP asks for. A free model running on your own machine does the writing by default.

```bash
curl -fsSL https://raw.githubusercontent.com/the-vibey-project/engineering-influence/main/install.sh | sh
ei book create --kind nonfiction "how to keep herbs alive indoors" --budget-usd 5 --out ./my-book
```

- **Stations, not one long prompt.** A book moves through a brief, research, an outline, a draft of each chapter, editing passes and typesetting. Each stage writes down what it made, so a crash, a closed laptop or a provider at capacity costs nothing: `--resume` starts at the next stage and never pays for a finished one twice.
- **Claims are checked in code.** A non-fiction claim stays as written only when a page the pipeline read quotes support for it word for word. Unsupported claims are softened or removed and listed in the quality report. Scripture quotations are checked against bundled translations, and a novel gets a continuity pass against its story bible.
- **A real publishing package.** The interior PDF is typeset with LaTeX to KDP's trim and gutter, with an EPUB, an ebook cover, a paperback wrap cut to the exact page count, a listing with seven keywords, and a quality report that passes or fails the book. An optional audiobook phase adds an ACX text export or local narration.
- **Spend is capped.** A run takes a budget, estimates before it starts, and stops to ask rather than overspend. Exit codes tell a script or an agent exactly what happened.
- **Six ways in.** CLI, REST API, Python SDK, MCP server, Agent Client Protocol and signed webhooks all sit on one controller layer, and the [agent guide](https://github.com/the-vibey-project/engineering-influence/blob/main/docs/AGENTS_DRIVING.md) lets Claude Code drive a run end to end.
- **Held to the same bar as vibey.** Released as `engineering-influence` on [PyPI](https://pypi.org/project/engineering-influence/), with architecture decision records, import-linter-enforced layers, a threat model, and a 100% line and branch coverage gate on the core and the SDK.

It does not replace the author. Checks catch a broken file, not a dull chapter, and nothing uploads to KDP for you (KDP has no publishing API), so a person reads the book and uploads it. **[Read the docs](https://github.com/the-vibey-project/engineering-influence/blob/main/docs/GETTING_STARTED.md)** · **[Books and KDP, exactly](https://github.com/the-vibey-project/engineering-influence/blob/main/docs/BOOKS_AND_KDP.md)**

## Learn with Adam: short courses from the books and the code

[**Learn with Adam**](https://learnwithadam.matthewsteinberger.com) turns my books and my code into five-minute lessons you can read, flip through as slides, or listen to. The first chapter of every course is free, with no account needed.

- **Faith and culture.** Book studies of [Encountering Messiah](https://learnwithadam.matthewsteinberger.com/courses/encountering-messiah), [Engineering Influence](https://learnwithadam.matthewsteinberger.com/courses/engineering-influence) and [The Autistic Gospel](https://learnwithadam.matthewsteinberger.com/courses/the-autistic-gospel).
- **Faith and technology.** [Faith & Technology](https://learnwithadam.matthewsteinberger.com/courses/faith-and-technology), the essays from [my site](https://vibewithadam.matthewsteinberger.com/essays) as a reading track.
- **Code and AI.** Build-alongs from real projects: [Orchestrating AI Coding Agents](https://learnwithadam.matthewsteinberger.com/courses/orchestrating-ai-coding-agents), built from vibey's paper, its decisions and its hands-on guides, and [Self-Publishing with AI: Idea to KDP](https://learnwithadam.matthewsteinberger.com/courses/self-publishing-with-ai), built from the engineering-influence documentation.
- **Graded, with proof.** Each graded course has a syllabus with real hours, a quiz every week, a final assessment, a course grade, and a certificate anyone can check.
- **The engine is open source.** The site runs on **[arcadia](https://github.com/the-vibey-project/arcadia)**, MIT licensed. Markdown, DOCX, EPUB or LaTeX goes in; lessons, graded practice, a daily review, quizzes and verifiable certificates come out, and it runs on Cloudflare's free plan. **[Quick start](https://github.com/the-vibey-project/arcadia#quick-start)** · **[Decision records](https://github.com/the-vibey-project/arcadia/tree/develop/docs/adr)**

## Fixed-scope projects, built from work already delivered

You have an AI feature to ship, a codebase to trust, or an audit on the calendar. It needs doing once, and doing right. Each package below is something I have already delivered in production, and each one names what you receive.

| Package | What you receive | Done before |
|---|---|---|
| **AI codebase and security review** | A technical brief with every finding ranked by risk, an executive summary, and a phased roadmap with effort estimates | 59,000 lines across 190+ files reviewed in 10 hours; found 5% test coverage and missing auth middleware ([case study](https://vibewithadam.matthewsteinberger.com/work/chosen-people-answers-architecture)) |
| **A production RAG chatbot in 30 days** | A chatbot grounded in your documents, hosted on your cloud or entirely on your own servers, with monitoring and a runbook | Two shipped in 30 days each, one fully self-hosted on Mistral-7B, FAISS and vLLM ([case study](https://vibewithadam.matthewsteinberger.com/work/self-hosted-rag-chatbot)) |
| **An LLM cost and policy gateway** | One OpenAI-compatible API in front of your model vendors, with per-project allowlists, spend caps and a tamper-evident audit trail | Sole architect of a gateway in front of six vendors; three product teams moved onto it ([case study](https://vibewithadam.matthewsteinberger.com/work/ai-governance-gateway)) |
| **Okta or Entra ID identity governance** | Access rules declared in Git, drift detection that holds destructive changes for a person, and an access model mapped to your audit | Two governance-as-code control planes, 40 resource kinds, no stored tenant secrets ([case study](https://vibewithadam.matthewsteinberger.com/work/identity-governance-as-code)) |
| **SOC 2 or OWASP LLM Top 10 readiness for an AI feature** | A STRIDE threat model, a control map to the OWASP LLM Top 10 and NIST AI RMF, and a ranked gap list with a fix for each gap | A SOC 2 readiness assessment and threat model, and gateway controls mapped to both frameworks ([case study](https://vibewithadam.matthewsteinberger.com/work/ai-report-generator-email-intake)) |

What you can count on, in writing:

- **A written brief starts it.** You answer a short questionnaire on your schedule, and I reply with a written scope. Calls are welcome whenever they help; no step waits on one.
- **Scope, price and "done" are fixed before work begins.** Every milestone closes against an acceptance checklist, and any change arrives as a written note you accept or decline.
- **You never have to ask where things stand.** I reply in two set windows each business day (US Eastern), send a status note at every milestone, and keep a risk register you can read.
- **Your project gets steady attention.** I take on no more than three engagements at a time.
- **AI-assisted, and said so up front.** I build with AI coding agents under the same gates vibey uses, and I review and sign off every deliverable myself.

**[See the full packages and send a brief →](https://vibewithadam.matthewsteinberger.com/freelance)** Prices are quoted per package in your written scope, or on my Upwork and Fiverr Pro listings as they go live. If we meet on a platform, the whole engagement stays on that platform.

## Production work

Built as a senior engineer at a consulting firm and as an independent consultant. Client names are left out; each numbered claim comes from a real engagement.

- **[AI governance gateway](https://vibewithadam.matthewsteinberger.com/work/ai-governance-gateway)** (sole architect). One OpenAI-compatible, policy-enforced API in front of Azure AI, Anthropic, OpenAI, Cursor, Grok and Gemini. It enforces per-project allowlists, multi-unit rate limits, per-call USD cost attribution with spend caps, and an HMAC-signed, hash-chained audit trail. Callers authenticate with workload identity, so no API key sits in the request path. **Three product teams migrated onto it and retired their app-held credentials.**
- **[Identity governance as code](https://vibewithadam.matthewsteinberger.com/work/identity-governance-as-code)** (sole author of two control planes). The first is a kopf operator that reconciles directory state from Git with no stored tenant secrets, and has an LLM draft pull requests for judgment calls. The second is an IdP governance platform managing 40 resource kinds, where safe drift is remediated automatically and destructive drift waits for a person. **Together they replaced a low-code workflow with a versioned, idempotent sync API.**
- **[AI payroll platform](https://vibewithadam.matthewsteinberger.com/work/enterprise-ai-payroll-processor)** (co-lead). 20 microservices across four human-approved phases, with the final submission modeled as irreversible. Terraform, Helm and GitOps on private AKS; 585 test modules. **The architecture was production-ready by day 45, and the junior developer trained alongside it now owns it.**
- **[Multi-system ticket relay](https://vibewithadam.matthewsteinberger.com/work/multi-system-ticket-relay)** (sole author). N-way sync with no privileged hub: version vectors, echo suppression, and a conflict engine that fails safe to manual hold. 653 tests at 93% coverage.
- **[Technical report platform](https://vibewithadam.matthewsteinberger.com/work/ai-report-generator-email-intake)** (lead). Turns instrument data into standards-aware client reports through deterministic analysis plus LLM review, with SAML 2.0 SSO and blocking data-quality gates. **It ended silent false-success deploys.**
- **[Self-hosted RAG chatbot](https://vibewithadam.matthewsteinberger.com/work/self-hosted-rag-chatbot)**. Mistral-7B, FAISS and vLLM with zero external dependencies, shipped in 30 days.

Underneath all of it: OIDC workload identity across 20 CI workflows in 9 repositories; SAST, SCA, IaC scanning, SBOMs, keyless signing and policy-as-code admission; and identity-governance advisory for a SOX-regulated enterprise of about 5,700 identities. **[All case studies →](https://vibewithadam.matthewsteinberger.com/work)**

## How I work

- **Write the decision down before the code.** Architecture decision records, STRIDE threat models and readiness assessments come first, so the reasoning survives the people who made it.
- **Let the gates hold the line.** Branch-coverage floors, import-linter-enforced layers, signed releases and provenance checks in CI mean a rule is enforced rather than remembered.
- **Close security findings before release.** Self-review on recent work caught an auth bypass, a path traversal, an SSRF, a timing-unsafe comparison and an over-scoped CI credential before any of them shipped.
- **Train the person who inherits it.** A handoff counts as finished when someone else runs the system without me.

## Writing

- **[Ledger-Mediated Orchestration: Vendor-Independent Autonomous Software Delivery over a Pool of Coding Agents](https://the-vibey-project.github.io/vibey/main/paper/)**. The design paper behind vibey (not refereed). The repository's "Cite this repository" button gives the citation.
- **[Learn with Adam](https://learnwithadam.matthewsteinberger.com)**. Short courses built from my books and code, with the first chapter of every course free.
- **[Novice to Navigator: Your Guide to AI Chatbots for Business](https://vibewithadam.matthewsteinberger.com/novice-to-navigator)**. A plain-English, numerate guide to RAG chatbots for decision-makers. The first edition is free to read online, and the [15-factor readiness quiz](https://vibewithadam.matthewsteinberger.com/novice-to-navigator/readiness) takes about 30 minutes.

**Latest posts**
<!-- BLOG-POST-LIST:START -->
- [Fable 5, Mythos 5, and a 19-Day Pause: What &#39;Mythos-Class&#39; Means for Your RAG Budget](https://vibewithadam.matthewsteinberger.com/blog/claude-fable-5-mythos-5-and-what-mythos-class-means-for-rag) — Aug 14, 2026
- [Microsoft Foundry at Build 2026: What Actually Changes for Azure Architects](https://vibewithadam.matthewsteinberger.com/blog/microsoft-foundry-build-2026-what-changes-for-azure-architects) — Aug 12, 2026
- [MCP Became the REST of Agents. Here&#39;s How I&#39;d Expose a Legacy System to One Safely.](https://vibewithadam.matthewsteinberger.com/blog/mcp-became-the-rest-of-agents-safely-exposing-a-legacy-system) — Aug 10, 2026
- [Astra Solved 10 Open Math Problems for $2,000. ChatGPT Hit 1 Billion Users. Neither Changes the Advice I Give Clients.](https://vibewithadam.matthewsteinberger.com/blog/astra-1-billion-users-and-why-the-knowledge-base-is-the-moat) — Aug 5, 2026
<!-- BLOG-POST-LIST:END -->

## Open to Staff+ roles

- **Available now for Staff+ software engineering roles** in AI platform, identity and access, agent infrastructure, and forward-deployed engineering, including regulated and public-sector work. Albany, NY, Greenville, SC, or US remote. **[Everything a hiring manager needs →](https://vibewithadam.matthewsteinberger.com/hire-me)**
- Maintaining **[The Vibey Project](https://github.com/the-vibey-project)** and taking a small number of [fixed-scope projects](#fixed-scope-projects-built-from-work-already-delivered) alongside it.
- Volunteer software architect for a nonprofit AI chat platform. Two pieces are written up: the AI-to-human live-chat relay at [/work/project-excite-relay](https://vibewithadam.matthewsteinberger.com/work/project-excite-relay), and [APG Insight](https://vibewithadam.matthewsteinberger.com/work/apg-insight-monthly-elt), a monthly pipeline that finds what people talk about in the chat with no list of subjects written in advance. Multilingual embeddings are clustered into 40 micro-topics and merged into 12 categories, a local open-weight model judges and names each, and a public portal answers a visitor's question from the data, publishing only what ten different people stand behind. Discovery and assignment for 120,901 messages take about two minutes on a laptop. The source repository is private and the portal is built and tested but not deployed.
- Previously Senior Azure and AI Development Engineer at The Vizius Group (Sep 2025 to Aug 2026). Over 13 years in production systems across insurance, fintech, healthcare and industrial testing.
- B.A. Computer Science, Skidmore College · Certified ScrumMaster

<details>
<summary><strong>Stack at a glance</strong></summary>

- **Identity and access:** Microsoft Entra ID · Okta (core, IGA, Workflows) · SAML 2.0 · OIDC/OAuth 2.0 · workload identity federation · RBAC · governance as code
- **Security and compliance:** secretless delivery · Semgrep · CodeQL · Trivy · Checkov · SBOM (Syft/CycloneDX) · Cosign keyless signing · Kyverno/OPA · STRIDE · SOC 2 readiness · OWASP LLM Top 10 · NIST AI RMF
- **AI and LLM systems:** multi-vendor gateways · agent sandboxing and egress policy · multi-agent orchestration · MCP servers · RAG (pgvector, FAISS, Azure AI Search) · Claude · Azure OpenAI/Foundry · GPT · Gemini · vLLM · Ollama
- **Platform:** Kubernetes (AKS, KEDA) · Terraform · Bicep · Helm · Flux/Argo CD · GitHub Actions · Service Bus · OpenTelemetry · PostgreSQL · Redis · AWS
- **Data:** dbt · ELT pipelines · PostgreSQL · DuckDB · Snowflake · topic clustering with sentence embeddings and k-means · a local LLM as a labeler and a teacher · privacy thresholds on published counts
- **Languages:** Python (FastAPI, SQLAlchemy 2, Pydantic, kopf) · TypeScript/NestJS · Next.js/React · C#/.NET · Java Spring Boot · SQL · KQL · Bash

</details>

## Contact

- **Want to contribute?** Start a thread in [vibey's Discussions](https://github.com/the-vibey-project/vibey/discussions).
- **A nonprofit, university, or public-sector team?** Email me, or start at [/join-me](https://vibewithadam.matthewsteinberger.com/join-me).
- **Have a project?** Send the [written brief](https://vibewithadam.matthewsteinberger.com/freelance#brief).
- **Hiring?** Everything is on [/hire-me](https://vibewithadam.matthewsteinberger.com/hire-me).

[adam@matthewsteinberger.com](mailto:adam@matthewsteinberger.com) · [LinkedIn](https://www.linkedin.com/in/adammatthewsteinberger/) · [vibewithadam.matthewsteinberger.com](https://vibewithadam.matthewsteinberger.com/) · [RSS](https://vibewithadam.matthewsteinberger.com/feed.xml) · [llms.txt](https://vibewithadam.matthewsteinberger.com/llms.txt)

---

This profile is [CC BY 4.0](LICENSE). The site behind it is open source too: [adammatthewsteinberger/portfolio](https://github.com/adammatthewsteinberger/portfolio) (MIT code, CC BY 4.0 content).
