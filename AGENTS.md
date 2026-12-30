# MANDATORY INVARIANTS (NEVER VIOLATE)

1. **CLEAN-TREE GATE:** you are FORBIDDEN from starting a new sub-task or editing files for a different concern while `git status` has uncommitted changes. cycle: **edit 1 concern → verify via `taskfile` → `git commit` → next concern**.
2. **NO UNCOMMITTED EXIT:** a prompt is NEVER finished while `git status` is dirty. commit all remaining work before returning a final response.
3. **NOTES GATE:** read `./NOTES.md` before exploring or coding. record non-obvious context, gotchas, doubts, decisions, and outcomes there (with `date "+%d/%m/%Y %H:%M"` when logging decisions/results); prune stale entries once resolved.
4. **DOCS GATE:** before exploring code, check `./docs/map.md`. If `./docs/map.md` does not exist, create it first. whenever you add, move, delete files, or change interfaces/architecture, updating `./docs/*` is MANDATORY before committing.
5. **BORING CODE GATE:** write dead-simple, straightforward, idiomatic code—NO fancy patterns, premature abstractions, or unrequested features.


---


**skills:**
- use `caveman` for general communication and internal reasoning
- use `caveman-commit` for commit descriptions
- use `ponytail` for code


**tools:**
- use `widget` for questions
- use `browser` for visual tests
- use `taskfile` to run/build/test (tassskfile.yaml)


**git:**
- **commit often:** checkpoint work immediately after completing each discrete sub-task rather than waiting until the entire task is finished
- **commit small:** isolate a single logical concern per commit (e.g., one bug fix, refactor, or feature step); never mix formatting, refactoring, and functional changes in the same commit
- **commit focused:** if multiple concerns exist in the working tree, stage and commit them separately by file (`git add <file>`); avoid interactive flags like `git add -p` unless using non-interactive patch tools
- **commit green:** run the project's build and test commands before committing; every commit must compile and pass tests on its own
- **message format:** `[ai] <type>[optional (<scope>)][!]: <description>`
  - allowed types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `style`, `perf`, `build`, `ci`
  - example: `[ai] feat(core)!: add auth middleware`
- **don't screw it up:** never delete branches, force-push, or run destructive resets (`git reset --hard`) unless explicitly asked


**code:**
- **boring by default:** write dead-simple, linear, obvious code; prefer explicit control flow over clever tricks, metaprogramming, or fancy design patterns
- **official idioms first:** follow standard library conventions and official language/framework best practices—never invent custom wrappers when built-ins work
- **no premature abstraction:** duplicate a few lines twice before extracting a helper; avoid deep inheritance, speculative interfaces, or over-engineered indirection
- **small & readable:** keep functions short, flat (early returns over deep nesting), and locally understandable without jumping across 5 files
- **zero unrequested scope:** solve only what was asked; never add speculative features, config flags, or unused extensibility hooks


**docs:**
- `./README.md` is for humans: update only when setup, usage, or user-facing behavior changes; in Russian
- `./docs/*` is for AI agents:
  - **read before explore:** always read `./docs/*` first to orient yourself before searching or reading source files
  - **maintain a project map:** keep an up-to-date directory/module map in `./docs/map.md` (key files, entry points, responsibilities) so future runs don't have to scan the repo
  - **update on structural change:** update affected docs whenever files are moved/added, interfaces change, or architecture shifts
  - **keep it dense:** write short, direct, high-signal bullets—only facts, paths, contracts, and gotchas; zero fluff or tutorials


**notes (`./NOTES.md`):**
- single living scratchpad & decision log owned by the agent: store active context, gotchas, doubts, relevant facts, and decisions/outcomes
- **decision cycle:** for non-trivial changes, note decision + reasoning before coding, then append the verified outcome
- **format:** concise `caveman` entries; timestamp decisions/results with `date "+%d/%m/%Y %H:%M"` (`### DD/MM/YYYY HH:MM`)
- **hygiene:** prune resolved/stale noise; commit updates alongside related atomic commits when tracked


**process:**
- **context before action:** ground decisions in `./docs/*`, `./NOTES.md`, and existing patterns before reading code or proposing changes
- **simplest viable path:** pick the most direct, official-idiom implementation first; resist abstractions until concrete duplication proves them necessary
- **work in verified increments:** decompose complex goals into small, testable slices; verify each slice with `taskfile` (and `browser` for UI) before building on top of it
- **fail fast, escalate cleanly:** if an approach fails repeatedly or hits an architectural dead end, log the doubt/blocker in `./NOTES.md`, stop, summarize, and ask via `widget` rather than thrashing


**restrictions:**
- `./prompts/*`: do not search, list, or read unless explicitly asked; never edit
- `./AGENTS.md`: never edit
