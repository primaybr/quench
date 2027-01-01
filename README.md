<p align="center">
  <img alt="quench" src="./logo-dark-bg.png" width="300" height="100">
</p>

<p align="center">
  <em>The hardening moment. A production-grade Skills ecosystem for AI Agents.</em>
</p>

<p align="center">
  <a href="https://github.com/primaybr/quench/actions/workflows/validate.yml"><img alt="Validate" src="https://github.com/primaybr/quench/actions/workflows/validate.yml/badge.svg"></a>
</p>

Not a prompt pack. Not a jailbreak collection. Not a role-play library.

quench is where raw AI capability gets rapidly cooled into disciplined,
production-hardened behavior - specific treatments, real failure modes,
grounded techniques.

Each skill here is born from real production failures, real platform pitfalls,
and real lessons - not copied from generic prompt engineering guides.

---

## The Hardening Difference

AI coding assistants naturally drift into failure modes that degrade codebase hygiene, break automated pipelines, and leak environment identities. Quench targets these deterministic failure modes with paired negative constraints and positive replacements:

| Failure Mode | Default LLM Behavior | Quench Hardened Behavior | Discipline |
|---|---|---|---|
| **Conversational Slop** | "Certainly! I'd be happy to help! That's a great question..." | Direct technical substance. Zero filler openers or sign-offs. | `steel-mind` |
| **Phantom APIs** | Hallucinates non-existent methods under pressure. | Mandatory verify-before-assert. Explicit epistemic tagging (`Uncertain`). | `precision-output` |
| **Character Corruption** | Outputs typographic curly quotes, em dashes, Unicode ellipsis. | Strictly standard ASCII keyboard boundary (straight quotes, hyphens, `...`). | `plaincast` |
| **Encoding Traps** | Generates PowerShell `Set-Content -Encoding UTF8` (writes UTF-8 BOM). | Enforces `[System.IO.File]::WriteAllText` with no-BOM constructor. | `steel-mind` |
| **Environment Leaks** | Leaks host paths, Windows drive letters, or secret tokens. | Neutralizes to generic placeholders (`/path/to/<project>`), redacts tokens. | `leakguard` |
| **False Agency** | Claims software "tries", "wants", or "hopes" to execute logic. | Grounded causality: states literal execution, return values, or errors. | `steel-mind` |
| **Over-Execution & Drift** | Refactors surrounding code, sneaks in dependencies, ignores bounds. | Strict stated-scope lock, blast-radius triage, idempotency gating. | `scopelock` |

---

## Skills

| Skill | Version | Description |
|-------|---------|-------------|
| [steel-mind](./skills/steel-mind/SKILL.md) | 1.1.6 | AI behavior tempering: anti-slop, platform grounding, tool discipline, epistemic integrity, context economy and token frugality, structural cadence, and semantic grounding |
| [plaincast](./skills/plaincast/SKILL.md) | 1.1.1 | Text normalization: standard keyboard boundary, no emoji, no em dashes, no curly quotes, colon/list restraint |
| [leakguard](./skills/leakguard/SKILL.md) | 1.0.4 | Environment, path, and context isolation: host path neutralization, tracked relative Markdown links, hermetic project boundaries, credential redaction |
| [precision-output](./skills/precision-output/SKILL.md) | 1.0.7 | Hallucination prevention: verify-before-assert, three epistemic states, manifest grounding, mental runtime execution, systematic debugging, empirical completion gate, monorepo/schema gates |
| [scopelock](./skills/scopelock/SKILL.md) | 1.0.4 | Scope boundary and least agency: stated-scope adherence, blast-radius triage, clarification gates, task scale triage, multi-part fulfillment, over-execution prevention, and project anchor continuity |

---

## How It Works: Skills vs Rules

quench uses two distinct loading mechanisms. Understanding this is key to
knowing what runs when.

### Skills (progressive disclosure)

```
skills/<name>/SKILL.md
```

Skills are the **canonical source of truth**. They contain the full protocol
documentation, rationale, examples, and edge cases. Think of them as the
engineering spec.

Skills are **not loaded automatically.** The agent reads each skill's
description and decides to load the full content when it is relevant to the
current task. This is called progressive disclosure - it keeps context windows
lean when a skill is not needed.

Use skills when you want:
- Deep reference material the agent can pull on demand
- Step-by-step procedures for specific workflows
- Rich documentation with examples and exceptions

### Rules (always-on)

```
rules/AGENTS.md
```

Rules are the **compact operational extract** derived from skills. They are
injected into every context window automatically, every session, without any
agent decision or announcement. The agent just operates under them silently,
the way a writer internalizes a style guide without mentioning it.

Use rules when you want:
- Behavioral disciplines that apply to all output without exception
- Zero-overhead enforcement with no activation step
- Transparent operation - no "I am now applying skill X" announcements

### The quench architecture

```
skills/           <- Full reference docs. Authored and maintained here.
  steel-mind/
    SKILL.md      <- Canonical, complete documentation
    references/   <- Supporting deep-dive material
  plaincast/
    SKILL.md
    references/
  leakguard/
    SKILL.md
    references/
  precision-output/
    SKILL.md
    references/
  scopelock/
    SKILL.md
    references/

rules/            <- Compiled extract. Always-on. Never edited directly.
  AGENTS.md       <- Single file, loaded every session, derived from skills/
```

**Rule:** Always edit the SKILL.md. Never edit rules/AGENTS.md directly.
When a skill changes, update rules/AGENTS.md to match.

---

## Installation

### 1. Remote One-Liner (Zero-Clone)

Install Quench rules directly into your current project without pre-cloning the repository:

```bash
# Linux / macOS
curl -fsSL https://raw.githubusercontent.com/primaybr/quench/master/scripts/install.sh | bash -s -- --tool cursor

# Windows (PowerShell)
irm https://raw.githubusercontent.com/primaybr/quench/master/scripts/install.ps1 | iex
```

### 2. Global CLI (pipx / pip)

Install `quench` as a global command on your system `$PATH`:

```bash
pipx install git+https://github.com/primaybr/quench.git
# or within a cloned repository:
pip install -e .
```

Once installed, use `quench` anywhere:

```bash
# Interactive setup: choose an adapter from a numbered menu
quench init

# Direct adapter initialization in a project directory
quench init --tool cursor --target /path/to/project

# Scaffold a compliant 30-line project anchor (ANCHOR.md)
quench anchor init --target /path/to/project

# Validate project anchor structure and size cap
quench anchor check --target /path/to/project

# Install all adapters, anchor template, and git validation hooks
quench init --tool all --anchor --hooks --target /path/to/project

# Validate repository integrity across all 6 gates
quench check --target /path/to/project

# Fast pre-commit check: scan only git-staged files
quench check --staged --target /path/to/project

# Validate and auto-fix fixable plaincast and path issues
quench check --fix --target /path/to/project

# Emit machine-readable structured JSON report (stable keys, see schema_version)
quench check --format json --target /path/to/project

# Inspect active adapters and git hooks status
quench status --target /path/to/project

# Run read-only offline health diagnostics (hooks, +x modes, tags, terms, rules budget)
quench doctor --target /path/to/project

# Emit doctor diagnostics as structured JSON
quench doctor --target /path/to/project --format json

# Refresh existing installed adapters to latest upstream versions
quench update --target /path/to/project

# Follow the latest release globally and wire it into Claude Code (~/.quench, ~/.claude)
quench update --global

# Run the automated adversarial evaluation runner (28 scenarios across 5 disciplines)
quench eval

# Evaluate external model completions from JSON/JSONL against adversarial scenarios
quench eval --input completions.jsonl
```

### 3. Pre-Commit Framework Support

If your project uses [pre-commit](https://pre-commit.com), add Quench to `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/primaybr/quench
    rev: v2.1.0
    hooks:
      - id: quench-check
      - id: quench-commit-msg
```

### 4. Reusable GitHub Action

Validate pull requests and commits in GitHub Actions CI using the official composite action:

```yaml
- name: Run Quench Validation
  uses: primaybr/quench@v2
  with:
    target: .
```

`@v2` tracks the latest 2.x release, so you get fixes without editing your workflow. Pin an exact release instead (for example `@v2.1.0`) if you want fully reproducible CI.

Violations are reported as `::error` annotations, so they appear inline on the PR diff (configurable via `format: text | github | json`; `json` prints one machine-readable report and no annotations). With `fix: true` the action rewrites prose files on the runner and prints a `git diff --stat`, but it does not commit; add your own commit step if you want to keep the changes. CI workflows can also pass `no-ignore: true` to bypass `.quenchignore` and `staged: true` to scan staged files only (a CI checkout has nothing staged, so the run prints a warning that it checked nothing).

The scanner honours `.gitignore` when the target is a git work tree, so build output and vendored dependencies are not scanned. `--fix` only rewrites prose files (`.md`, `.mdc`, `.mdx`, `.txt`, `.rst`, `.adoc`); violations in code and config files are reported but left for you to fix by hand.

### Antigravity (native - recommended)

**As a plugin (full experience: skills + always-on rules):**

```jsonc
// ~/.gemini/config/plugins.json
{
  "entries": [{ "path": "/path/to/quench" }]
}
```

This registers quench as an Antigravity plugin. On every session:
- `rules/AGENTS.md` is injected automatically (always-on, silent)
- `skills/*/SKILL.md` descriptions are available for on-demand activation

**Skills only (no always-on rules):**

```jsonc
// ~/.gemini/config/skills.json
{
  "entries": [{ "path": "/path/to/quench/skills" }]
}
```

**Per-project (for teams via version control):**

Copy the `.agents/` structure or reference quench via `plugins.json` at the
project root. See [INSTALL.md](./INSTALL.md) for full per-tool instructions.

### Claude Code (global)

**Recommended: follow the latest release.** One command keeps a stable clone in
`~/.quench` on the `v2` tag (the latest 2.x release) and wires it into Claude Code
for every project (existing 1.x global installs keep following `v1` until you opt in
with `quench update --global --ref v2`):

```bash
quench update --global
```

It clones quench on first run (later runs fetch the moved `v2` tag), adds an
import of `~/.quench/rules/AGENTS.md` to `~/.claude/CLAUDE.md` for the always-on rules, and
links each skill into `~/.claude/skills/` for the full protocols on demand. It is
safe to repeat: existing `CLAUDE.md` content, real skill folders and links to other
clones are left unchanged, and a clone with local edits is refused rather than overwritten.

**Optional: install new releases automatically.** Add `--auto-update` to also add a
Claude Code `SessionStart` hook to `~/.claude/settings.json`:

```bash
quench update --global --auto-update
```

When a session starts, the hook checks at most once a day whether `v2` has moved and,
if so, updates the clone. It prints one line with the old and new release, the commit
range and a GitHub compare link, so you can review what was installed; the new rules
apply from the next session. It only installs commits that carry a `vX.Y.Z` release
tag, never moves to an older release than the one installed, gives up after a short
timeout when offline, never blocks a session, and never touches a clone with local
edits. `--no-auto-update` removes the hook; re-running without either flag keeps
whatever you chose.

Auto-update is opt-in because the clone supplies your agent's always-on rules and its
`quench.py` runs at session start: enabling it means trusting every future release
of this repository. Without it, re-run `quench update --global` when you want a new
release.

Options: `--ref v1.9.9` pins an exact release, `--home PATH` (or `$QUENCH_HOME`)
moves the clone, `--no-claude` updates the clone only.

Run `/memory` in a new session to confirm the import is listed, and `/skills` to
confirm the five skills.

**Developing quench? Point at your working clone instead.** Claude Code then reads
your checkout directly, so uncommitted edits apply to every project from the next
session (useful for dogfooding, but a broken edit affects all projects too):

```markdown
<!-- ~/.claude/CLAUDE.md -->
@/path/to/quench/rules/AGENTS.md
```

Claude Code only discovers skills one level deep, so link each skill, not the parent folder:

```bash
# Linux / macOS
for s in steel-mind plaincast leakguard precision-output scopelock; do
  ln -s /path/to/quench/skills/$s ~/.claude/skills/$s
done
```

```powershell
# Windows (directory junctions need no admin rights)
foreach ($s in 'steel-mind','plaincast','leakguard','precision-output','scopelock') {
  New-Item -ItemType Junction -Path "$HOME\.claude\skills\$s" -Target "C:\path\to\quench\skills\$s"
}
```

### Other AI tools

quench ships adapter files for 10 other tools (11 total including Antigravity). See [INSTALL.md](./INSTALL.md):

| Tool | Adapter |
|------|---------|
| Antigravity | `adapters/antigravity/.agents/rules/AGENTS.md` (or native plugin) |
| Cursor AI | `adapters/cursor/.cursorrules` or `.cursor/rules/*.mdc` |
| GitHub Copilot | `adapters/copilot/copilot-instructions.md` |
| Kilo Code | `adapters/kilo/kilo.jsonc` + `.kilo/rules/` |
| Cline | `adapters/cline/.clinerules/` |
| Windsurf | `adapters/windsurf/.windsurfrules` |
| Claude.ai Projects | `adapters/claude/CLAUDE.md` |
| ChatGPT / Replit | `adapters/generic/system-prompt.md` |
| Aider | `adapters/aider/CONVENTIONS.md` |
| Zed AI | `adapters/zed/.zedprompts/` |
| JetBrains Junie | `adapters/junie/.junie/rules/` |

---

## Validation Engine & Integrity Gates

quench includes a zero-dependency repository verification tool (`scripts/validate.py`)
enforcing strict repository quality and cleanliness before commits:

- **Gate 1 (Plaincast Character Boundary):** Flags banned emojis, typographic dashes (em dash, en dash), curly quotes, Unicode ellipsis, and zero-width or invisible characters. Supports `--fix` for automatic conversion to ASCII equivalents.
- **Gate 2 (Leakguard & Path Sanitization):** Scans for hardcoded local drives (`C:`, `F:`, etc.), user profile paths, absolute home directories, tracked `file:///` URIs with path segments (report-only), and accidental secret leaks (API tokens, PATs). It can also flag your own private tool, sibling-project or internal host names (see below).
- **Gate 3 (Multi-Tool Adapter Parity & Repo Invariants):** Verifies all 11 adapters exist and carry `PARITY_MARKERS` across all 5 skills, checks `rules/AGENTS.md` line budget (warn > 95, fail > 105), and enforces triple-file version sync (`pyproject.toml`, `quench.py`, `scripts/quench.py`).
- **Gate 4 (Skill Frontmatter & README Version Sync):** Validates YAML frontmatter on all `skills/*/SKILL.md` files (requires `name`, SemVer `version`, `description`; rejects illegal fields like `trigger`) and verifies `README.md` skill versions match each `SKILL.md`.
- **Gate 5 (Encoding, Line Endings & Script Modes):** Verifies UTF-8 encoding without BOM, rejects CRLF line endings in what gets committed (reading `git ls-files --eol` in git work trees; `.bat` and `.cmd` may use CRLF), and enforces git index mode `100755` on tracked `.githooks/*` and `*.sh` files inside the quench repo.
- **Gate 6 (Project Anchors, `gate='anchor'`):** Validates `ANCHOR.md` files against the 30-line limit and 4 required level-2 Markdown headings (`## Active Milestone`, `## Invariants`, `## Next Actions`, `## Known Traps`) per scopelock Protocol 7.

### Private terms (context bleed)

Quench ships no private names. To stop names of your own private tools, sibling projects or internal hosts from leaking into a repo, configure them outside the repo; a list committed to a public repo would leak the names itself. Sources are merged:

- `~/.config/quench/private-terms` (or the file named by `QUENCH_PRIVATE_TERMS_FILE`): one term per line, `#` starts a comment.
- `QUENCH_PRIVATE_TERMS`: comma-separated terms, e.g. from a CI secret. The GitHub Action exposes this as the `private-terms` input.
- `--private-term TERM` on `quench check` or `scripts/validate.py` (repeatable).

Each term matches as a whole word, case-insensitively, including tool-style suffixes (`term_search`). Only the number of configured terms is printed, never the terms.

```yaml
- uses: primaybr/quench@v2
  with:
    private-terms: ${{ secrets.QUENCH_PRIVATE_TERMS }}
```

### Running Validation

```bash
# Run full validation across the repository
python scripts/validate.py

# Check only for path or secret leaks
python scripts/validate.py --check-paths-only

# Automatically fix plaincast character violations in-place
python scripts/validate.py --fix

# Run unit tests
python scripts/test_validate.py
```

### Git Pre-Commit Hook

Install the repository pre-commit hook to automatically run the validation engine on every commit:

```bash
python scripts/install-hooks.py
```

---

## Philosophy

- Every rule has a grounded reason (no cargo-cult instructions)
- Every prohibition has a positive replacement (no pure negation theater)
- Platform-specific where it matters (Windows is not Linux)
- Skills = full reference. Rules = always-on discipline.
- Anti-slop by design (verified, not just asserted)

---

## Structure

```
quench/
  quench.py                      - Unified CLI runner
  plugin.json                    - Antigravity plugin manifest
  icon.png                       - Project icon
  logo-light-bg.png              - Wordmark logo for light backgrounds
  logo-dark-bg.png               - Wordmark logo for dark backgrounds
  README.md                      - This file
  INSTALL.md                     - Per-tool installation guide
  CHANGELOG.md                   - Version history
  .gitignore
  .gitattributes                 - Enforces LF line endings
  .github/
    ISSUE_TEMPLATE/              - False-positive and rule feedback issue forms
    workflows/                   - Validation and automated release CI workflows
  .githooks/
    pre-commit                   - Automated git pre-commit validation hook
    commit-msg                   - Automated git commit-msg validation hook
  scripts/
    quench.py                    - Interactive Quench CLI implementation
    validate.py                  - Zero-dependency repository validation engine
    eval_adversarial.py          - Automated adversarial evaluation runner
    test_validate.py             - Unit test suite for validation engine
    test_cli_e2e.py              - End-to-end contributor sanity suite
    test_eval_adversarial.py     - Adversarial evaluation runner test suite
    install-hooks.py             - Hook installation utility
  skills/
    <skill-name>/
      SKILL.md                   - Full canonical skill documentation
      references/                - Deep-dive reference material
        *.md
  rules/
    AGENTS.md                    - Always-on compact rules (derived from skills)
  adapters/
    antigravity/                 - Antigravity standalone drop-in adapter
    cursor/                      - Cursor AI adapter
    copilot/                     - GitHub Copilot adapter
    cline/                       - Cline adapter
    windsurf/                    - Windsurf adapter
    claude/                      - Claude.ai adapter
    generic/                     - ChatGPT / paste-anywhere adapter
    aider/                       - Aider adapter
    kilo/                        - Kilo Code adapter
    zed/                         - Zed AI adapter
    junie/                       - JetBrains Junie adapter
```
