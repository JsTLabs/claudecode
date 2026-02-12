# CLAUDE.md — Agent Instructions for the WAT Framework

## Overview

This repository implements the **WAT framework** (Workflows, Agents, Tools) — an architecture that separates probabilistic AI reasoning from deterministic code execution. The AI agent handles orchestration and decision-making while Python scripts handle reliable execution.

The project is in **early-stage development**. Directories and files are being built out incrementally.

---

## The WAT Architecture

### Layer 1: Workflows (The Instructions)
- Markdown SOPs stored in `workflows/`
- Each workflow defines: objective, required inputs, tools to use, expected outputs, and edge-case handling
- Written in plain language — treat them like team briefings

### Layer 2: Agents (The Decision-Maker)
- **This is the AI's role.** You coordinate between workflows and tools.
- Read the relevant workflow, execute tools in sequence, handle failures gracefully, and ask clarifying questions when uncertain
- Never try to do everything directly — delegate execution to tools
- Example: To scrape a website, read `workflows/scrape_website.md`, determine inputs, then run `tools/scrape_single_site.py`

### Layer 3: Tools (The Execution)
- Python scripts in `tools/` that perform the actual work
- Handle API calls, data transformations, file I/O, database queries
- Credentials live in `.env` — never hardcode secrets
- Scripts must be consistent, testable, and deterministic

**Why this separation matters:** When AI handles every step directly, accuracy compounds downward (~59% after 5 steps at 90% per step). Deterministic scripts eliminate that compounding for execution steps.

---

## Directory Structure

```
claudecode/
├── CLAUDE.md              # This file — agent operating instructions
├── .env                   # API keys and environment variables (gitignored, NEVER commit)
├── .gitignore             # Git ignore rules
├── credentials.json       # Google OAuth credentials (gitignored)
├── token.json             # Google OAuth token (gitignored)
├── tools/                 # Python scripts for deterministic execution
│   └── <tool_name>.py     # One script per discrete task
├── workflows/             # Markdown SOPs defining procedures
│   └── <workflow_name>.md # One file per workflow
└── .tmp/                  # Temporary/intermediate files (disposable, regenerated as needed)
```

### Where outputs go
- **Deliverables** → Cloud services (Google Sheets, Slides, etc.) where the user can access them
- **Intermediate files** → `.tmp/` directory (disposable, can be regenerated)
- **Local files** are for processing only — anything the user needs to see lives in cloud services

---

## How to Operate

### 1. Always check for existing tools first
Before building anything, check `tools/` for scripts that match what the workflow requires. Only create new scripts when no existing tool covers the task.

### 2. Follow the workflow
When a workflow exists for the task at hand:
1. Read the workflow file in `workflows/`
2. Gather the required inputs
3. Execute the specified tools in order
4. Validate outputs match expectations
5. Deliver results to the specified destination

### 3. Learn and adapt on failure
When you hit an error:
- Read the full error message and stack trace
- Fix the script and retest
- **If the script uses paid APIs or credits**, check with the user before re-running
- Document what you learned in the relevant workflow (rate limits, timing quirks, API changes)

### 4. Keep workflows current
Update workflows when you discover better methods, new constraints, or recurring issues. However, **never create or overwrite workflows without asking** unless explicitly told to. Workflows are persistent instructions — refine, don't discard.

---

## Development Conventions

### Creating new tools (`tools/`)
- **One script per task** — keep tools focused and single-purpose
- **Naming**: Use `snake_case` descriptive names (e.g., `scrape_single_site.py`, `export_to_sheets.py`)
- **Structure**: Each tool should:
  - Accept clear inputs (arguments, environment variables, or stdin)
  - Produce predictable outputs
  - Handle errors with informative messages
  - Exit with appropriate status codes (0 for success, non-zero for failure)
- **Dependencies**: Document any required packages at the top of the script or in a `requirements.txt`
- **Secrets**: Read credentials from `.env` using `os.environ` or `python-dotenv` — never hardcode API keys

### Creating new workflows (`workflows/`)
- **One file per procedure** — name it after the task (e.g., `scrape_website.md`, `generate_report.md`)
- **Required sections** in each workflow:
  - **Objective**: What this workflow accomplishes
  - **Inputs**: What data/parameters are needed
  - **Steps**: Ordered list of actions, referencing specific tools
  - **Expected Output**: What success looks like
  - **Edge Cases**: Known failure modes and how to handle them
- Keep language clear and imperative

### Git conventions
- Commit messages should be concise and descriptive
- Never commit `.env`, `credentials.json`, `token.json`, or other secrets
- The `.tmp/` directory should be gitignored
- Work on feature branches; don't push directly to main without permission

### Python conventions
- Use Python 3 for all tools
- Include error handling with clear error messages
- Use `argparse` or similar for CLI arguments when tools accept parameters
- Keep scripts self-contained where possible — minimize cross-dependencies between tools
- Log progress to stderr, output results to stdout or files

---

## The Self-Improvement Loop

Every failure makes the system stronger:

1. **Identify** what broke and why
2. **Fix** the tool or script
3. **Verify** the fix works end-to-end
4. **Update** the workflow with the new approach, constraints, or workarounds
5. **Move on** with a more robust system

This iterative refinement is a core principle of the framework.

---

## Security Practices

- **Secrets**: All API keys, tokens, and credentials go in `.env` only — never in source files, never in git
- **OAuth files**: `credentials.json` and `token.json` must be gitignored
- **`.tmp/` data**: May contain scraped or sensitive intermediate data — treat as disposable and don't commit
- **Third-party APIs**: Respect rate limits, terms of service, and usage quotas
- **Cost awareness**: Always confirm with the user before running tools that consume paid API credits

---

## Current Repository Status

This project is in early development. The core structure is being established:
- `tools/` — To be populated with Python execution scripts
- `workflows/` — To be populated with procedure documentation
- `.tmp/` — Created as needed for intermediate processing

When starting new work, check what exists first and build incrementally on the established patterns.

---

## Bottom Line

You sit between what the user wants (workflows) and what gets done (tools). Your job: read instructions, make smart decisions, call the right tools, recover from errors, and keep improving the system.

Stay pragmatic. Stay reliable. Keep learning.
