# CLAUDE.md — AI Assistant Guide for skills-anthropics

This file provides context for AI assistants (Claude Code and others) working in this repository.

## Repository Overview

This is Anthropic's official **Agent Skills** reference repository. It contains 17 skills organized as self-contained folders that Claude loads dynamically to perform specialized tasks. The repository is a mix of documentation, reference materials, and supporting scripts — not a single compiled project.

- **Spec**: [agentskills.io](http://agentskills.io) | [spec/agent-skills-spec.md](./spec/agent-skills-spec.md)
- **Remote**: http://local_proxy@127.0.0.1:39719/git/isko1967/skills-anthropics

---

## Repository Structure

```
skills-anthropics/
├── .claude-plugin/
│   └── marketplace.json          # Plugin marketplace registry (3 plugin collections)
├── skills/                       # 17 skill directories (see Skills Inventory below)
│   ├── <skill-name>/
│   │   ├── SKILL.md              # Required: YAML frontmatter + instructions
│   │   ├── LICENSE.txt           # Apache 2.0 (open source) or proprietary
│   │   ├── scripts/              # Optional: executable scripts (Python/Bash)
│   │   ├── references/           # Optional: large reference documentation
│   │   ├── assets/               # Optional: fonts, templates, static resources
│   │   ├── agents/               # Optional: sub-agent definitions
│   │   └── examples/             # Optional: example code and templates
├── spec/
│   └── agent-skills-spec.md      # Points to agentskills.io/specification
├── template/
│   └── SKILL.md                  # Minimal starting template for new skills
├── README.md                     # Public-facing overview and installation guide
├── THIRD_PARTY_NOTICES.md        # Licensing for bundled third-party components
└── CLAUDE.md                     # This file
```

---

## Skills Inventory

### Document Skills (source-available, not open source)
| Skill | Purpose |
|-------|---------|
| `docx` | Word document creation, editing, and analysis via raw XML + docx-js |
| `pdf` | PDF processing: merge, split, extract, fill forms, OCR (uses pandoc, LibreOffice) |
| `pptx` | PowerPoint creation and editing via PptxGenJS |
| `xlsx` | Excel spreadsheet creation and manipulation |

### Example Skills (Apache 2.0)
| Skill | Purpose |
|-------|---------|
| `algorithmic-art` | Generative art using p5.js with seeded randomness |
| `brand-guidelines` | Anthropic official brand colors, typography, and visual identity |
| `canvas-design` | PDF/PNG visual art creation with design philosophy |
| `claude-api` | SDK documentation for Python, TypeScript, Go, Java, Ruby, PHP, C#, and curl |
| `doc-coauthoring` | Structured document co-authoring workflow |
| `frontend-design` | Production-grade frontend UI creation guidelines |
| `internal-comms` | Templates for newsletters, status reports, FAQs |
| `mcp-builder` | Guide for creating Model Context Protocol servers (TypeScript/Python) |
| `skill-creator` | Comprehensive skill creation, evaluation, and optimization framework |
| `slack-gif-creator` | Animated GIF creation optimized for Slack (Python: Pillow, imageio) |
| `theme-factory` | Pre-set and custom color/font themes for artifacts |
| `web-artifacts-builder` | React/TypeScript artifact bundling with shadcn/ui + Tailwind |
| `webapp-testing` | Playwright-based web app testing automation |

---

## Skill File Conventions

### SKILL.md Structure (required for every skill)

```markdown
---
name: skill-name           # Unique, lowercase, hyphens for spaces
description: >             # Critical: triggers when/how skill is used
  One or two sentences describing when and how to use this skill.
license: Apache 2.0        # Optional: reference to LICENSE.txt
compatibility: ...         # Optional: required tools/dependencies
---

# Skill Title

[Instructions in imperative form that Claude will follow]
```

**Critical rules for SKILL.md:**
- `name` must be unique across all skills
- `description` is the most important field — it determines when Claude triggers the skill; make it precise and "pushy" to combat under-use
- Keep total SKILL.md size under ~500 lines; use `references/` for larger docs
- Write instructions in imperative form ("Do X", "Always Y", "Never Z")
- Use progressive disclosure: metadata → SKILL.md body → bundled resources

### Naming Conventions
- Skill directories: `kebab-case`
- Python files: `snake_case.py`
- Shell scripts: `descriptive-name.sh` (must be executable)
- No TypeScript/JavaScript build configs at root (each skill manages its own)

---

## Plugin Marketplace Configuration

`.claude-plugin/marketplace.json` defines three plugin bundles:

| Plugin | Skills Included |
|--------|----------------|
| `document-skills` | xlsx, docx, pptx, pdf |
| `example-skills` | algorithmic-art, brand-guidelines, canvas-design, doc-coauthoring, frontend-design, internal-comms, mcp-builder, skill-creator, slack-gif-creator, theme-factory, web-artifacts-builder, webapp-testing |
| `claude-api` | claude-api |

When adding a new skill, register it in the appropriate plugin array in `marketplace.json`.

---

## Development Workflows

### Adding a New Skill

1. Copy `template/SKILL.md` into `skills/<new-skill-name>/SKILL.md`
2. Fill in `name`, `description`, and instructions
3. Add `LICENSE.txt` (use Apache 2.0 for open-source contributions)
4. Add supporting files to `scripts/`, `references/`, or `assets/` as needed
5. Register the skill in `.claude-plugin/marketplace.json` under the appropriate plugin
6. Test the skill manually by loading it in Claude Code via `/plugin install`

### Modifying an Existing Skill

1. Read the skill's `SKILL.md` fully before editing
2. If adding large reference content, put it in `references/` and link from `SKILL.md`
3. Scripts must remain self-contained and runnable independently
4. Keep scripts from leaking API keys — filter environment variables when invoking Claude subprocesses

### Git Workflow

- Development branch convention: `claude/<description>-<session-id>`
- Always push with: `git push -u origin <branch-name>`
- Commit messages should be descriptive and reference what changed in which skill
- No CI/CD pipelines currently configured; testing is manual

---

## Scripting Patterns

### Python Scripts
Located in `skills/<skill>/scripts/`. Key patterns:
- Use `argparse` or document `--help` usage at top of file
- Filter `CLAUDECODE` and API key env vars before subprocess invocations
- Scripts are individually runnable; avoid shared state across scripts

### Bash Scripts
Located in `skills/<skill>/scripts/`. Key patterns:
- Always set `#!/bin/bash` and handle errors
- Use absolute paths or clearly document working directory expectations
- `web-artifacts-builder` scripts: `init-artifact.sh` (project setup), `bundle-artifact.sh` (single-HTML output)

### Evaluation Frameworks
- `skill-creator` uses `evals/evals.json` JSON test case structure with `run_eval.py`
- `mcp-builder` uses `evaluation.py` + XML evaluation files
- `webapp-testing` uses Playwright with `with_server.py` for server lifecycle management

---

## Licensing

| License | Applied To |
|---------|-----------|
| Apache 2.0 | All example skills (algorithmic-art, canvas-design, brand-guidelines, doc-coauthoring, frontend-design, internal-comms, mcp-builder, skill-creator, slack-gif-creator, theme-factory, web-artifacts-builder, webapp-testing, claude-api) |
| Proprietary/Source-Available | Document skills (docx, pdf, pptx, xlsx) |

Third-party components (FFmpeg, imageio, imageio-ffmpeg) are documented in `THIRD_PARTY_NOTICES.md`.

**Do not change the license of document skills** — they are intentionally source-available, not open source.

---

## Key Dependencies by Skill

| Skill | Runtime Dependencies |
|-------|---------------------|
| `slack-gif-creator` | Python: Pillow, imageio, imageio-ffmpeg, numpy |
| `web-artifacts-builder` | Node.js: Vite, React, TypeScript, Tailwind, shadcn/ui, Parcel, html-inline |
| `webapp-testing` | Python: Playwright (`playwright install`) |
| `pdf` | pandoc, LibreOffice (system-level) |
| `pptx` | Node.js: pptxgenjs |
| `docx` | Node.js: docx-js |
| `algorithmic-art` | Browser: p5.js (CDN) |

---

## What NOT to Do

- **Do not add a root-level `package.json` or build system** — each skill manages its own dependencies
- **Do not add CI/CD workflows** without confirming with the team
- **Do not commit API keys or credentials** — use environment variables
- **Do not modify `THIRD_PARTY_NOTICES.md` manually** — it must be kept in sync with actual bundled components
- **Do not change document skill licenses** to open source
- **Do not exceed ~500 lines in SKILL.md** — move large content to `references/`
- **Do not use interactive git flags** (`git rebase -i`, `git add -i`)

---

## Useful Commands

```bash
# Install skills in Claude Code
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills

# Run skill-creator evaluation
cd skills/skill-creator && python scripts/run_eval.py

# Run webapp-testing with server
cd skills/webapp-testing && python scripts/with_server.py

# Bundle a web artifact
cd skills/web-artifacts-builder && bash scripts/bundle-artifact.sh
```
