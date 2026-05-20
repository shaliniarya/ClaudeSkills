# Claude Skills

A collection of custom slash commands for [Claude Code](https://claude.ai/code) that supercharge your workflow with ready-to-use AI skills.

---

## What are Claude Skills?

Claude Skills are custom slash commands you install into Claude Code. Once installed, you trigger them by typing `/skill-name` in any Claude Code session — or just by describing what you want in plain English.

Each skill is a single `.md` file that gives Claude a specialist persona, a structured workflow, and ready-to-use output formats for a specific task.

---

## Skills in this repo

| Skill | Command | What it does |
|-------|---------|-------------|
| LinkedIn Optimizer | `/linkedin` | Audits your LinkedIn profile, scores it out of 10, and rewrites every section so it's recruiter-ready |

---

## Quick start

### Step 1 — Clone this repo

```bash
git clone https://github.com/shaliniarya/ClaudeSkills.git
```

### Step 2 — Install the skills you want

Copy any skill file into your global Claude commands folder:

```bash
# Install all skills at once
cp ClaudeSkills/.claude/commands/*.md ~/.claude/commands/

# Or install a single skill
cp ClaudeSkills/.claude/commands/linkedin.md ~/.claude/commands/
```

> **First time?** The `~/.claude/commands/` folder may not exist yet. Create it first:
> ```bash
> mkdir -p ~/.claude/commands
> ```

### Step 3 — Use the skill

Open any Claude Code session and type the command:

```
/linkedin
```

Or just describe what you want in plain English — Claude will recognise the intent automatically.

---

## Skill details

### `/linkedin` — LinkedIn Profile Optimizer

**Trigger phrases** (no need to type `/linkedin` exactly):
- "review my LinkedIn"
- "optimize my LinkedIn"
- "how good is my LinkedIn?"
- "make my profile recruiter-ready"
- "improve my headline / summary / bio"
- "help me rebrand on LinkedIn"
- Upload a LinkedIn PDF export — it detects it automatically

**What you get:**

1. **Profile audit** — every section extracted and reviewed
2. **Score out of 10** — section-by-section table + weighted overall score
3. **Top 5 fixes** — ranked by impact, with a one-line fix for each
4. **Ready-to-paste rewrites** for:
   - 3 headline variants (job seeker / thought leader / business development)
   - Full About / Summary section
   - All experience bullet points (impact-first, CAR format)
   - Top 20 skills to add (and which to remove)
   - Featured section strategy
   - Banner image concept
5. **Keyword & SEO audit** — 10 target keywords + where to add them
6. **15-minute action plan** — a checklist to implement everything right now

**How to use it:**

Option A — Upload your LinkedIn PDF:
> LinkedIn profile → More → Save to PDF → upload to Claude Code

Option B — Paste your profile text:
> Go to your LinkedIn profile → Select All (`Cmd+A`) → Copy (`Cmd+C`) → paste into Claude Code

---

## How to add your own skill

1. Create a new `.md` file in `.claude/commands/`
2. Write your skill as a structured prompt — define the persona, workflow, and output format
3. Copy it to `~/.claude/commands/` to use it globally
4. Submit a PR to share it here!

**Naming convention:** use lowercase with hyphens, e.g. `cv-writer.md`, `email-coach.md`, `pitch-deck.md`

---

## Requirements

- [Claude Code](https://claude.ai/code) (CLI, desktop app, or VS Code extension)
- Any Claude plan (Free, Pro, or Teams)

---

## Contributing

Contributions welcome. To add a skill:

1. Fork this repo
2. Add your `.md` skill file to `.claude/commands/`
3. Update the skills table in this README
4. Open a pull request

Please make sure your skill file contains no personal data, API keys, or organisation-specific information before submitting.

---

## License

MIT — free to use, modify, and share.
