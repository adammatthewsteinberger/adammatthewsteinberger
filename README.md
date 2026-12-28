<a href="https://github.com/the-vibey-project/vibey"><img src="assets/banner.png" width="100%" alt="vibey: your AI principal software engineer. pip install vibey-engine."></a>

# Adam Matthew Steinberger

**Staff Software Engineer: AI platforms, identity and agent orchestration.** I build the systems that let AI run inside
organizations that have to answer for it.

I also make free, open-source software:

- **[vibey](#try-vibey)**, an AI principal software engineer that works beside Claude Code or Codex
- **[engineering-influence](#engineering-influence-an-idea-in-a-book-out)**, which turns an idea into a book ready to
  publish
- **[Arcadia](#learn-with-adam-short-courses)**, the engine behind my course site

Albany, New York · Greenville, South Carolina · US remote ·
[adam@matthewsteinberger.com](mailto:adam@matthewsteinberger.com)

[![pip install vibey-engine](https://img.shields.io/pypi/v/vibey-engine?style=flat-square&label=pip%20install%20vibey-engine&color=6f42c1)](https://pypi.org/project/vibey-engine/) [![Résumé (PDF)](https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-0969da?style=flat-square)](https://github.com/adammatthewsteinberger/resume/raw/HEAD/adam-steinberger-resume.pdf) [![LinkedIn](https://img.shields.io/badge/LinkedIn-adammatthewsteinberger-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adammatthewsteinberger/)

## Try vibey

AI coding agents write code fast. Shipping it well still takes an engineer. vibey is that engineer: a free, open-source
copilot for the Claude Code or Codex session you already use.

**Before you start:** use macOS or Linux, and log in to Claude Code, because vibey builds with it by default. Then run:

```bash
curl -fsSL https://raw.githubusercontent.com/the-vibey-project/vibey/main/scripts/install.sh | sh -s -- --full
```

This sets up vibey, PostgreSQL, RabbitMQ and a local model. Allow about 15 minutes, plus a download of roughly 12 GB. The
[install guide](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/install.md) shows how to skip parts.

Next, `vibey doctor` says what still needs you. Then follow
[Say it in one sentence](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/say-it-in-one-sentence.md): it sets your projects folder, connects vibey to your assistant, and starts a
project from one sentence:

> use vibey to build me a mobile app for ordering pizza online

**What it does differently**

- **It asks before it builds.** Nothing is built until you accept a design with criteria that can be tested.
- **It works away from your code.** Each piece gets its own git worktree, a separate copy of your files. The result goes
  to an integration branch, never to your main branch.
- **A crash loses no job.** Every decision is a row in a PostgreSQL record. A test runs 500 jobs on 8 workers and abandons
  about one claim in five. It passes only if no job is lost or committed twice.
- **Nobody can quietly rewrite the record.** The database refuses every change to it, and a chain of hashes makes an edit
  visible.
- **You choose the model.** Claude Code is the default and Codex is the other paid choice. A
  [free local model](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/local-models-ollama.md) is there to switch on. It needs 24 GB of memory,
  and it is slower and weaker.

**Know these two things first**

- **There is no spending cap until you set one.** [Set it](https://github.com/the-vibey-project/vibey/blob/develop/docs/guides/outcomes/cap-agent-spending.md) before you accept a design. vibey then asks you
  before it starts another session past the cap.
- **The full pipeline ran live on an earlier set of engines.** That run has not been repeated on today's. The README lists
  [every limit](https://github.com/the-vibey-project/vibey#limits).

**Go deeper:** [the paper](https://the-vibey-project.github.io/vibey/main/paper/) · [the documentation](https://the-vibey-project.github.io/vibey/main/) ·
[why it is built this way](https://github.com/the-vibey-project/vibey/tree/develop/docs/architecture/decisions)

Questions are welcome in [Discussions](https://github.com/the-vibey-project/vibey/discussions). To change vibey itself, read the
[contributing guide](https://github.com/the-vibey-project/vibey/blob/develop/CONTRIBUTING.md).

**For your group:** [universities](https://vibewithadam.matthewsteinberger.com/join-me#academia) · [governments and militaries](https://vibewithadam.matthewsteinberger.com/join-me#governments) ·
[nonprofits](https://vibewithadam.matthewsteinberger.com/join-me#nonprofits). I claim no university, government, military or nonprofit customer, partnership,
grant, contract, clearance, accreditation or endorsement for vibey.

## engineering-influence: an idea in, a book out

[engineering-influence](https://github.com/the-vibey-project/engineering-influence) writes a complete non-fiction book or novel with nobody in the loop. A free model on your own
machine does the writing. A book takes about 9 to 12 hours.

- **You get the files Amazon KDP asks for:** the print PDF, the ebook, the covers and the listing. An audiobook is optional.
- **A crash costs nothing.** `--resume` starts at the next stage and never pays for a finished one twice.
- **Claims are checked.** A claim stays as written only when a page the pipeline read supports it word for word.
- **Spending is capped.** A run stops and asks before it goes over your budget.

The checks catch a broken file, but they cannot catch a dull chapter. You read the book, and you upload it.

[Write your first book](https://github.com/the-vibey-project/engineering-influence/blob/main/docs/GETTING_STARTED.md)

## Learn with Adam: short courses

[Learn with Adam](https://learnwithadam.matthewsteinberger.com) turns my books and code into five-minute lessons that you can read, listen to or flip through as
slides. The first chapter of every course is free, with no account.

- **Faith and culture:** [Encountering Messiah](https://learnwithadam.matthewsteinberger.com/courses/encountering-messiah),
  [Engineering Influence](https://learnwithadam.matthewsteinberger.com/courses/engineering-influence) and [The Autistic Gospel](https://learnwithadam.matthewsteinberger.com/courses/the-autistic-gospel)
- **Faith and technology:** [Faith & Technology](https://learnwithadam.matthewsteinberger.com/courses/faith-and-technology), from [my essays](https://vibewithadam.matthewsteinberger.com/essays)
- **Code and AI:** [Orchestrating AI Coding Agents](https://learnwithadam.matthewsteinberger.com/courses/orchestrating-ai-coding-agents) and
  [Self-Publishing with AI](https://learnwithadam.matthewsteinberger.com/courses/self-publishing-with-ai)

Graded courses have weekly quizzes, a final assessment and a certificate that anyone can check.

The site runs on [Arcadia](https://github.com/the-vibey-project/arcadia), which is open source. [Try it locally](https://github.com/the-vibey-project/arcadia#quick-start) to make a course site from your
own files. It runs on Cloudflare's free plan.

## Fixed-scope projects

I have delivered each of these in production. Each link shows the work behind it.

- **[AI codebase and security review](https://vibewithadam.matthewsteinberger.com/work/chosen-people-answers-architecture).** You get findings ranked by risk and
  a roadmap. I reviewed 59,000 lines in 10 hours.
- **[A RAG chatbot in 30 days](https://vibewithadam.matthewsteinberger.com/work/self-hosted-rag-chatbot).** It answers from your documents, in your cloud or on your
  own servers. I have shipped two.
- **[An LLM cost and policy gateway](https://vibewithadam.matthewsteinberger.com/work/ai-governance-gateway).** One API in front of your AI vendors, with spending
  caps and an audit trail. Three product teams moved onto mine.
- **[Okta or Entra ID governance](https://vibewithadam.matthewsteinberger.com/work/identity-governance-as-code).** Access rules live in Git, and risky changes wait
  for a person. I have built two of these systems.
- **[SOC 2 or OWASP LLM Top 10 readiness](https://vibewithadam.matthewsteinberger.com/work/ai-report-generator-email-intake).** You get a threat model and a ranked
  list of gaps, with a fix for each.

**How it works**

- **It starts in writing.** You answer a short questionnaire, and I reply with a written scope. Calls are welcome, but no
  step waits on one.
- **Scope, price and "done" are fixed first.** Any later change is a written note that you accept or decline.
- **You always know where things stand.** I reply twice each business day (US Eastern), and I take on at most three
  projects at a time.
- **AI helps, and I say so.** I build with AI coding agents, and I review and sign off every deliverable myself.

**[See the packages and send a brief](https://vibewithadam.matthewsteinberger.com/freelance)**

## Open to Staff+ roles

I am available now for Staff+ roles in AI platforms, identity and access, agent infrastructure and forward-deployed
engineering. That includes regulated and public-sector work.
**[Everything a hiring manager needs](https://vibewithadam.matthewsteinberger.com/hire-me)** is on one page.

**Recent results**

- **[AI payroll platform](https://vibewithadam.matthewsteinberger.com/work/enterprise-ai-payroll-processor)** (co-lead): 20 microservices, ready for production by
  day 45. The junior developer I trained now owns it.
- **[Ticket relay](https://vibewithadam.matthewsteinberger.com/work/multi-system-ticket-relay)** (sole author): keeps several ticket systems in step, and holds a
  conflict for a person when it is unsure.
- **[Technical report platform](https://vibewithadam.matthewsteinberger.com/work/ai-report-generator-email-intake)** (lead): turns instrument data into client
  reports. It ended deploys that failed silently.
- **[APG Insight](https://vibewithadam.matthewsteinberger.com/work/apg-insight-monthly-elt)** (volunteer): finds what people ask a nonprofit's AI chat about,
  without exposing anyone. It is built and tested, but not deployed.

**Background**

- Senior Azure and AI Development Engineer at The Vizius Group, September 2025 to August 2026
- Over 13 years in production systems for insurance, fintech, healthcare and industrial testing
- Volunteer software architect for a nonprofit AI chat platform, where I also built
  [the live-chat relay](https://vibewithadam.matthewsteinberger.com/work/project-excite-relay)
- B.A. in Computer Science, Skidmore College, and Certified ScrumMaster

[All case studies](https://vibewithadam.matthewsteinberger.com/work) · [Full skills list](https://vibewithadam.matthewsteinberger.com/expertise)

<details>
<summary><strong>Main tools</strong></summary>

- **Identity:** Microsoft Entra ID, Okta, SAML 2.0, OIDC and OAuth 2.0
- **AI:** Claude, Azure OpenAI, Gemini, MCP servers, RAG, vLLM, Ollama
- **Platform:** Kubernetes, Terraform, Bicep, Helm, GitHub Actions, PostgreSQL, Redis
- **Security:** Semgrep, CodeQL, Trivy, Checkov, SBOMs, Cosign, STRIDE
- **Data:** dbt, DuckDB, Snowflake
- **Languages:** Python, TypeScript, C#, Java, SQL, Bash

</details>

## Writing

- **[Ledger-Mediated Orchestration](https://the-vibey-project.github.io/vibey/main/paper/):** the design paper behind vibey (not refereed)
- **[Novice to Navigator](https://vibewithadam.matthewsteinberger.com/novice-to-navigator):** a plain-English guide to AI chatbots for business. It is free to
  read online, and a [readiness quiz](https://vibewithadam.matthewsteinberger.com/novice-to-navigator/readiness) takes about 30 minutes.

**Latest posts**
<!-- BLOG-POST-LIST:START -->
- [Fable 5, Mythos 5, and a 19-Day Pause: What &#39;Mythos-Class&#39; Means for Your RAG Budget](https://vibewithadam.matthewsteinberger.com/blog/claude-fable-5-mythos-5-and-what-mythos-class-means-for-rag) — Aug 14, 2026
- [Microsoft Foundry at Build 2026: What Actually Changes for Azure Architects](https://vibewithadam.matthewsteinberger.com/blog/microsoft-foundry-build-2026-what-changes-for-azure-architects) — Aug 12, 2026
- [MCP Became the REST of Agents. Here&#39;s How I&#39;d Expose a Legacy System to One Safely.](https://vibewithadam.matthewsteinberger.com/blog/mcp-became-the-rest-of-agents-safely-exposing-a-legacy-system) — Aug 10, 2026
- [Astra Solved 10 Open Math Problems for $2,000. ChatGPT Hit 1 Billion Users. Neither Changes the Advice I Give Clients.](https://vibewithadam.matthewsteinberger.com/blog/astra-1-billion-users-and-why-the-knowledge-base-is-the-moat) — Aug 5, 2026
<!-- BLOG-POST-LIST:END -->

## Contact

- **A project?** Send the [written brief](https://vibewithadam.matthewsteinberger.com/freelance#brief).
- **A role to fill?** Start at [/hire-me](https://vibewithadam.matthewsteinberger.com/hire-me).
- **Anything else?** Email [adam@matthewsteinberger.com](mailto:adam@matthewsteinberger.com).

[Website](https://vibewithadam.matthewsteinberger.com/) · [LinkedIn](https://www.linkedin.com/in/adammatthewsteinberger/) · [RSS](https://vibewithadam.matthewsteinberger.com/feed.xml) ·
[llms.txt](https://vibewithadam.matthewsteinberger.com/llms.txt)

Not serious, on purpose: [Clippy Pet](https://github.com/the-vibey-project/clippy-pet), an animated paperclip for the
ChatGPT desktop app and Codex CLI.

---

This profile is [CC BY 4.0](LICENSE). The [source of my website](https://github.com/adammatthewsteinberger/portfolio) is
open too: MIT code and CC BY 4.0 content.
