# Claude Code Capabilities for Brainstorming → PRD Workflow

## Context

When starting a new software project, ideas are scattered and unstructured. The goal is to progressively refine them into a usable PRD. Claude Code has a rich set of capabilities that can assist at every stage of this funnel: **raw ideas → structured themes → technical feasibility → PRD draft**.

This document maps each capability to where it's most useful in that process.

---

## 1. Conversational Brainstorming (Built-in)

The most fundamental tool. Claude Code is a conversational agent — you can dump raw ideas, half-formed thoughts, and "what if" scenarios directly in the chat. It will:

- Ask clarifying questions to sharpen vague ideas
- Identify contradictions or gaps between ideas
- Suggest related features you haven't considered
- Group scattered thoughts into coherent themes

**How to use**: Just talk. Describe what you're imagining, even if messy. Claude will help organize it.

---

## 2. Web Research (`WebSearch` + `WebFetch`)

Validate ideas against the real world without leaving the terminal.

| Tool | What it does | Brainstorming use |
|------|-------------|-------------------|
| `WebSearch` | Search the web, get sourced results | Market research, competitor analysis, "does X already exist?" |
| `WebFetch` | Fetch and analyze a specific URL | Deep-dive into a competitor's landing page, read a blog post about a similar product |

**Example prompts**:
- "Search for existing tools that do X and summarize their approaches"
- "Fetch this competitor's pricing page and analyze their feature tiers"
- "What are the current best practices for Y in 2026?"

---

## 3. Library & Framework Research (`context7` MCP)

When an idea depends on a specific technology, get up-to-date documentation instantly.

| Tool | Purpose |
|------|---------|
| `resolve-library-id` | Find the right library for a need |
| `query-docs` | Get current docs, API signatures, code examples |

**Brainstorming use**: Quickly answer "is this technically feasible?" and "what would the implementation look like?" without leaving the conversation. Helps convert vague technical ideas into concrete, grounded requirements.

**Example**: "Can Supabase handle real-time subscriptions with row-level security?" → query the docs, get a concrete answer, feed it back into the PRD.

---

## 4. Browser Automation (`playwright` MCP)

Interact with live websites and applications directly from Claude Code.

**Key tools**: `browser_navigate`, `browser_snapshot`, `browser_take_screenshot`, `browser_click`, `browser_fill_form`, `browser_evaluate`

**Brainstorming uses**:
- **Competitor analysis**: Navigate to competitor products, take screenshots, analyze their UX flows
- **Inspiration gathering**: Browse design galleries, capture UI patterns
- **Prototype validation**: If you build a quick HTML prototype, test it live in-browser
- **Visual documentation**: Screenshot existing apps to reference in your PRD ("our flow should work like this, but with X change")

---

## 5. Specialized Agents (`Task` tool)

Delegate research and analysis to parallel sub-agents for faster exploration.

| Agent Type | Best for |
|------------|----------|
| **Explore** | Searching codebases, finding patterns, understanding existing code |
| **Plan** | Designing implementation approaches, identifying trade-offs |
| **general-purpose** | Open-ended research, multi-step analysis |

**Brainstorming use**: Launch multiple Explore agents in parallel to research different aspects of an idea simultaneously. Use the Plan agent to evaluate feasibility of a feature.

---

## 6. Frontend Prototyping (`/frontend-design` skill)

Quickly materialize ideas as visual prototypes.

**What it does**: Creates distinctive, production-grade frontend interfaces — not generic wireframes. Bold typography, creative layouts, animations.

**Brainstorming use**: When words aren't enough, build a quick visual prototype to test whether an idea "feels right." Move from abstract feature descriptions to something you can see and interact with. This is especially powerful combined with Playwright to then screenshot/test the result.

**Invoke with**: `/frontend-design`

---

## 7. Structured Planning (`/make-plan` + `/do` commands)

When ideas start solidifying, transition to structured execution.

| Command | Purpose |
|---------|---------|
| `/make-plan` | Create a phased implementation plan with documentation discovery |
| `/do` | Execute a plan using orchestrated sub-agents |

**PRD workflow use**: Once brainstorming converges, use `/make-plan` to structure the output into an actionable plan. This bridges the gap between "PRD document" and "implementation."

---

## 8. File & Project Management (Built-in tools)

| Tool | Purpose |
|------|---------|
| `Read` | Read any file (markdown, images, PDFs, notebooks) |
| `Write` | Create new files |
| `Edit` | Modify existing files |
| `Glob` | Find files by pattern |
| `Grep` | Search file contents |
| `Bash` | Run any shell command |

**PRD use**: Maintain your PRD as a living markdown file. Claude can read it, edit sections, search for specific requirements, and keep it updated as ideas evolve.

---

## 9. Marketplace: Installable Plugins & MCP Integrations

Beyond what's already installed, the plugin marketplace offers additional capabilities that can strengthen the brainstorming-to-PRD pipeline.

### Plugins

#### `feature-dev` — Structured Feature Development
A 7-phase workflow: Discovery → Codebase Exploration → Clarifying Questions → Architecture Design → Implementation → Quality Review → Summary. Includes 3 specialized agents (code-explorer, code-architect, code-reviewer).

**PRD use**: Once a feature in your PRD is well-defined, use `/feature-dev` to plan its full architecture before writing code. The Discovery and Architecture phases are useful even at the PRD stage to validate feasibility.

#### `claude-code-setup` — Automation Recommender
Analyzes your codebase and recommends automations: MCP servers, skills, hooks, subagents, and slash commands.

**PRD use**: Once you start building, this plugin can scan what you've built so far and suggest tools/integrations you should add — feeding back into your PRD's "tooling and infrastructure" section.

#### `claude-md-management` — CLAUDE.md Management
- `/revise-claude-md`: Captures session learnings into project instructions
- Audits CLAUDE.md against the actual codebase

**PRD use**: As your project evolves, keep your project instructions (CLAUDE.md) aligned with the PRD. Session learnings from brainstorming get captured as durable instructions.

#### `explanatory-output-style` — Educational Insights
Provides `★ Insight` boxes explaining implementation choices and patterns during work. Helps understand trade-offs.

**PRD use**: During brainstorming, get educational context on technologies and patterns you're considering. Understand trade-offs more deeply.

#### `hookify` — Custom Hooks via Markdown
Create custom validation and automation rules:
- Pattern matching with regex on any event (bash commands, file edits, prompts)
- Actions: warn or block

**PRD use**: Set up guardrails during the brainstorming phase — e.g., warn if someone tries to implement before the PRD is approved, or enforce naming conventions early.

### External MCP Integrations

| Integration | What it adds | PRD relevance |
|-------------|-------------|---------------|
| **supabase** / **firebase** | Backend services | Prototype backend feasibility during PRD |
| **firecrawl** | Web scraping/crawling | Deep competitor analysis, scrape product pages at scale |
| **greptile** | AI-powered code search | Understand existing codebases when writing PRDs for enhancements |
| **superpowers** | Brainstorming, TDD, debugging skills | Dedicated brainstorming skills |

### Adding New Marketplaces

The plugin system supports community marketplaces beyond the two installed:
```
/plugin marketplace add <github-url>
```

Any GitHub repo with the `.claude-plugin/marketplace.json` structure can serve as a marketplace. This means the ecosystem is extensible — if a specific brainstorming or PRD tool doesn't exist yet, you (or the community) can build and publish one.

### Plugin Installation

```bash
/plugin install feature-dev@claude-plugins-official        # structured feature development
/plugin install claude-code-setup@claude-plugins-official   # automation recommender
/plugin install claude-md-management@claude-plugins-official # CLAUDE.md management
/plugin install explanatory-output-style@claude-plugins-official # educational insights
/plugin install hookify@claude-plugins-official             # custom hooks
```
