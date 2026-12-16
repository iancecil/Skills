<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" alt="Skills Map: a 3D network of agent skills grouped into 14 lifecycle phases, from idea to deployment" width="100%">
  </picture>
</p>

<p align="center">
  <a href="docs/index.html"><b>🔎 Search every skill</b></a> &nbsp;·&nbsp;
  <a href="#phases"><b>🗺️ Phases</b></a> &nbsp;·&nbsp;
  <a href="CATALOG.md"><b>📦 Full catalog (1,637)</b></a> &nbsp;·&nbsp;
  <a href="#your-claude-account"><b>👤 My Claude account (34)</b></a> &nbsp;·&nbsp;
  <a href="CATALOG.md#security-scans-16-december-2026"><b>🛡️ Security scans</b></a>
</p>

Every agent skill needed to take software from idea to full deployment, grouped by phase in the order you use them. Each row gives the skill, what it does, where it comes from and a link to its SKILL.md. Rows marked ✅ were security-scanned at the exact commit linked. In the full catalog, ❌ means scanned and has issues, and the reason is written right beside each ❌. None was found malicious. The [scan report](CATALOG.md#security-scans-16-december-2026) says how each repository was checked and what was found.

> [!TIP]
> **Find a skill fast.** Open [the search page](docs/index.html) for instant search with phase and source filters (download the repo and open `docs/index.html` in any browser). On GitHub, jump to a phase below or press <kbd>Ctrl</kbd>+<kbd>F</kbd>.

> [!IMPORTANT]
> **Before you install:** Install skills per phase, not all at once. Overlapping skills confuse the agent. Read any community skill before installing it. Never give payment, tax or banking skills production credentials until they pass sandbox testing.

<a id="phases"></a>
## Phases

| <a href="#1-idea--brainstorming">💡<br><b>Idea</b></a><br><sub>01 · 8 skills</sub> | <a href="#2-planning--specification">🧭<br><b>Plan</b></a><br><sub>02 · 23 skills</sub> | <a href="#3-prompting--agent-workflow">🤖<br><b>Prompt & agents</b></a><br><sub>03 · 33 skills</sub> | <a href="#4-design--branding">🎨<br><b>Design</b></a><br><sub>04 · 33 skills</sub> | <a href="#5-build--development">🛠️<br><b>Build</b></a><br><sub>05 · 29 skills</sub> | <a href="#6-kenya-integrations">🇰🇪<br><b>Kenya</b></a><br><sub>06 · 9 skills</sub> | <a href="#7-ai-integration">🧠<br><b>AI</b></a><br><sub>07 · 36 skills</sub> |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| <a href="#8-saas--subscriptions">💳<br><b>SaaS</b></a><br><sub>08 · 27 skills</sub> | <a href="#9-testing-quality--code-review">🧪<br><b>Test & review</b></a><br><sub>09 · 21 skills</sub> | <a href="#10-security--data-protection">🔒<br><b>Security</b></a><br><sub>10 · 14 skills</sub> | <a href="#11-deployment-monitoring--operations">🚀<br><b>Deploy & ops</b></a><br><sub>11 · 12 skills</sub> | <a href="#12-documentation-user-guides--demo-videos">📚<br><b>Docs & video</b></a><br><sub>12 · 16 skills</sub> | <a href="#13-reverse-engineering--umbrella-collections">🧩<br><b>Collections</b></a><br><sub>13 · 14 skills</sub> | <a href="#14-gaps-to-fill-with-your-own-skills">✍️<br><b>Your own skills</b></a><br><sub>14 · your list</sub> |

<details>
<summary><b>Sources and update history</b></summary>

- **Sources searched:** [Skills Directory](https://www.skillsdirectory.com), [skills.sh](https://www.skills.sh), [claude-skills-collection](https://github.com/abubakarsiddik31/claude-skills-collection), GitHub and PyPI.
- **Updated:** 5 November 2026. The 19 requested repositories were enumerated directly through GitHub. Existing star counts (★), install counts and older links are retained from the original README and were not revalidated.
- **16 December 2026 update:** Caveman, UI UX Pro Max, Brad Bonanno's claude-video and three Refactoring UI skills added as catalog repositories 16.20–16.23, and 106 rows from Caveman, Refactoring UI, UI UX Pro Max, claude-video, Superpowers, Ponytail and ECC placed into the phase sections 1–13. Every newly placed skill was scanned with NVIDIA SkillSpector and Cisco AI Skill Scanner; see [Security scans](CATALOG.md#security-scans-16-december-2026).
- **16 December 2026, later:** Vercel's official find-skills added to phase 3 and as catalog repository 16.24, scanned at the pinned commit.
- **16 December 2026, animation:** GreenSock's eight official GSAP skills, Darkroom Engineering's official Lenis skill and a community React Bits skill added to phase 4 and as catalog repositories 16.25–16.27, each scanned at the pinned commit. React Bits has no free official skill, so the community one is marked as such.
- **16 December 2026, whole-catalog scan:** the Full catalog now has a Scan column and every repository in it has been security-checked at its pinned commit. Nothing malicious was found. 185 skills carry a ❌ with the reason written beside it, such as running hooks, calling outside services, installing tools or shipping attack tooling; see [Security scans](CATALOG.md#security-scans-16-december-2026).
- **16 December 2026, your Claude account:** the 34 skills in your Claude account added as [their own section](#your-claude-account) and catalog entry 16.28: 14 of your uploads and 20 Anthropic built-ins, all security-checked. Three carry a ❌ with the reason beside it.
- **Expanded catalog:** 1,637 individually listed file-based skills from 29 requested repositories, plus generated Codebase Memory guidance and 24 Impeccable commands. [Jump to catalog](CATALOG.md#16-requested-repositories-complete-individual-skill-catalog).
- **Installed (reported)** = marked installed in the original README; this update does not inspect your Claude installation. Public source matches and unresolved origins are documented in section 15.
- **Original live doc (not updated by this file):** [Software Lifecycle Skills Map](https://claude.ai/artifact/MwEpaymtTqYx4GGyufkgxj)

</details>

---

## 1. Idea & brainstorming

| Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- |
| brainstorming | Explores intent, options and trade-offs before you commit | `obra/superpowers` | ✅ | Installed (reported) · [SKILL.md](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/skills/brainstorming/SKILL.md) |
| Business Concept | Problem, users, value proposition, monetization, constraints | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/business-concept/SKILL.md) |
| User Personas & Behavior | Personas, jobs-to-be-done, success metrics, analytics plan | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/user-personas-behavior/SKILL.md) |
| Technical Feasibility Study | Go/no-go recommendation with evidence | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/technical-feasibility-study/SKILL.md) |
| Project Plan | Scope, milestones, RACI, timeline, work breakdown | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/project-plan/SKILL.md) |
| product-lens (ECC) | Tests the why before you build: YC-style product questions and founder review | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/product-lens/SKILL.md) |
| council (ECC) | Four voices argue a hard decision or go/no-go call before you commit | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/council/SKILL.md) |
| market-research (ECC) | Market, competitor and industry research with sources | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/market-research/SKILL.md) |


<sub>[↑ Back to phases](#phases)</sub>

## 2. Planning & specification

The six core documents: PRD, TRD, app flow, design brief, backend schema and implementation plan.

| Document | Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- | --- |
| All six | Using Engineering Docs (orchestrator) | Runs every doc skill in order, interviews you, cross-checks; Greenfield and Brownfield modes | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/using-engineering-docs/SKILL.md) |
| PRD | PRD (sundial-org, 651★) | Creates and manages product requirements documents | `sundial-org/awesome-openclaw-skills` |  | [SKILL.md](https://github.com/sundial-org/awesome-openclaw-skills/blob/main/skills/prd/SKILL.md) |
| PRD | Doc PRD (majiayu000, 666★) | PRD using spec-driven development | `majiayu000/claude-skill-registry` |  | [SKILL.md](https://github.com/majiayu000/claude-skill-registry/blob/main/skills/data/doc-prd/SKILL.md) |
| PRD | Kiro Spec Requirements | Requirements → design → tasks spec flow | `skillsdirectory.com` |  | [Skills Directory](https://www.skillsdirectory.com/skills/gotalab-kiro-spec-requirements) |
| TRD | Technical Specification | SRS/TSD in EARS syntax with traceability matrix | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/technical-specification/SKILL.md) |
| TRD | System Architecture Document | C4 diagrams, tech stack, non-functional requirements | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/system-architecture-document/SKILL.md) |
| TRD | Tech Specs (griddynamics, 352★) | Testable specs: target architecture, contracts, interfaces | `griddynamics/rosetta` |  | [SKILL.md](https://github.com/griddynamics/rosetta/blob/main/plugins/core-antigravity-light/skills/tech-specs/SKILL.md) |
| TRD | TRD (ulises-jeremias) | Technical requirements document from a template | `ulises-jeremias/agent-toolkit` |  | [SKILL.md](https://github.com/ulises-jeremias/agent-toolkit/blob/main/plugins/agent-toolkit-complete/.github/skills/trd/SKILL.md) |
| TRD | Architecture Decision Record | Log of why each technical choice was made | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/architecture-decision-record/SKILL.md) |
| TRD | API Design Document | REST/OpenAPI 3.1 contract with standard errors | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/api-design-document/SKILL.md) |
| App flow | UX Flow Specification | User journeys, screen flows, UI states | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/ux-flow-specification/SKILL.md) |
| App flow | User Flow Diagram (2,687★) | Screen-level paths, decision points, branch logic | `Owl-Listener/designer-skills` |  | [SKILL.md](https://github.com/Owl-Listener/designer-skills/blob/main/prototyping-testing/skills/user-flow-diagram/SKILL.md) |
| Design brief | Design System Specification | Design tokens, components, accessibility | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/design-system-specification/SKILL.md) |
| Backend schema | Database Design Document | ERD, schema, indexing, migration plan | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/database-design-document/SKILL.md) |
| Backend schema | Admin Access Control Spec | Who can see what: RBAC matrix, audit logging | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/admin-access-control-specification/SKILL.md) |
| Implementation plan | Implementation Plan | Dependency-ordered build sequence with phase gates | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/implementation-plan/SKILL.md) |
| Implementation plan | Plan (kdlbs, 901★) | Plan and work orders from approved requirements | `kdlbs/kandev` |  | [SKILL.md](https://github.com/kdlbs/kandev/blob/main/.agents/skills/plan/SKILL.md) |
| Implementation plan | PRD to Plan (galyarderlabs) | Turns a PRD into a multi-phase build plan | `galyarderlabs/galyarder-framework` |  | [SKILL.md](https://github.com/galyarderlabs/galyarder-framework/blob/main/integrations/antigravity/prd-to-plan/SKILL.md) |
| Feature design | Technical Blueprint | Detailed technical design per feature | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/technical-blueprint/SKILL.md) |
| Implementation plan | writing-plans (Superpowers) | Turns a spec into a step-by-step plan before any code is touched | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/writing-plans/SKILL.md) |
| Implementation plan | blueprint (ECC) | One-line goal to a multi-session, multi-agent build plan | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/blueprint/SKILL.md) |
| Feature design | product-capability (ECC) | Turns PRD intent into an implementation-ready capability plan | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/product-capability/SKILL.md) |
| TRD | api-design (ECC) | REST API conventions: naming, status codes, pagination, errors, versioning | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/api-design/SKILL.md) |


<sub>[↑ Back to phases](#phases)</sub>

## 3. Prompting & agent workflow

| Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- |
| gsd-prompting | Spec-driven "Get Shit Done" method: structured build prompts and plans | `gsd-build/get-shit-done` |  | Installed (reported); exact source unresolved · [Related GSD project](https://github.com/gsd-build/get-shit-done) |
| GSD Map Codebase (10k★) | Parallel agents document an existing codebase before changes | `open-gsd/gsd-core` |  | [SKILL.md](https://github.com/open-gsd/gsd-core/blob/next/skills/gsd-map-codebase/SKILL.md) |
| Feature Tracking | Feature-level memory across coding sessions | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/feature-tracking/SKILL.md) |
| skill-creator | Builds and tests your own custom skills | `anthropics/skills` |  | Installed (reported) · [SKILL.md](https://github.com/anthropics/skills/blob/ca45fc496a3436251f191354091d557da31c15b5/skills/skill-creator/SKILL.md) |
| find-skills (Vercel, official) | Finds a skill for a task on skills.sh or with `npx skills find`, checks installs and source, then offers to install it | `vercel-labs/skills` | ✅ | [SKILL.md](https://github.com/vercel-labs/skills/blob/aa68c188ed117887708f51c7cc051a837e2f955f/skills/find-skills/SKILL.md) |
| using-superpowers (Superpowers) | Starts every session by finding and using the right skill first | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/using-superpowers/SKILL.md) |
| executing-plans (Superpowers) | Works through a written plan yourself, step by step | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/executing-plans/SKILL.md) |
| subagent-driven-development (Superpowers) | Runs a plan's independent tasks through subagents | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/subagent-driven-development/SKILL.md) |
| dispatching-parallel-agents (Superpowers) | Splits two or more independent tasks across parallel agents | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/dispatching-parallel-agents/SKILL.md) |
| using-git-worktrees (Superpowers) | Isolated workspace for each feature with git worktrees | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/using-git-worktrees/SKILL.md) |
| writing-skills (Superpowers) | Writes, edits and tests new skills | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/writing-skills/SKILL.md) |
| diagnosing-superpowers (Superpowers) | Explains why a Superpowers session went wrong | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/diagnosing-superpowers/SKILL.md) |
| caveman (Caveman) | Terse replies that keep every technical fact; saves output tokens | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman/SKILL.md) |
| ultracave (Caveman) | Maximum compression version of caveman | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/ultracave/SKILL.md) |
| megacave (Caveman) | Caveman in Classical Chinese for the fewest characters | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/megacave/SKILL.md) |
| cavecrew (Caveman) | Hands search, small edits and diff review to compressed subagents | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/cavecrew/SKILL.md) |
| caveman-explore (Caveman) | Read-only code explorer that returns file:line answers only | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-explore/SKILL.md) |
| investigate-first (Caveman) | Ranks evidence for an unclear failure before any edit | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/investigate-first/SKILL.md) |
| caveman-compress (Caveman) | Compresses CLAUDE.md or notes to save input tokens; keeps a backup | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-compress/SKILL.md) |
| caveman-stats (Caveman) | Shows token use for the current session | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-stats/SKILL.md) |
| caveman-help (Caveman) | Quick reference for the caveman skills | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-help/SKILL.md) |
| ponytail (Ponytail) | Lazy senior dev mode: smallest change that fully solves the task | `DietrichGebert/ponytail` | ✅ | [SKILL.md](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail/SKILL.md) |
| ponytail-task-to-pr (Ponytail) | Task to GitHub PR, then review and fix rounds; pushes and posts, so run only when you mean it | `DietrichGebert/ponytail` | ✅ | [SKILL.md](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail-task-to-pr/SKILL.md) |
| ponytail-help (Ponytail) | Quick reference for ponytail levels and commands | `DietrichGebert/ponytail` | ✅ | [SKILL.md](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail-help/SKILL.md) |
| ponytail-gain (Ponytail) | Shows ponytail's measured savings | `DietrichGebert/ponytail` | ✅ | [SKILL.md](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail-gain/SKILL.md) |
| prompt-optimizer (ECC) | Improves a draft prompt and matches it to the right skills | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/prompt-optimizer/SKILL.md) |
| search-first (ECC) | Searches npm, PyPI, MCP servers and skills before writing new code | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/search-first/SKILL.md) |
| strategic-compact (ECC) | Suggests when to compact context during long tasks | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/strategic-compact/SKILL.md) |
| context-budget (ECC) | Checks how much context is left | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/context-budget/SKILL.md) |
| token-budget-advisor (ECC) | Offers short, medium or full answers with token estimates | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/token-budget-advisor/SKILL.md) |
| agentic-engineering (ECC) | Eval-first work, task splitting and cost-aware model choice | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/agentic-engineering/SKILL.md) |
| continuous-learning-v2 (ECC) | Learns patterns from your sessions through hooks | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/continuous-learning-v2/SKILL.md) |
| skill-stocktake (ECC) | Audits your installed skills and commands for quality | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/skill-stocktake/SKILL.md) |


<sub>[↑ Back to phases](#phases)</sub>

## 4. Design & branding

| Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- |
| Brand Guidelines (alirezarezvani, 25k★) | Documents and enforces your brand: colors, type, logo, voice | `alirezarezvani/claude-skills` |  | [SKILL.md](https://github.com/alirezarezvani/claude-skills/blob/main/marketing-skill/skills/brand-guidelines/SKILL.md) |
| Brandkit (~99k★) | Full brand-guidelines kit as images | `nexu-io/open-design` |  | [SKILL.md](https://github.com/nexu-io/open-design/blob/main/skills/brandkit/SKILL.md) |
| Colors & Typography (666★) | Brand styling into CSS variables | `majiayu000/claude-skill-registry` |  | [SKILL.md](https://github.com/majiayu000/claude-skill-registry/blob/main/skills/data/colors-typography/SKILL.md) |
| Frontend Design (~180k★) | Distinctive, intentional UI design | `anthropics/skills` |  | Installed (reported) · [SKILL.md](https://github.com/anthropics/skills/blob/ca45fc496a3436251f191354091d557da31c15b5/skills/frontend-design/SKILL.md) |
| Web Design Guidelines (Vercel, official) | Reviews UI code for accessibility, interaction and UX | `vercel-labs/agent-skills` |  | [GitHub](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) |
| Redesign Skill (~99k★) | Audits an existing UI and upgrades it | `nexu-io/open-design` |  | [SKILL.md](https://github.com/nexu-io/open-design/blob/main/skills/redesign-skill/SKILL.md) |
| Design UX audit | Usability review of interactive screens | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/skills/design-ux/SKILL.md) |
| Minimax PDF | Branded PDFs and certificates from design tokens | `nexu-io/open-design` |  | [SKILL.md](https://github.com/nexu-io/open-design/blob/main/skills/minimax-pdf/SKILL.md) |
| Invoice template | Branded invoice and receipt layout | `nexu-io/open-design` |  | [SKILL.md](https://github.com/nexu-io/open-design/blob/main/design-templates/invoice/SKILL.md) |
| Banner Design (~133k★) | Posters and banners for social, ads and website heroes | `nextlevelbuilder/ui-ux-pro-max-skill` |  | [SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/.claude/skills/banner-design/SKILL.md) |
| Brand Kit Print Collateral | Flyers and print: trim, bleed, colour specs | `sickn33/agentic-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/agentic-awesome-skills/blob/main/plugins/agentic-awesome-skills-claude/skills/brand-kit-print-collateral/SKILL.md) |
| Logo Outro | Animated logo endings for videos | `nexu-io/open-design` |  | [SKILL.md](https://github.com/nexu-io/open-design/blob/main/plugins/_official/examples/frame-logo-outro/SKILL.md) |
| canvas-design | Static posters and visuals as PNG/PDF | `anthropics/skills` |  | Installed (reported) · [SKILL.md](https://github.com/anthropics/skills/blob/ca45fc496a3436251f191354091d557da31c15b5/skills/canvas-design/SKILL.md) |
| ui-ux-pro-max (UI UX Pro Max) | Design intelligence for web, mobile and desktop: styles, palettes, fonts, UX rules by stack | `nextlevelbuilder/ui-ux-pro-max-skill` | ✅ | [SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/220148514edcea428b28176f25f9b5e47c702db2/.claude/skills/ui-ux-pro-max/SKILL.md) |
| design (UI UX Pro Max) | Brand identity, tokens, logos, corporate identity, banners and icons in one skill | `nextlevelbuilder/ui-ux-pro-max-skill` | ✅ | [SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/220148514edcea428b28176f25f9b5e47c702db2/.claude/skills/design/SKILL.md) |
| design-system (UI UX Pro Max) | Three-layer design tokens, component specs and CSS variables | `nextlevelbuilder/ui-ux-pro-max-skill` | ✅ | [SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/220148514edcea428b28176f25f9b5e47c702db2/.claude/skills/design-system/SKILL.md) |
| brand (UI UX Pro Max) | Brand voice, visual identity, messaging and style guides | `nextlevelbuilder/ui-ux-pro-max-skill` | ✅ | [SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/220148514edcea428b28176f25f9b5e47c702db2/.claude/skills/brand/SKILL.md) |
| ui-styling (UI UX Pro Max) | shadcn/ui and Tailwind interfaces with accessible components | `nextlevelbuilder/ui-ux-pro-max-skill` | ✅ | [SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/220148514edcea428b28176f25f9b5e47c702db2/.claude/skills/ui-styling/SKILL.md) |
| slides (UI UX Pro Max) | HTML presentations with Chart.js and design tokens | `nextlevelbuilder/ui-ux-pro-max-skill` | ✅ | [SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/220148514edcea428b28176f25f9b5e47c702db2/.claude/skills/slides/SKILL.md) |
| frontend-design-direction (ECC) | Sets a design direction before production UI work | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/frontend-design-direction/SKILL.md) |
| refactoring-ui (s0xDk) | Concrete Refactoring UI rules: constrained spacing, type, colour and shadow scales, hierarchy through weight and colour, depth through light | `s0xDk/refactoring-ui-skill` | ✅ | [SKILL.md](https://github.com/s0xDk/refactoring-ui-skill/blob/48872143abb0a8feb6d9bf58e222afbd800210b0/SKILL.md) |
| refactoring-ui (jaywilburn) | Refactoring UI guidance from design personality and colour theory down to spacing, shadows, mobile-first layout and copy | `jaywilburn/refactoring-ui-skill` | ✅ | [SKILL.md](https://github.com/jaywilburn/refactoring-ui-skill/blob/f3421560da3d01e3162cd17d91a61933bcf79b47/skills/refactoring-ui/SKILL.md) |
| refactoring-ui (edisonmbli) | Design rulebook and review layer: checks a page against Refactoring UI rules and sets tokens; pairs with a design generator | `edisonmbli/refactoring-ui-skill` | ✅ | [SKILL.md](https://github.com/edisonmbli/refactoring-ui-skill/blob/6a699669ce391c7901ca74a9935bc3641eceb496/skills/refactoring-ui/SKILL.md) |
| gsap-core (GSAP, official) | Core GSAP animation: tweens (to, from, fromTo), easing, stagger, defaults and responsive or reduced-motion animation with matchMedia | `greensock/gsap-skills` | ✅ | [SKILL.md](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-core/SKILL.md) |
| gsap-timeline (GSAP, official) | Sequences animations with timelines: position parameter, nesting and playback control | `greensock/gsap-skills` | ✅ | [SKILL.md](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-timeline/SKILL.md) |
| gsap-scrolltrigger (GSAP, official) | Scroll-linked animation: pinned sections, scrub, parallax and trigger points with ScrollTrigger | `greensock/gsap-skills` | ✅ | [SKILL.md](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-scrolltrigger/SKILL.md) |
| gsap-plugins (GSAP, official) | Registers and uses every GSAP plugin (all free now): Flip, Draggable, SplitText, ScrollSmoother, SVG drawing and morphing, custom eases | `greensock/gsap-skills` | ✅ | [SKILL.md](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-plugins/SKILL.md) |
| gsap-react (GSAP, official) | GSAP in React and Next.js with the useGSAP hook, refs, scoping and cleanup on unmount | `greensock/gsap-skills` | ✅ | [SKILL.md](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-react/SKILL.md) |
| gsap-frameworks (GSAP, official) | GSAP in Vue, Nuxt, Svelte and SvelteKit: lifecycle hooks, scoped selectors and cleanup | `greensock/gsap-skills` | ✅ | [SKILL.md](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-frameworks/SKILL.md) |
| gsap-performance (GSAP, official) | Keeps GSAP animation smooth: transforms over layout, batching, will-change and avoiding jank | `greensock/gsap-skills` | ✅ | [SKILL.md](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-performance/SKILL.md) |
| gsap-utils (GSAP, official) | The gsap.utils helpers: clamp, mapRange, interpolate, random, snap, toArray, wrap and pipe | `greensock/gsap-skills` | ✅ | [SKILL.md](https://github.com/greensock/gsap-skills/blob/aed9cfd3277740755f6bfc1155c7aa645403b760/skills/gsap-utils/SKILL.md) |
| lenis (Lenis, official) | Smooth "buttery" scroll from the Lenis authors: setup for vanilla JS, React, Next.js, Vue and Nuxt, GSAP ScrollTrigger sync, anchors, nested scroll, snap, page transitions and reduced motion | `darkroomengineering/lenis` | ✅ | [SKILL.md](https://github.com/darkroomengineering/lenis/blob/5d74a656fb5519089dd6346edc8e5595e94f91d1/skills/lenis/SKILL.md) |
| react-bits (community, not by React Bits) | Adds, customises and contributes animated components from React Bits (text effects, backgrounds, interactive UI) with Tailwind, GSAP, Three.js and Motion | `akillness/jeo-skills` | ✅ | [SKILL.md](https://github.com/akillness/jeo-skills/blob/53d7c146b63f35003af997f61b9183c5443aee6d/.agent-skills/react-bits/SKILL.md) |


<sub>[↑ Back to phases](#phases)</sub>

## 5. Build & development

| Group | Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- | --- |
| Build | Development bundle (~46k★) | Frontend, backend, full-stack and mobile workflows | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/skills/development/SKILL.md) |
| Build | Supabase (official, ~356k installs) | Supabase's own agent skill | `skills.sh` |  | [skills.sh](https://skills.sh/supabase/agent-skills/supabase) |
| Build | Supabase Builder (595★) | Postgres design, RLS, auth and storage on Supabase | `FerroxLabs/wayland` |  | [SKILL.md](https://github.com/FerroxLabs/wayland/blob/main/src/process/resources/skills-library/bodies/skills/backend-systems/supabase-builder/SKILL.md) |
| Build | Orch Add Feature (~270k★) | New feature end to end: research, plan, test-first build | `affaan-m/ECC` |  | [SKILL.md](https://github.com/affaan-m/ECC/blob/main/skills/orch-add-feature/SKILL.md) |
| Build | mcp-builder | Builds MCP servers that connect Claude to APIs | `anthropics/skills` |  | Installed (reported) · [SKILL.md](https://github.com/anthropics/skills/blob/ca45fc496a3436251f191354091d557da31c15b5/skills/mcp-builder/SKILL.md) |
| Rescue | Code Understand (3.5k★) | Maps load-bearing files and dependencies | `Ar9av/obsidian-wiki` |  | [SKILL.md](https://github.com/Ar9av/obsidian-wiki/blob/main/.skills/code-understand/SKILL.md) |
| Rescue | Codebase Classification (4.4k★) | Classifies a codebase before changes | `gptme/gptme` |  | [SKILL.md](https://github.com/gptme/gptme/blob/master/gptme/lessons/skills/codebase-classification/SKILL.md) |
| Rescue | Codebase Cleanup / Tech Debt | Finds and ranks technical debt | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/codebase-cleanup-tech-debt/SKILL.md) |
| Rescue | Tech Debt Tracker (25k★) | Scores debt severity and tracks trends | `alirezarezvani/claude-skills` |  | [SKILL.md](https://github.com/alirezarezvani/claude-skills/blob/main/.gemini/skills/tech-debt-tracker/SKILL.md) |
| Rescue | Legacy Modernizer (11.7k★) | Replaces bad parts gradually while the app runs | `Jeffallan/claude-skills` |  | [SKILL.md](https://github.com/Jeffallan/claude-skills/blob/main/skills/legacy-modernizer/SKILL.md) |
| Rescue | Refactor (~70k★) | Splits a restructure into correctly sized steps | `code-yeongyu/oh-my-openagent` |  | [SKILL.md](https://github.com/code-yeongyu/oh-my-openagent/blob/dev/packages/shared-skills/skills/refactor/SKILL.md) |
| Build | systematic-debugging (Superpowers) | Finds the root cause of a bug before proposing a fix | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/systematic-debugging/SKILL.md) |
| Build | finishing-a-development-branch (Superpowers) | Decides how to merge or wrap up a finished branch | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/finishing-a-development-branch/SKILL.md) |
| Build | lean-build (Caveman) | Builds a feature with strict scope and a clear stop point | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/lean-build/SKILL.md) |
| Build | surgical-patch (Caveman) | Fixes a bug at the narrowest layer, with regression proof | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/surgical-patch/SKILL.md) |
| Build | migration (Caveman) | Reversible schema, data, API or dependency migrations | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/migration/SKILL.md) |
| Build | caveman-commit (Caveman) | Short Conventional Commits messages | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-commit/SKILL.md) |
| Build | orch-build-mvp (ECC) | Builds a working MVP from a PRD or design doc in thin slices | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/orch-build-mvp/SKILL.md) |
| Build | orch-fix-defect (ECC) | Bug fix through a failing test, fix, review and gated commit | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/orch-fix-defect/SKILL.md) |
| Build | react-patterns (ECC) | React 18/19 hooks, Suspense and component boundaries | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/react-patterns/SKILL.md) |
| Build | typescript-patterns (ECC) | Strict, type-safe TypeScript | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/typescript-patterns/SKILL.md) |
| Build | vite-patterns (ECC) | Vite config, plugins, env variables and proxy setup | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/vite-patterns/SKILL.md) |
| Build | postgres-patterns (ECC) | Postgres schema, indexing, queries and security | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/postgres-patterns/SKILL.md) |
| Build | backend-patterns (ECC) | Backend architecture, APIs and database tuning | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/backend-patterns/SKILL.md) |
| Build | database-migrations (ECC) | Safe, reversible database migrations | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/database-migrations/SKILL.md) |
| Build | api-connector-builder (ECC) | New API connector that copies your repo's existing pattern | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/api-connector-builder/SKILL.md) |
| Rescue | safe-refactor (Caveman) | Restructures code without changing behaviour | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/safe-refactor/SKILL.md) |
| Rescue | orch-refine-code (ECC) | Behaviour-preserving refactor with tests green before and after | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/orch-refine-code/SKILL.md) |
| Rescue | ponytail-debt (Ponytail) | Lists every shortcut left in the code as a debt ledger | `DietrichGebert/ponytail` | ✅ | [SKILL.md](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail-debt/SKILL.md) |


<sub>[↑ Back to phases](#phases)</sub>

## 6. Kenya integrations

All community projects: test on sandbox keys only.

| Integration | Skill / tool | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- | --- |
| M-Pesa Daraja | M-Pesa Daraja Agent Kit (mr-macharia) | 22 skills + MCP server: STK Push, C2B, B2C, B2B, callbacks, Ratiba recurring billing, dynamic QR, tax remittance, sandbox setup, troubleshooting | `mr-macharia/mpesa-daraja-skills-and-mcp` |  | [GitHub](https://github.com/mr-macharia/mpesa-daraja-skills-and-mcp) |
| M-Pesa Daraja | mpesa-daraja (Africa Stack Skills) | Daraja endpoints, OAuth, error codes, examples | `AfricanDigitalAssetFramework/africa-stack-skills` |  | [SKILL.md](https://github.com/AfricanDigitalAssetFramework/africa-stack-skills/blob/main/east-africa/mpesa-daraja/SKILL.md) |
| M-Pesa Daraja | mpesa-mcp | MCP server for Daraja and Africa's Talking; not verified | `pypi.org` |  | [PyPI](https://pypi.org/project/mpesa-mcp/) |
| M-Pesa Daraja | iflow-mcp-daraja | Alternative Daraja MCP server; not verified | `pypi.org` |  | [PyPI](https://pypi.org/project/iflow-mcp-daraja/) |
| NCBA Bank | ncba-loop (Africa Stack Skills) | NCBA Loop API: balances, M-Pesa payments, transfers, history. Needs NCBA developer account (2–4 weeks) | `AfricanDigitalAssetFramework/africa-stack-skills` |  | [SKILL.md](https://github.com/AfricanDigitalAssetFramework/africa-stack-skills/blob/main/east-africa/ncba-loop/SKILL.md) |
| Equity Bank | equity-api (Africa Stack Skills) | Equity Bank API integration | `AfricanDigitalAssetFramework/africa-stack-skills` |  | [SKILL.md](https://github.com/AfricanDigitalAssetFramework/africa-stack-skills/blob/main/east-africa/equity-api/SKILL.md) |
| Kenya payments | Pesapal · Kopo Kopo · IntaSend · Cellulant · iPay · JamboPay · Africa's Talking | One SKILL.md each | `AfricanDigitalAssetFramework/africa-stack-skills` |  | [Collection](https://github.com/AfricanDigitalAssetFramework/africa-stack-skills) |
| KRA eTIMS | kra-etims-mcp | eTIMS schemas, validation, code, error diagnosis (OSCU, VSCU, TIS, stock) | `JacksCodeVault/kra-etims-mcp` |  | [GitHub](https://github.com/JacksCodeVault/kra-etims-mcp) |
| KRA eTIMS | slade360-etims-invoicing | Listed on skills.sh (2 installs); not reviewed | `skills.sh` |  | [skills.sh](https://www.skills.sh/) |


<sub>[↑ Back to phases](#phases)</sub>

## 7. AI integration

| Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- |
| claude-api (Anthropic, official, ~77k installs) | Build and optimize Claude API apps: tool use, prompt caching, batches | `anthropics/skills` |  | [GitHub](https://github.com/anthropics/skills/tree/main/skills/claude-api) |
| ai-sdk (Vercel, official, ~71k installs) | Streaming chat, tools and structured output in React/Next apps | `skills.sh` |  | [skills.sh](https://skills.sh/vercel/ai/ai-sdk) |
| AI Engineer (~46k★) | Production LLM apps, advanced RAG, agents | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/ai-engineer/SKILL.md) |
| LLM App Patterns (~46k★) | Architecture and integration patterns for LLM apps | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/llm-app-patterns/SKILL.md) |
| RAG Implementation (~46k★) | Chunking, embeddings, retrieval over your documents | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/rag-implementation/SKILL.md) |
| Vector Database Engineer (~46k★) | Vector stores and embeddings (e.g. pgvector on Supabase) | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/vector-database-engineer/SKILL.md) |
| AI Agent Development (~46k★) | Autonomous and multi-agent systems with tool calling | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/skills/ai-agent-development/SKILL.md) |
| AI Agents Architect (30k★) | Agent design: tools, memory, planning, orchestration | `davila7/claude-code-templates` |  | [SKILL.md](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/ai-research/ai-agents-architect/SKILL.md) |
| Cloudflare Agents SDK (official) | Stateful AI agents with scheduling on Cloudflare | `cloudflare/skills` |  | [GitHub](https://github.com/cloudflare/skills/tree/main/skills/agents-sdk) |
| LLM Evaluation (~46k★) | Automated and human evaluation of AI output | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/llm-evaluation/SKILL.md) |
| Agent Evaluation (30k★) | Behavioral testing and benchmarking of agents | `davila7/claude-code-templates` |  | [SKILL.md](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/ai-research/agent-evaluation/SKILL.md) |
| n8n-agents | Agents in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-agents/SKILL.md) |
| n8n-binary-and-data | Binary and data in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-binary-and-data/SKILL.md) |
| n8n-code-javascript | Code javascript in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-code-javascript/SKILL.md) |
| n8n-code-python | Code python in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-code-python/SKILL.md) |
| n8n-code-tool | Code tool in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-code-tool/SKILL.md) |
| n8n-error-handling | Error handling in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-error-handling/SKILL.md) |
| n8n-expression-syntax | Expression syntax in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-expression-syntax/SKILL.md) |
| n8n-mcp-tools-expert | Mcp tools expert in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-mcp-tools-expert/SKILL.md) |
| n8n-multi-instance | Multi instance in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-multi-instance/SKILL.md) |
| n8n-node-configuration | Node configuration in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-node-configuration/SKILL.md) |
| n8n-self-hosting | Self hosting in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-self-hosting/SKILL.md) |
| n8n-subworkflows | Subworkflows in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-subworkflows/SKILL.md) |
| n8n-validation-expert | Validation expert in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-validation-expert/SKILL.md) |
| n8n-workflow-patterns | Workflow patterns in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/n8n-workflow-patterns/SKILL.md) |
| using-n8n-mcp-skills | Using n8n mcp skills in n8n; see definition | `czlonkowski/n8n-skills` |  | Source candidate for original n8n bundle · [SKILL.md](https://github.com/czlonkowski/n8n-skills/blob/e037563e101749e630e6688d121d04529fe6ee7b/skills/using-n8n-mcp-skills/SKILL.md) |
| cost-aware-llm-pipeline (ECC) | Model routing by task, budgets and retries to cut LLM cost | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/cost-aware-llm-pipeline/SKILL.md) |
| prompt-caching-strategy (ECC) | Raises prompt cache hits to lower API cost and latency | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/prompt-caching-strategy/SKILL.md) |
| mcp-server-patterns (ECC) | MCP servers with the Node/TypeScript SDK | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/mcp-server-patterns/SKILL.md) |
| eval-harness (ECC) | Defines evals before and after AI-written changes | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/eval-harness/SKILL.md) |
| caveman-setup (Caveman) | Routes an app's LLM calls through the Caveman Cloud gateway to measure spend; sends traffic to a third party | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-setup/SKILL.md) |
| caveman-discover (Caveman) | Labels each LLM workflow so Caveman Cloud groups spend by workflow | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-discover/SKILL.md) |
| caveman-evidence-review (Caveman) | Read-only review of Caveman Cloud cost, traces and errors | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-evidence-review/SKILL.md) |
| caveman-learn (Caveman) | Applies token-saving fixes from a Caveman report, with consent per edit | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-learn/SKILL.md) |
| caveman-optimize (Caveman) | Evaluates a Caveman optimisation against a baseline | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-optimize/SKILL.md) |
| caveman-manage (Caveman) | Starts, approves or rolls back Caveman Cloud experiments | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-manage/SKILL.md) |


<sub>[↑ Back to phases](#phases)</sub>

## 8. SaaS & subscriptions

Three layers: separate each customer's data (multi-tenancy), charge them (subscription billing), unlock features by plan (feature gating).

| Layer | Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- | --- |
| Plan | SaaS MVP Launcher (~46k★) | Roadmap for building a SaaS from scratch | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/skills/saas-mvp-launcher/SKILL.md) |
| Tenancy | SaaS Multi-Tenant (~46k★) | Multi-tenant architecture with row-level security | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/skills/saas-multi-tenant/SKILL.md) |
| Tenancy | multi-tenant-architecture (mblode) | Tenant isolation patterns | `skills.sh` |  | [skills.sh](https://skills.sh/mblode/agent-skills/multi-tenant-architecture) |
| Tenancy | Supabase Postgres Best Practices (official, ~473k installs) | Schema, RLS and performance guidance | `skills.sh` |  | [skills.sh](https://skills.sh/supabase/agent-skills/supabase-postgres-best-practices) |
| Billing | Stripe Best Practices (Stripe, official) | Correct payments, subscriptions, webhooks | `stripe/ai` |  | [GitHub](https://github.com/stripe/ai/tree/main/skills/stripe-best-practices) |
| Billing | Upgrade Stripe (Stripe, official) | Safely upgrade Stripe SDK and API versions | `stripe/ai` |  | [GitHub](https://github.com/stripe/ai/tree/main/skills/upgrade-stripe) |
| Billing | Stripe Integration Expert (25k★) | Subscriptions with trials, proration, billing portal | `alirezarezvani/claude-skills` |  | [SKILL.md](https://github.com/alirezarezvani/claude-skills/blob/main/.gemini/skills/stripe-integration-expert/SKILL.md) |
| Billing | Stripe Integration (30k★) | Payments, subscriptions, portal, webhooks | `davila7/claude-code-templates` |  | [SKILL.md](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/development/stripe-integration/SKILL.md) |
| Billing | Billing Automation (~46k★) | Recurring billing, invoicing, dunning | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/billing-automation/SKILL.md) |
| Billing | clerk-billing (Clerk, ~17k installs) | Subscription plans through Clerk auth | `skills.sh` |  | [skills.sh](https://skills.sh/clerk/skills/clerk-billing) |
| Billing (Kenya) | daraja-recurring-billing | M-Pesa Ratiba standing orders for monthly plans | `mr-macharia/mpesa-daraja-skills-and-mcp` |  | [GitHub](https://github.com/mr-macharia/mpesa-daraja-skills-and-mcp/tree/main/skills/daraja-recurring-billing) |
| Per-feature | flowglad-feature-gating | Feature access checks by subscription, paywalls | `skills.sh` |  | [skills.sh](https://skills.sh/flowglad/skills/flowglad-feature-gating) |
| Per-feature | feature-gating (skenetechnologies) | Product-led feature gating by plan | `skills.sh` |  | [skills.sh](https://skills.sh/skenetechnologies/plg-skills/feature-gating) |
| Per-feature | Feature Flags (~47k★) | Turns features on per plan, tenant or user | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/feature-flags/SKILL.md) |
| Pricing | SaaS Pricing Strategist (~47k★) | Designs and tests tiers | `sickn33/agentic-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/agentic-awesome-skills/blob/main/plugins/agentic-awesome-skills-claude/skills/saas-pricing-strategist/SKILL.md) |
| Pricing | Usage-Based Pricing (~46k★) | Pay-per-use and credit models | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/usage-based-pricing/SKILL.md) |
| Pricing | Free Tier Strategy (~46k★) | Free tiers that convert to paid | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/free-tier-strategy/SKILL.md) |
| Pricing | Pricing Page (~99k★) | Pricing page with tiers and feature comparison | `nexu-io/open-design` |  | [SKILL.md](https://github.com/nexu-io/open-design/blob/main/design-templates/pricing-page/SKILL.md) |
| Metrics | KPI Dashboard Design (~46k★) | MRR, churn and usage dashboards | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/kpi-dashboard-design/SKILL.md) |
| Billing | customer-billing-ops (ECC) | Subscriptions, refunds, churn triage and billing-portal recovery | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/customer-billing-ops/SKILL.md) |

**Per-feature subscriptions:** store each plan's allowed features as rows (an entitlements table), check them with a feature-gating skill on every gated screen and API, and let the billing skill (Stripe or M-Pesa Ratiba) update the plan when payment succeeds or lapses.

### Tiered access: you get what you pay for

Enforce plan levels at runtime: every request checks the customer's plan, unlocks only paid features and counts usage against limits.

| Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- |
| Stigg skills (8 skills) | Entitlements platform: plans, feature gating, usage limits, credits, subscriptions, webhooks | `skills.sh` |  | [skills.sh](https://skills.sh/stiggio/skills/stigg) |
| stigg-entitlements | Per-request entitlement checks, usage reporting, resilience if the service is down | `skills.sh` |  | [skills.sh](https://skills.sh/stiggio/skills/stigg-entitlements) |
| recur-entitlements | Client- and server-side product access checks | `skills.sh` |  | [skills.sh](https://skills.sh/recur-tw/skills/recur-entitlements) |
| revenuecat-entitlements-gate (RevenueCat, official) | Subscription feature gating for mobile apps | `skills.sh` |  | [skills.sh](https://www.skills.sh/) |
| rbac-permissions-builder | Role-based permission matrix | `skills.sh` |  | [skills.sh](https://skills.sh/patricio0312rev/skills/rbac-permissions-builder) |
| organization-best-practices (Better Auth, ~38k installs) | Organizations, members, roles, membership limits | `skills.sh` |  | [skills.sh](https://skills.sh/better-auth/skills/organization-best-practices) |
| saas-entitlements (your own) | Vendor-neutral tiers on Supabase with M-Pesa or Stripe | — |  | Custom skill |

Stigg and Recur are paid third-party services; your own saas-entitlements skill avoids the vendor fee and works with M-Pesa Ratiba.


<sub>[↑ Back to phases](#phases)</sub>

## 9. Testing, quality & code review

| Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- |
| Test Strategy Document | Testing pyramid, CI gates, coverage targets | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/test-strategy-document/SKILL.md) |
| Test-Driven Development (~101k★) | Red-green-refactor; safety-net tests before changes | `addyosmani/agent-skills` |  | [SKILL.md](https://github.com/addyosmani/agent-skills/blob/main/skills/test-driven-development/SKILL.md) |
| Verification Loop (~257k★) | Builds, tests and checks before a task is done | `affaan-m/everything-claude-code` |  | [SKILL.md](https://github.com/affaan-m/everything-claude-code/blob/main/.agents/skills/verification-loop/SKILL.md) |
| Code Review (78k★) | Security, performance, maintainability review | `shareAI-lab/learn-claude-code` |  | [SKILL.md](https://github.com/shareAI-lab/learn-claude-code/blob/main/skills/code-review/SKILL.md) |
| Web Quality Audit | Performance, accessibility, SEO, best practice | `tech-leads-club/agent-skills` |  | [SKILL.md](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/(quality)/web-quality-audit/SKILL.md) |
| WCAG Audit Patterns (40k★) | Accessibility audit against WCAG 2.2 | `wshobson/agents` |  | [SKILL.md](https://github.com/wshobson/agents/blob/main/plugins/accessibility-compliance/skills/wcag-audit-patterns/SKILL.md) |
| SEO Audit (30k★) | Finds and fixes SEO issues | `davila7/claude-code-templates` |  | [SKILL.md](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/business-marketing/seo-audit/SKILL.md) |
| test-driven-development (Superpowers) | Writes the failing test before the code | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/test-driven-development/SKILL.md) |
| verification-before-completion (Superpowers) | Runs checks and shows proof before saying work is done | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/verification-before-completion/SKILL.md) |
| requesting-code-review (Superpowers) | Asks for review before merging | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/requesting-code-review/SKILL.md) |
| receiving-code-review (Superpowers) | Checks review feedback before acting on it | `obra/superpowers` | ✅ | [SKILL.md](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/receiving-code-review/SKILL.md) |
| ponytail-review (Ponytail) | Plain-English review of a change: logic, safety, load, tests, speed | `DietrichGebert/ponytail` | ✅ | [SKILL.md](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail-review/SKILL.md) |
| ponytail-audit (Ponytail) | Whole-repo quality audit, ranked; changes nothing | `DietrichGebert/ponytail` | ✅ | [SKILL.md](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail-audit/SKILL.md) |
| caveman-review (Caveman) | One line per review finding: place, problem, fix | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman-review/SKILL.md) |
| verify-and-stop (Caveman) | Proves work meets its acceptance checks without adding scope | `JuliusBrussee/caveman` | ✅ | [SKILL.md](https://github.com/JuliusBrussee/caveman/blob/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/verify-and-stop/SKILL.md) |
| tdd-workflow (ECC) | Test-first workflow: fail, pass, refactor | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/tdd-workflow/SKILL.md) |
| e2e-testing (ECC) | Playwright end-to-end tests and CI | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/e2e-testing/SKILL.md) |
| react-testing (ECC) | React Testing Library with Vitest or Jest and MSW | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/react-testing/SKILL.md) |
| browser-qa (ECC) | Checks the live UI in a browser after deploy | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/browser-qa/SKILL.md) |
| santa-method (ECC) | Two independent reviewers must both pass the work | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/santa-method/SKILL.md) |
| production-audit (ECC) | Production-readiness audit before or after launch | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/production-audit/SKILL.md) |


<sub>[↑ Back to phases](#phases)</sub>

## 10. Security & data protection

| Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- |
| Security and Hardening (~101k★) | OWASP Top 10 checks while you build | `addyosmani/agent-skills` |  | [SKILL.md](https://github.com/addyosmani/agent-skills/blob/main/skills/security-and-hardening/SKILL.md) |
| Secure Code Guardian (11.7k★) | bcrypt/argon2, parameterized SQL, CORS, authorization | `Jeffallan/claude-skills` |  | [SKILL.md](https://github.com/Jeffallan/claude-skills/blob/main/skills/secure-code-guardian/SKILL.md) |
| Security Threat Model | STRIDE analysis, attack surface, mitigations | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/security-threat-model/SKILL.md) |
| Trail of Bits skills (7.3k★) | Deep audits and audit preparation | `trailofbits/skills` |  | [GitHub](https://github.com/trailofbits/skills) |
| Daraja Credentials Security | Safe handling of M-Pesa keys and secrets | `mr-macharia/mpesa-daraja-skills-and-mcp` |  | [GitHub](https://github.com/mr-macharia/mpesa-daraja-skills-and-mcp/tree/main/skills/daraja-credentials-security) |
| Data Privacy Compliance (30k★) | GDPR-style privacy compliance (base for Kenya DPA 2019) | `davila7/claude-code-templates` |  | [SKILL.md](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/enterprise-communication/data-privacy-compliance/SKILL.md) |
| GDPR Data Handling (46k★) | Consent, data subject rights, retention in code | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/gdpr-data-handling/SKILL.md) |
| /security-review | Built-in Claude Code command reviewing branch changes | — |  | Built in |
| security-review (ECC) | Checklist for auth, user input, secrets and payments | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/security-review/SKILL.md) |
| security-scan (ECC) | Scans your .claude folder for risky settings | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/security-scan/SKILL.md) |
| agent-security-hardening (ECC) | Hardening for agents that read untrusted content or hold credentials | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/agent-security-hardening/SKILL.md) |
| web-perimeter-owasp-2025-audit (ECC) | Passive web audit mapped to OWASP Top 10:2025 | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/web-perimeter-owasp-2025-audit/SKILL.md) |
| safety-guard (ECC) | Blocks destructive commands while an agent works | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/safety-guard/SKILL.md) |
| mcp-dependency-review (ECC) | Checks MCP config for unpinned packages before you approve it | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/mcp-dependency-review/SKILL.md) |


<sub>[↑ Back to phases](#phases)</sub>

## 11. Deployment, monitoring & operations

| Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- |
| CI/CD and Automation (~101k★) | Build, test and deploy pipelines | `addyosmani/agent-skills` |  | [SKILL.md](https://github.com/addyosmani/agent-skills/blob/main/skills/ci-cd-and-automation/SKILL.md) |
| Deployment Patterns (~270k★) | Deployment workflows, CI/CD, Docker | `affaan-m/ECC` |  | [SKILL.md](https://github.com/affaan-m/ECC/blob/main/.kiro/skills/deployment-patterns/SKILL.md) |
| Deployment Plan | Release strategy, go/no-go gate, rollback | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/deployment-plan/SKILL.md) |
| Error Monitoring (74k★) | Production observability and error tracking | `thedaviddias/Front-End-Checklist` |  | [SKILL.md](https://github.com/thedaviddias/Front-End-Checklist/blob/main/skills/error-monitoring/SKILL.md) |
| SLO & Error Budget | Uptime targets and alert thresholds | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/slo-error-budget-document/SKILL.md) |
| Disaster Recovery Plan | Backups, recovery targets, failover | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/disaster-recovery-plan/SKILL.md) |
| Technical Runbook | On-call operations manual | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/technical-runbook/SKILL.md) |
| Incident Postmortem | Blameless root-cause analysis | `fattain-naime/engineering-docs` |  | [SKILL.md](https://github.com/fattain-naime/engineering-docs/blob/main/skills/incident-postmortem/SKILL.md) |
| docker-patterns (ECC) | Docker and Compose for local dev and hardened containers | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/docker-patterns/SKILL.md) |
| canary-watch (ECC) | Checks deployed URLs after each release | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/canary-watch/SKILL.md) |
| github-ops (ECC) | Issues, PRs, CI and releases on GitHub | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/github-ops/SKILL.md) |
| git-workflow (ECC) | Branching and commit conventions | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/git-workflow/SKILL.md) |


<sub>[↑ Back to phases](#phases)</sub>

## 12. Documentation, user guides & demo videos

| Audience | Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- | --- |
| Developers | Documentation Generation (~46k★) | API docs, architecture diagrams, references from code | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/documentation-generation-doc-generate/SKILL.md) |
| Developers | Codebase Onboarding (~270k★) | Handover guide, architecture map, starter CLAUDE.md | `affaan-m/ECC` |  | [SKILL.md](https://github.com/affaan-m/ECC/blob/main/pi/core/skills/codebase-onboarding/SKILL.md) |
| Developers | Wiki Onboarding (46k★) | Quick-start plus deep-dive docs | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/skills/wiki-onboarding/SKILL.md) |
| Developers | Reference Builder | Exhaustive API and technical reference | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/skills/reference-builder/SKILL.md) |
| Users | Documentation Writer (~5k★) | Step-by-step user guide using Diátaxis | `iflytek/skillhub` |  | [SKILL.md](https://github.com/iflytek/skillhub/blob/main/builtin-skills/skills/documentation-writer/SKILL.md) |
| Users | Screenshots | Screenshot of each step with Playwright | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/screenshots/SKILL.md) |
| Users | Setup Help | Walks users through setup step by step | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/setup-help/SKILL.md) |
| Video | UI Demo (~265k★) | Records a click-through walkthrough video | `affaan-m/everything-claude-code` |  | [SKILL.md](https://github.com/affaan-m/everything-claude-code/blob/main/skills/ui-demo/SKILL.md) |
| Video | Demo Video (25k★) | Narrated voiceover and scene assembly | `alirezarezvani/claude-skills` |  | [SKILL.md](https://github.com/alirezarezvani/claude-skills/blob/main/.gemini/skills/demo-video/SKILL.md) |
| Video | Video Editing | Cuts, chapters, intro/outro, captions | `affaan-m/everything-claude-code` |  | [SKILL.md](https://github.com/affaan-m/everything-claude-code/blob/main/.agents/skills/video-editing/SKILL.md) |
| Video | remotion-video | Programmatic React/Remotion video creation | `majiayu000/claude-skill-registry-data` |  | Installed (reported) · [Matching-name archived SKILL.md](https://github.com/majiayu000/claude-skill-registry-data/blob/a21980a5b576646393ed574f158d7dd92fae4c3f/data/remotion-video/SKILL.md); installed provenance unconfirmed |
| Video | ffmpeg-video | Video processing | `sundial-org/awesome-openclaw-skills` |  | Installed (reported); exact source unresolved · [Related ffmpeg-video-editor](https://github.com/sundial-org/awesome-openclaw-skills/blob/b80cde2ef85241dd4fd54a1b934f5e22835f78ba/skills/ffmpeg-video-editor/SKILL.md) |
| Video | video-making | Video production | `affaan-m/ECC` |  | Installed (reported); exact source unresolved · [Related video-editing](https://github.com/affaan-m/ECC/blob/b38be6a7f6350964d59328b52f0624e1d1d552d1/skills/video-editing/SKILL.md) |
| Developers | code-tour (ECC) | Step-by-step code walkthroughs pinned to real files and lines | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/code-tour/SKILL.md) |
| Video | watch (claude-video) | Lets the agent watch a video from a link or file: frames, transcript, answers | `bradautomates/claude-video` | ✅ | [SKILL.md](https://github.com/bradautomates/claude-video/blob/03ceb42f7fa2c4439aca01752118044baabffb8f/skills/watch/SKILL.md) |
| Video | remotion-video-creation (ECC) | Remotion rules for React video | `affaan-m/ECC` | ✅ | [SKILL.md](https://github.com/affaan-m/ECC/blob/bf100d562a6643406a67a0ec3c63a6b68058112f/skills/remotion-video-creation/SKILL.md) |


<sub>[↑ Back to phases](#phases)</sub>

## 13. Reverse engineering & umbrella collections

| Skill | What it does | Source | Scan | Link |
| --- | --- | --- | --- | --- |
| Reverse Engineering (~46k★) | Method for compiled, obfuscated, packed targets: GDB, Frida, angr | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/reverse-engineering/SKILL.md) |
| Reverse Engineer (~46k★) | Expert role for binary analysis and disassembly | `sickn33/antigravity-awesome-skills` |  | [SKILL.md](https://github.com/sickn33/antigravity-awesome-skills/blob/main/plugins/agentic-awesome-skills/skills/reverse-engineer/SKILL.md) |
| antigravity-awesome-skills (~46k★) | 2,900+ skills with catalog search | `sickn33/antigravity-awesome-skills` |  | [GitHub](https://github.com/sickn33/antigravity-awesome-skills) |
| nexu-io/open-design (~99k★) | Design, branding, PDF, poster, video-frame skills | `nexu-io/open-design` |  | [GitHub](https://github.com/nexu-io/open-design) |
| engineering-docs (Grade A) | 22 documentation skills from idea to operations | `fattain-naime/engineering-docs` |  | [GitHub](https://github.com/fattain-naime/engineering-docs) |
| Africa Stack Skills | 54 African payment and banking API skills | `AfricanDigitalAssetFramework/africa-stack-skills` |  | [GitHub](https://github.com/AfricanDigitalAssetFramework/africa-stack-skills) |
| claude-skills-collection | Curated index of official and community skills | `abubakarsiddik31/claude-skills-collection` |  | [GitHub](https://github.com/abubakarsiddik31/claude-skills-collection) |
| Anthropic skills (official) | Official Anthropic skills | `anthropics/skills` |  | [GitHub](https://github.com/anthropics/skills) |
| Stripe AI skills (official) | Official Stripe skills | `stripe/ai` |  | [GitHub](https://github.com/stripe/ai) |
| affaan-m/ECC | Everything Claude Code: 300+ skills for workflow, build, ops and verification; full list in 16.3 | `affaan-m/ECC` |  | [GitHub](https://github.com/affaan-m/ECC) |
| obra/superpowers | Brainstorm, plan, build, review and verify workflow; full list in 16.14 | `obra/superpowers` |  | [GitHub](https://github.com/obra/superpowers) |
| DietrichGebert/ponytail | Smallest-change coding and plain-English reviews; full list in 16.4 | `DietrichGebert/ponytail` |  | [GitHub](https://github.com/DietrichGebert/ponytail) |
| JuliusBrussee/caveman | Token-saving voice, subagents and Caveman Cloud spend tools; full list in 16.20 | `JuliusBrussee/caveman` |  | [GitHub](https://github.com/JuliusBrussee/caveman) |
| nextlevelbuilder/ui-ux-pro-max-skill | UI/UX design intelligence plus brand, design-system and slides skills; full list in 16.21 | `nextlevelbuilder/ui-ux-pro-max-skill` |  | [GitHub](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |


<sub>[↑ Back to phases](#phases)</sub>

## 14. Gaps to fill with your own skills

Build these with skill-creator.

- **House stack skill:** how you build with React, Vite, TypeScript, Supabase and n8n: folder structure, RLS patterns, naming.
- **M-Pesa Daraja skill:** your own rules on top of the Daraja Agent Kit: how payments match records in your apps.
- **KRA eTIMS rules skill:** your business rules on top of the kra-etims-mcp server.
- **NCBA skill:** start from ncba-loop, then add the API documents NCBA gives you with your developer account.
- **Multi-brand skill:** logo, colors and fonts for each of your brands, so every PDF, receipt, poster and video matches.
- **Kenya data protection skill:** Data Protection Act 2019 and ODPC obligations, layered on the GDPR skills.
- **Entitlements skill:** your plan → feature table and gating pattern, so every SaaS you build handles per-feature subscriptions the same way.


<sub>[↑ Back to phases](#phases)</sub>

<a id="your-claude-account"></a>
## 👤 Your Claude account: 34 skills

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/account-dark.svg">
    <img src="assets/account-light.svg" alt="Your Claude account: 14 skills you uploaded and 20 built in by Anthropic, all security-checked" width="100%">
  </picture>
</p>

Every skill in your Claude account on 16 December 2026, each placed in a phase and security-checked. The files live in [`claude-account/`](claude-account/). 14 are your own uploads. 20 are Anthropic's built-in skills: the 9 with an open Apache licence are copied here, and the 11 under Anthropic's own terms are listed by name only, because their licence doesn't allow sharing them in a public repo.

### 🧑‍💻 Your uploads (14)

| Skill | What it does | Phase | Scan | Files |
| --- | --- | --- | --- | --- |
| **brainstorming** | Explores what you want, the options and trade-offs before anything is built | 💡 01 Idea | ✅ | [SKILL.md](claude-account/my-uploads/brainstorming/SKILL.md) |
| **gsd-prompting** | Spec-driven "Get Shit Done" method: structured build prompts and plans | 🤖 03 Prompt & agents | ✅ | [SKILL.md](claude-account/my-uploads/gsd-prompting/SKILL.md) |
| **frontend-design** | Distinctive, production-grade web interfaces that avoid the generic AI look | 🎨 04 Design | ✅ | [SKILL.md](claude-account/my-uploads/frontend-design/SKILL.md) |
| **n8n-code-javascript** | JavaScript for n8n Code nodes | 🛠️ 05 Build | ✅ | [SKILL.md](claude-account/my-uploads/n8n-code-javascript/SKILL.md) |
| **n8n-code-python** | Python for n8n Code nodes | 🛠️ 05 Build | ✅ | [SKILL.md](claude-account/my-uploads/n8n-code-python/SKILL.md) |
| **n8n-expression-syntax** | Writes and fixes n8n {{ }} expressions | 🛠️ 05 Build | ✅ | [SKILL.md](claude-account/my-uploads/n8n-expression-syntax/SKILL.md) |
| **n8n-node-configuration** | Sets up n8n nodes correctly, field by field | 🛠️ 05 Build | ✅ | [SKILL.md](claude-account/my-uploads/n8n-node-configuration/SKILL.md) |
| **n8n-validation-expert** | Explains and fixes n8n validation errors | 🛠️ 05 Build | ✅ | [SKILL.md](claude-account/my-uploads/n8n-validation-expert/SKILL.md) |
| **n8n-workflow-patterns** | Proven n8n workflow shapes: webhooks, APIs, databases, AI agents, schedules | 🛠️ 05 Build | ✅ | [SKILL.md](claude-account/my-uploads/n8n-workflow-patterns/SKILL.md) |
| **n8n-mcp-tools-expert** | How to use the n8n MCP tools well | 🧠 07 AI | ✅ | [SKILL.md](claude-account/my-uploads/n8n-mcp-tools-expert/SKILL.md) |
| **saas-entitlements** | Plan and add-on feature gating for SaaS on Supabase, billed by M-Pesa or Stripe | 💳 08 SaaS | ✅ | [SKILL.md](claude-account/my-uploads/saas-entitlements/SKILL.md) |
| **ffmpeg-video** | Trims, merges, converts and edits video and audio with FFmpeg | 📚 12 Docs & video | ✅ | [SKILL.md](claude-account/my-uploads/ffmpeg-video/SKILL.md) |
| **manim-video** | 3Blue1Brown-style animated explainers with Manim | 📚 12 Docs & video | ❌ installs packages into system Python | [SKILL.md](claude-account/my-uploads/manim-video/SKILL.md) |
| **remotion-video** | Programmatic videos with React and Remotion, rendered to MP4 | 📚 12 Docs & video | ✅ | [SKILL.md](claude-account/my-uploads/remotion-video/SKILL.md) |

### 🏛️ Built in by Anthropic (20)

| Skill | What it does | Phase | Scan | Files |
| --- | --- | --- | --- | --- |
| **deep-research** | Researches a topic across many sources and writes one report | 💡 01 Idea | ✅ | Built into your account · not copied (Anthropic licence) |
| **built-in-browser** | How Claude uses the browser inside the desktop app | 🤖 03 Prompt & agents | ✅ | Built into your account · not copied (Anthropic licence) |
| **chrome-browser** | How Claude works in your Chrome through the extension | 🤖 03 Prompt & agents | ✅ | Built into your account · not copied (Anthropic licence) |
| **computer-use** | How Claude works in apps on your computer | 🤖 03 Prompt & agents | ✅ | Built into your account · not copied (Anthropic licence) |
| **import-memory** | Brings a memory export from another AI into Claude's memory | 🤖 03 Prompt & agents | ✅ | Built into your account · not copied (Anthropic licence) |
| **morning** | Your morning brief as a styled page, or set up on weekdays | 🤖 03 Prompt & agents | ✅ | Built into your account · not copied (Anthropic licence) |
| **skill-creator** | Builds, tests and improves your own skills | 🤖 03 Prompt & agents | ❌ starts a background web server | [SKILL.md](claude-account/anthropic/skill-creator/SKILL.md) |
| **algorithmic-art** | Generative art in p5.js with seeded randomness | 🎨 04 Design | ✅ | [SKILL.md](claude-account/anthropic/algorithmic-art/SKILL.md) |
| **canvas-design** | Posters and visual art as PNG or PDF, with 54 bundled fonts | 🎨 04 Design | ✅ | [SKILL.md](claude-account/anthropic/canvas-design/SKILL.md) |
| **android-widget-builder** | Home Screen widgets for the Claude app on Android | 🛠️ 05 Build | ✅ | Built into your account · not copied (Anthropic licence) |
| **iphone-widget-builder** | Home and Lock Screen widgets for the Claude app on iPhone | 🛠️ 05 Build | ✅ | Built into your account · not copied (Anthropic licence) |
| **web-artifacts-builder** | Bigger claude.ai pages with React, Tailwind and shadcn/ui | 🛠️ 05 Build | ✅ | [SKILL.md](claude-account/anthropic/web-artifacts-builder/SKILL.md) |
| **mcp-builder** | Builds MCP servers that connect Claude to outside services | 🧠 07 AI | ✅ | [SKILL.md](claude-account/anthropic/mcp-builder/SKILL.md) |
| **artifact-emulator** | Lets Claude see a page or design the way you will | 🧪 09 Test & review | ❌ starts a background process | Built into your account · not copied (Anthropic licence) |
| **docs** | Editable Claude Docs that people share and comment on | 📚 12 Docs & video | ✅ | Built into your account · not copied (Anthropic licence) |
| **docx** | Creates and edits Word documents | 📚 12 Docs & video | ✅ | [SKILL.md](claude-account/anthropic/docx/SKILL.md) |
| **google-workspace** | Makes and edits Google Docs, Sheets and Slides in your Drive | 📚 12 Docs & video | ✅ | Built into your account · not copied (Anthropic licence) |
| **pdf** | Reads, fills, merges, splits and makes PDFs | 📚 12 Docs & video | ✅ | [SKILL.md](claude-account/anthropic/pdf/SKILL.md) |
| **pptx** | Creates and edits PowerPoint decks | 📚 12 Docs & video | ✅ | [SKILL.md](claude-account/anthropic/pptx/SKILL.md) |
| **xlsx** | Creates and edits spreadsheets with working formulas | 📚 12 Docs & video | ✅ | [SKILL.md](claude-account/anthropic/xlsx/SKILL.md) |

<sub>[↑ Back to phases](#phases)</sub>

---

<p align="center"><sub>Section 15 (sources for installed entries), section 16 (the complete 1,637-skill catalog by repository), section 17 (scope and verification) and the security scan report live in <a href="CATALOG.md">CATALOG.md</a>.</sub></p>
