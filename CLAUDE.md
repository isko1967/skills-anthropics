# CLAUDE.md — skills-anthropics

This file provides guidance for AI assistants working in this repository.

## Repository Purpose

This is **Anthropic's official Agent Skills repository** — a curated collection of instructional skills that teach Claude to perform specialized tasks. Skills are declarative folders containing markdown instructions (and optional supporting scripts/assets) that Claude loads dynamically.

The repo serves three purposes:
1. **Reference implementation** — production patterns for building high-quality skills
2. **Skill marketplace** — distributable plugins via Claude Code's plugin system
3. **Educational resource** — `skill-creator` framework for building and evaluating custom skills

## Repository Structure

```
skills-anthropics/
├── .claude-plugin/
│   └── marketplace.json      # Plugin marketplace config (3 plugins)
├── spec/
│   └── agent-skills-spec.md  # Points to https://agentskills.io/specification
├── template/
│   └── SKILL.md              # Minimal starter template for new skills
├── skills/                   # 18 skills organized by category
│   │
│   │   # Document Processing (source-available / Proprietary license)
│   ├── docx/                 # Word document creation & editing
│   ├── pdf/                  # PDF reading, extraction, form handling
│   ├── pptx/                 # PowerPoint creation & editing
│   ├── xlsx/                 # Excel spreadsheet creation & editing
│   │
│   │   # Creative & Design (Apache 2.0)
│   ├── algorithmic-art/      # p5.js generative art via HTML artifacts
│   ├── canvas-design/        # Canvas-based visual design
│   ├── frontend-design/      # UI/frontend design guidance
│   ├── slack-gif-creator/    # Animated GIF creation (Python: Pillow, imageio)
│   ├── theme-factory/        # CSS theme generation
│   │
│   │   # Development & Technical (Apache 2.0)
│   ├── claude-api/           # Claude API + SDK docs (multi-language)
│   ├── mcp-builder/          # MCP server scaffolding + evals (Python: anthropic, mcp)
│   ├── skill-creator/        # Skill dev framework with eval pipeline (Python)
│   ├── web-artifacts-builder/# Web artifact generation
│   ├── webapp-testing/       # Playwright-based web app testing (Python)
│   │
│   │   # Enterprise & Communication (Apache 2.0)
│   ├── brand-guidelines/     # Brand-aware content generation
│   ├── doc-coauthoring/      # Document co-authoring workflows
│   ├── internal-comms/       # Internal communications assistance
│   └── ...
├── README.md
└── THIRD_PARTY_NOTICES.md
```

## Skill Anatomy

Every skill is a folder containing at minimum a `SKILL.md` file:

```markdown
---
name: my-skill-name          # lowercase, hyphens (required, unique)
description: When and what   # triggers + purpose (required)
license: Apache-2.0          # or Proprietary
---

# Skill Title

[Main instructions Claude follows when this skill is active]

## Section A
...
```

**Rules for SKILL.md:**
- `name` — must be unique, lowercase, hyphen-separated
- `description` — critical for triggering; Claude uses this to decide when to load the skill. Write it as "Use when..." or "TRIGGER when..." with clear signal phrases
- The markdown body is the actual instruction set — Claude reads and follows it
- Use progressive disclosure: put essential info first, edge cases later

Skills may also contain:
- `scripts/` — Python or shell utilities
- `examples/` — sample inputs/outputs
- `templates/` — reusable file templates
- `evals/evals.json` — evaluation test cases
- `requirements.txt` — Python dependencies (installed per-skill, not globally)
- `LICENSE.txt` — explicit license terms

## Plugin Marketplace Configuration

`.claude-plugin/marketplace.json` registers three installable plugins:

| Plugin | Skills Included |
|--------|----------------|
| `document-skills` | xlsx, docx, pptx, pdf |
| `example-skills` | algorithmic-art, brand-guidelines, canvas-design, doc-coauthoring, frontend-design, internal-comms, mcp-builder, skill-creator, slack-gif-creator, theme-factory, web-artifacts-builder, webapp-testing |
| `claude-api` | claude-api |

To add a new skill to a plugin, add its path to the `skills` array in the appropriate plugin entry.

## Development Workflows

### Adding a New Skill

1. Copy `template/SKILL.md` into a new folder under `skills/your-skill-name/`
2. Fill in the `name` and `description` frontmatter
3. Write the instruction body
4. Add the skill path to the appropriate plugin in `.claude-plugin/marketplace.json`
5. Add a `LICENSE.txt` (use Apache 2.0 for open-source skills)

### Iterating on a Skill (use skill-creator)

The `skill-creator` skill provides a full eval pipeline:

```
skills/skill-creator/
├── SKILL.md                   # Main skill instructions
├── scripts/
│   ├── run_eval.py            # Run Claude on eval test cases
│   ├── run_benchmark.py       # Variance analysis across runs
│   └── run_description_improver.py  # Optimize skill description for triggering
└── eval-viewer/
    └── generate_review.py     # HTML review report from eval results
```

Eval test cases live in `evals/evals.json` within each skill folder.

### Running Python Scripts

Scripts are standalone — install dependencies per-skill:

```bash
# slack-gif-creator
pip install pillow imageio imageio-ffmpeg numpy

# mcp-builder scripts
pip install anthropic mcp
```

No root-level package manager or build step exists. There is no `npm install`, `make`, or unified test runner.

## Conventions

### File Naming
- Skill folders: `lowercase-hyphenated`
- SKILL.md: always uppercase, always at the skill root
- Scripts: `snake_case.py`

### Licenses
- Open-source skills: Apache 2.0 (most skills in `example-skills`)
- Document skills: Source-available, Proprietary (docx, pdf, pptx, xlsx)
- Always include a `LICENSE.txt` in each skill folder

### Commit Style
- Use descriptive, imperative commit messages
- Reference PR numbers where applicable (e.g., `skill-creator: drop ANTHROPIC_API_KEY requirement (#547)`)

### What NOT to Do
- Do not add a root-level `package.json`, `pyproject.toml`, or similar — there is no unified build system
- Do not modify skill instructions for document skills (docx/pdf/pptx/xlsx) without understanding the proprietary license implications
- Do not add CI/CD pipelines without explicit instruction — none exist by design

## Installing Skills (for users/testers)

```bash
# Register marketplace
/plugin marketplace add anthropics/skills

# Install by plugin name
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
/plugin install claude-api@anthropic-agent-skills
```

After installing, invoke skills naturally: *"Use the PDF skill to extract form fields from this file."*

## Key Reference Links

- Agent Skills specification: https://agentskills.io/specification
- What are skills?: https://support.claude.com/en/articles/12512176-what-are-skills
- Creating custom skills: https://support.claude.com/en/articles/12512198-creating-custom-skills
- Claude API skills guide: https://docs.claude.com/en/api/skills-guide
