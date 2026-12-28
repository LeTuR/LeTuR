### Hey, I'm Arthur (LeTuR) 👋

🤖 Agentic / DevOps Engineer — I build tools that let coding agents work side by side, and the infrastructure under them. Most of it lives at [Thurbeen](https://github.com/Thurbeen).

---

#### 📦 thurbox — the centrepiece

- [thurbox](https://github.com/Thurbeen/thurbox) — Coding agents side by side in one terminal: a TUI you reshape in Lua, on Fleet, a declarative Task engine whose sessions outlive the interface, locally or over ssh (Rust)

```bash
# Linux / macOS
curl -fsSL https://raw.githubusercontent.com/Thurbeen/thurbox/main/scripts/install.sh | sh
```

```powershell
# Windows (PowerShell)
irm https://raw.githubusercontent.com/Thurbeen/thurbox/main/scripts/install.ps1 | iex
```

#### 🧩 thurbox mods

- [thurbox-info-panel](https://github.com/Thurbeen/thurbox-info-panel) — Session, git, agent, account quota and system readouts beside the terminal, as framed cards (Lua)
- [thurbox-status-cards](https://github.com/Thurbeen/thurbox-status-cards) — The session column as cards grouped by what needs you, with the tree one key away (Lua)
- [thurbox-modeline](https://github.com/Thurbeen/thurbox-modeline) — One row: place, branch, diff, session states, agent, machine load and a clock (Lua)
- [thurbox-mission-control](https://github.com/Thurbeen/thurbox-mission-control) — Every session as a live tile on `alt+o`, in three layouts (Lua)
- [thurbox-zen-rail](https://github.com/Thurbeen/thurbox-zen-rail) — Swaps the hidden session list for a rail of status dots: peek at a session, jump to the one that needs you (Lua)
- [thurbox-code-review](https://github.com/Thurbeen/thurbox-code-review) — A review pane on `F7`: the session's diff against its base branch, with notes sent to the agent (Lua)
- [thurbox-my-prs](https://github.com/Thurbeen/thurbox-my-prs) — The open pull and merge requests you authored, on every GitHub, GitLab and Azure DevOps host you are logged into, grouped by what each waits on (Python)
- [thurbox-contributions](https://github.com/Thurbeen/thurbox-contributions) — Your contributions across GitHub and GitLab: today, this week, the last 12 months and a daily heatmap of the year (Python)
- [thurbox-claude-accounts](https://github.com/Thurbeen/thurbox-claude-accounts) — Several Claude Code accounts: login and quota per account, a session on the one you choose, and moving a session between them (Python)
- [thurbox-fleetlens](https://github.com/Thurbeen/thurbox-fleetlens) — Fleet Lens: browse Fleet v3 resources, Tasks first, in one keyboard-first float (Lua)
- [thurbox-doom](https://github.com/Thurbeen/thurbox-doom) — DOOM's engine and WADs in a pane of their own on `F5`, because it had to be done (C)

#### 🛰️ Fleet

- [Fleet](https://github.com/Thurbeen/thurbox/tree/main/docs/fleet) — The engine under thurbox, shipped with it: declare Tasks, controllers run one agent session per brief and record the result (Rust)
- [vega](https://github.com/Thurbeen/vega) — VEGA, a Mission Control for Fleet: it dispatches and follows, worker Tasks do the work (Rust)
- [herdr-fleetlens](https://github.com/Thurbeen/herdr-fleetlens) — Fleet Lens for the Herdr app: every Fleet resource kind in one float, with Herdr's live sessions on top (JavaScript)
- [fleet-reviewer](https://github.com/Thurbeen/fleet-reviewer) — Deprecated in favour of thurstack, whose Fleet plugin starts the same review Tasks (TypeScript)
- [fleet-factory](https://github.com/Thurbeen/fleet-factory) — Software factory on Fleet: ticket board to production and back, as infrastructure as code (TypeScript)
- [agent-observability](https://github.com/Thurbeen/agent-observability) — Grafana dashboards, Prometheus alerts and an OpenTelemetry quick-start for Fleet and thurbox

#### 🧠 Agent skills

- [publish](https://github.com/Thurbeen/publish) — Gates committed work — adversarial review, tests, lint, docs — before it pushes and opens the change request
- [thurview](https://github.com/Thurbeen/thurview) — Your agent reviews an opened pull or merge request on the forge and keeps that review current until it merges (TypeScript)
- [thurstack](https://github.com/Thurbeen/thurstack) — Software-factory skills for coding agents: a ticket, alert or request through refine, build, review, merge and release, with a Fleet plugin that runs them as Tasks (TypeScript)
- [agent-playbooks](https://github.com/Thurbeen/agent-playbooks) — An engine-neutral format for multi-stage agent flows: the skill each stage runs, the outputs passed between runs and the gates (Python)

#### 🧰 More at Thurbeen

- [gdcruiser](https://github.com/Thurbeen/gdcruiser) — Static dependency analyzer and architecture-rule checker for Godot projects (Python)
- [thurcast](https://github.com/Thurbeen/thurcast) — A workshop for game assets on your computer: ask your coding agent, approve the picture, get a 3D model you can use (TypeScript)

#### 💼 Personal projects

- 🔢 [terraform-provider-sequence](https://github.com/LeTuR/terraform-provider-sequence) — Terraform provider for zero-padded sequential numbers gated by a trigger (Go)
- 🌐 [portfolio](https://github.com/LeTuR/portfolio) — Personal portfolio site (static HTML/CSS, GitHub Pages)

---

<p align="center">
  🌐 <a href="https://letur.github.io/portfolio/">Portfolio</a> · 💼 <a href="https://www.linkedin.com/in/arthur-cesar%C3%A9-herriau-a4a017153/">LinkedIn</a>
</p>
