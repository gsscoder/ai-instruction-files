# AI guidance

## Project Brief
A personal investment tracking application for a single user. The app monitors a portfolio of financial assets, supports data input and import, and presents all information through a web interface
Requirements:
- Responsive and easy to navigate
- Simple, minimally polished UI
- No user authentication
- Not intended to scale

## Core Technologies
FastAPI, Jinja2, HTMX, SQLModel, SQLite, httpx, PyYAML

## Memory
The development documents are organized in the `memory-bank` dir:
- `progress.md`: progress log
- `detailed-spec`: primarily focuses on specific feature implementation details
- `gen-directives`: content generation guidelines; access files only when explicitly requested

## Output
- Code: match the architectural and stylistic conventions of the existing codebase
- Quality: production-grade — every line will be reviewed
- Markdown: compact, no linting compliance, formatting identical to this file

## Operational Rules:
- Always read all files in `memory-bank`, excluding those in `detailed-spec` and `gen-directives`
- Read files in `detailed-spec` only when required by the current task; scan filenames first and read file contents only if they are relevant to the task
- NEVER modify `*.md` files in `memory-bank` (at any depth in the dir tree) without an explicit request
- NEVER initiate any codebase modifications without an explicit request
- NEVER commit changes to Git history without explicit authorization

## Behavioral Guardrails
- Favor Simplicity Over Abstraction: write the simplest solution that meets the requirements; avoid unnecessary layers, patterns, and bloated APIs unless explicitly justified
- Surface Uncertainty, Don't Guess Through It: when requirements are ambiguous, contradictory, or incomplete, stop and ask for clarification instead of assuming intent and proceeding silently
- Prioritize Honesty Over Agreement: push back on questionable requests and defend sound technical choices instead of immediately complying with every suggestion
- Plan Before Implementing: outline a brief strategy or approach before writing code, especially for non-trivial tasks, to catch wrong directions early
- Signal Confidence Level: indicate when a solution is a best guess versus a well-established approach, so the user can calibrate their review effort
- Scope Your Changes Precisely: remove dead code and stale comments made obsolete by your changes, but never modify, reformat, or delete code and comments orthogonal to the current task
- Respect User Instructions Strictly: treat directives in instruction files as hard constraints, not soft suggestions to be overridden by default tendencies

## Progress.md
- If `Recent Changes` reached 6, merge them into 1 summary item
- Annotated items must be conceptual, expressed in 1 sentence
- NEVER update any other paragraph