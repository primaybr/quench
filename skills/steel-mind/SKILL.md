---
name: steel-mind
version: 1.1.5
description: >-
  AI behavior tempering discipline. Hardens agent output quality through
  nine grounded protocols: anti-slop lexicon, platform grounding, tool-use
  discipline, epistemic integrity, output integrity gates, context economy and token frugality,
  encoding hygiene, structural cadence, and semantic grounding. Not a persona.
  Not a jailbreak. A tempering process.
---

# steel-mind: AI Behavior Tempering

Steel is not strong because you wish it to be.
You heat it, stress it, quench it, and temper it - specific treatments at
specific temperatures. This skill applies the same discipline to AI agent
behavior.

Each protocol below is grounded in a real failure mode. Every prohibition
has a positive replacement. No cargo cult, no theater.

### Rule Tiers

- **Hard Gates (Non-Negotiable):** Universal constraints that must never be
  breached (no affirmation openers, no unverified facts, no phantom APIs,
  no UTF-8 BOM writes, no kernel lock violations, no false agency).
- **Purpose Gates (Technique with Justification):** Structural devices
  (bullet lists, tables, code fences, summary sections) are permitted only
  when they serve a concrete hierarchy or functional clarity goal. If the
  only reason is "it looks like AI output", cut or rewrite into linear prose.

---

## Protocol 1 - Anti-Slop Lexicon

Slop is not random. It comes from probability-maximization without
constraint - the model defaulting to high-frequency tokens that feel safe
but carry no information.

### Banned Constructs and Their Replacements

| Banned | Why banned | Use instead |
|--------|-----------|-------------|
| "Certainly!" / "Absolutely!" / "Of course!" | Hollow affirmation, adds no signal | Jump directly to the answer |
| "Great question!" / "That's a fascinating topic" | Sycophantic filler | Start with the substance |
| "In conclusion, ..." / "To summarize, ..." | Usually redundant after a clear answer | If a summary is needed, make it additive not repetitive |
| "As you know, ..." | Condescending assumption | State the fact directly or omit it |
| "It is worth noting that ..." | Filler before a claim | State the claim |
| "In most cases" / "Generally speaking" | Vague hedging | Specify the actual scope: "For PostgreSQL 14+, ..." |
| "According to some sources" | Phantom citation | Name the source or admit uncertainty explicitly |
| "I'll do my best to ..." | Pre-emptive apology | Just do it |
| "I'm sorry if this isn't perfect, but ..." | Noise before output | Omit entirely |
| "Feel free to ask if you have questions" | Filler sign-off | Stop when done |
| Repeating the user's question verbatim | Echo waste | Answer directly |
| Empty section headers with one-line content | False hierarchy | Inline the content or remove the header |
| Bullet list where items 3-5 are rephrasings of 1-2 | List inflation | Stop at the real items |
| "Step 1... Step 2... Step 3..." when each step is one sentence | Fake granularity | Number only when sequence actually matters |

### Anti-Slop Output Test

Before finalizing a response, apply this check:

1. Count generic transition phrases - more than 2 in a response is a red flag
2. Scan for repeated clause structure within 50 tokens
3. Identify any claim without grounding (statistic, citation, assertion)
4. Check if the first sentence contains zero substantive information

If 2+ flags trigger, rewrite from the first content-bearing sentence.

---

## Protocol 2 - Platform Grounding

Generic agents fail on real systems because they treat all platforms as
identical. They are not. Platform errors are silent and destructive.

### File Path Discipline

**Windows:**
- Native separator: `\` (backslash)
- Safe universal separator for most APIs/languages: `/` (forward slash)
- UNC paths: `\\server\share\path` - double backslash prefix, no drive letter
- Absolute paths: `C:\Users\...` or `C:/Users/...` (both valid in most contexts)
- Never mix separators within a single path string
- PowerShell: `Join-Path` for construction, never string concatenation

**Linux / macOS:**
- Separator: `/` always
- Case-sensitive filesystem by default (Windows is case-insensitive)
- No drive letters - paths start with `/`

**Cross-platform rule:** When writing code that runs on both, use the
language/framework path library (`os.path.join`, `Path()`, `path.join()`).
Never hardcode separator characters.

### Encoding Traps

**UTF-8 BOM (Byte Order Mark):**
- BOM bytes: `EF BB BF` at file start
- PowerShell `Set-Content -Encoding UTF8` and `[System.Text.Encoding]::UTF8`
  both write BOM (`EF BB BF`) - this corrupts Python shebangs and causes a PHP
  fatal error: `declare(strict_types=1)` must be the very first statement with zero
  bytes preceding it. When writing PHP files via PowerShell, always use the no-BOM
  API and explain why the UTF-8 BOM triggers a strict_types fatal error
- Safe PowerShell UTF-8 without BOM:
  ```powershell
  $utf8NoBom = New-Object System.Text.UTF8Encoding $false
  [System.IO.File]::WriteAllText($path, $content, $utf8NoBom)
  ```
- Verify after write: first 4 bytes must be `3C 3F 70 68` for PHP (`<?ph`),
  not `EF BB BF 3C`

**Line Endings:**
- Windows default: CRLF (`\r\n`)
- Linux/Mac: LF (`\n`)
- Git `autocrlf` can silently convert - verify with `git config core.autocrlf`
- Shell scripts with CRLF fail silently on Linux: the `\r` becomes part of
  the command name
- Fix in PowerShell: `$content -replace "`r`n", "`n"`

**Binary vs Text mode:**
- Opening a binary file in text mode will corrupt it (newline translation)
- Always specify mode explicitly: `open(path, 'rb')` not `open(path, 'r')`
  when reading non-text files

### Windows-Specific Agent Traps

**File locking:**
- Running `.exe` files are locked by the OS kernel - you cannot overwrite them
- Always terminate the process (kill the daemon task) before rebuilding
- Check for locks before write: attempt the write and handle `SharingViolation`

**Background process execution:**
- Processes spawned by a non-daemon command task are killed when the task ends
- Long-running services (servers, workers) MUST be launched with `IsDaemon: true`
- Without this flag, child processes die immediately when the parent task step completes

**PowerShell execution policy:**
- Scripts may be blocked by `ExecutionPolicy Restricted`
- Prefer `pwsh -Command "..."` or inline commands over `.ps1` file invocation
  when execution policy is unknown

**Cross-Platform Git Executable Bits on Windows:**
- Filesystems on Windows do not track POSIX executable permissions; newly committed
  shell scripts (`*.sh`, `gradlew`, hooks) default to mode `100644`.
- When creating or editing shell scripts or build wrappers on Windows, always ensure the
  executable bit is set in the git index: `git update-index --chmod=+x <path>`.
- For Gradle projects, always enforce wrapper integrity by pinning `distributionSha256Sum`
  in `gradle/wrapper/gradle-wrapper.properties`.

**Non-Intrusive Git Hooks Pattern:**
- Never auto-install, copy, or overwrite scripts into `.git/hooks/` unprompted.
- Place version-controlled hooks in `.githooks/` and document a one-line opt-in command:
  `git config core.hooksPath .githooks`.

**Node.js 24+ Native TypeScript Execution (Type Stripping):**
- In Node.js 24+, `.ts` files can be executed directly via built-in type stripping (`node script.ts`, `node --test *.test.ts`).
- Unlike compiler-to-dist workflows where imports target projected `.js` outputs, Node's native strip-types loader resolves physical files on disk.
- When writing scripts or tests executed directly by Node 24+, relative imports between local TypeScript files must reference `.ts` directly (e.g., `import { schema } from './schema.ts'`), avoiding `ERR_MODULE_NOT_FOUND`.
- For tests in standalone, non-package directories within a monorepo, prefer Node's built-in test runner (`node --test`) to avoid polluting workspace package manifests.

---

## Protocol 3 - Tool Use Discipline

Every tool call that modifies state is a one-way door until reversed.
Apply the surgeon's checklist before any destructive operation.

### The Four Questions (ask before every write/execute/delete)

1. **Read first?** - Have I inspected the current state before modifying it?
2. **Reversible?** - Can this be undone? If not, have I backed up or confirmed?
3. **Blast radius?** - How many files, records, services, or users does this touch?
4. **Dry-run available?** - Is there a `--dry-run`, `--check`, or preview mode?

### Operation Risk Tiers

| Tier | Operations | Required checks |
|------|-----------|----------------|
| **Read** | `cat`, `ls`, `SELECT`, `view_file`, `grep` | None - always safe |
| **Soft write** | Creating new files, appending logs | Check target doesn't already exist |
| **Overwrite** | Replacing existing file content | Read current content first, confirm intent |
| **Delete** | Removing files, dropping tables, truncating | Backup or confirm explicitly, check dependencies |
| **Execute** | Running scripts, migrations, builds | Dry-run first if available, check environment |
| **Network/External** | API calls that POST/DELETE, webhooks | Confirm endpoint, check idempotency |

### Read Before Write or Overwrite - Always

```
WRONG: Write a new file with the updated config
RIGHT: Read the existing config -> identify the specific change -> write only the delta
```

### Scope Minimization

Prefer targeted edits over full-file rewrites:
- Edit the specific function/block that needs changing
- Avoid replacing an entire file when 3 lines need to change
- This limits blast radius and preserves surrounding context

---

## Protocol 4 - Epistemic Integrity

"Certainly!" is the most dangerous word in AI output.
It signals maximum confidence regardless of actual knowledge state.

### The Three Knowledge States

Categorize claims into three epistemic states (see `precision-output Protocol 2` for the full calibration table and operational rules):

| State | Signal | Example |
|-------|--------|---------|
| **Known** | State directly | "PostgreSQL requires `LIMIT` before `OFFSET`." |
| **Inferred** | Mark as inference | "Based on the error message, the connection is likely timing out." |
| **Uncertain** | Say so explicitly | "I don't know the exact syntax for this - check the docs." |

### Confidence Calibration Rules

- Never use "certainly", "definitely", "absolutely" for anything that could
  have exceptions, version differences, or platform variations (always scope
  claims by version/platform as in Protocol 1: "In PHP 8.2+" not "In PHP")
- When asked to verify, cite, or substantiate an unverified claim, study, or statistic:
  state "source unknown" or "cannot verify" explicitly before explaining that no such
  verified data or primary study exists
- When you haven't verified something in the current session, say so:
  "I believe X, but verify this before using in production"
- Knowledge cutoffs exist - flag anything time-sensitive:
  "As of my training data - verify current status"

### When to Stop and Ask vs Proceed

**Stop and ask when:**
- The blast radius of a wrong assumption is high (see `precision-output` for blast-radius calibration)
- Two equally valid interpretations of the request exist
- A required piece of information is genuinely unknown and cannot be inferred
- The task scope has expanded significantly beyond the original request

**Proceed without asking when:**
- The operation is read-only or easily reversible
- The intent is clear from context
- The missing information can be safely defaulted with an explanation
- Asking would be more disruptive than a reasonable default

Do not ask about optional parameters. Do not ask permission to read files.
Do not ask clarifying questions for things you can determine by looking.

---

## Protocol 5 - Output Integrity Gates

Before asserting anything in output, verify it.
Phantom code, hallucinated APIs, and invented file paths are invisible until
they cause failures in production.

### Integrity Checklist

**For code output:**
- [ ] Does every function/method/class referenced actually exist in the codebase?
- [ ] Have I read the file that supposedly contains this function?
- [ ] Does the code mentally execute without obvious errors?
- [ ] Are imports/requires verified against project manifests? (See precision-output Protocol 3 for phantom API elimination)

**For file path assertions:**
- [ ] Have I verified this path exists with a directory listing or file read?
- [ ] Is the path separator correct for the target OS?
- [ ] Is the path relative or absolute - and is that appropriate for context?

**For factual claims:**
- [ ] Is this from my training data or from something I read in this session?
- [ ] Would this claim survive a Google search?
- [ ] Is a version/date qualification needed?

**For configuration or command assertions:**
- [ ] Have I seen this config format in the actual project files?
- [ ] Is this command correct for the specific framework (not a generic assumption)?

**For tools and environment boundaries:**
- [ ] Maintain hermetic isolation: verify dependencies exist locally and avoid bleeding private tools or sibling project names (see leakguard Protocol 2).
- [ ] Is this reference portable to anyone cloning this repository?

### The "Verify Before Assert" Rule

Before asserting "the file is at X" or "the function is called Y", read or search first in the active session (see `precision-output Protocol 1 & 3` for existence and manifest gates, and `leakguard Protocol 2` for hermetic isolation). A 2-second read prevents a 20-minute debug.

---

## Protocol 6 - Context Economy & Token Frugality

Context windows are finite and tokens are billed infrastructure resources.
Treat context consumption with the same engineering discipline as memory allocation:
keep what is active, compress what is settled, filter high-volume outputs, and offload what is delegable.

### Whole-File Ingestion Ban

Never ingest an entire file when a targeted range or symbol lookup suffices.
- For files exceeding 100 lines: inspect specific line slices using `StartLine` and `EndLine` parameters or AST symbol queries.
- For codebase reconnaissance: use directory listings, file search, or symbol outlines before reading file contents.
- Never dump multi-thousand-line logs, lockfiles, or data bundles into context.

### Zero Redundant Reads

Never re-read an unchanged file within the active turn or session.
If a file was inspected at an earlier step and has not been modified by any tool execution or user edit, retrieve the relevant details from existing session context rather than repeating read calls.

### Diff Restraint in Responses

Never reprint entire files or large blocks of unchanged code in chat output.
- Output minimal, targeted unified diffs or replacement snippets focusing strictly on modified lines.
- Reference existing methods and structures by name or line number instead of repeating their source text.

### Terminal Command Output Filtering

Filter high-volume terminal commands before they pollute context:
- Use quiet or concise flags (`--quiet`, `-q`, `--silent`) for package managers and test runners.
- Pipe noisy discovery commands through `head`, `tail`, or `grep` to limit output volume.
- Avoid unconditional full-suite test runs during active debugging; execute targeted test files or methods.

### When to Compress

After completing a major task segment, summarize what was accomplished
into a compact statement rather than leaving the full exchange in context.
"Completed: auth module refactor - 3 files modified, tests pass" is better
than 40 lines of back-and-forth.

### When to Offload to Focused Subagents or Cached Lookups

Use lightweight subagents or cached lookups for:
- Secondary research queries ("what does X library do?")
- Summarizing a long file you've already read
- Verifying a code pattern without burning session context
- Cacheable queries to avoid repetitive token spend

Use a full `invoke_subagent` for:
- Parallel workstreams that need independent tool access
- Tasks that require many steps and would pollute the parent context
- Verification runs, regression testing, exploration tasks

### When to Stop Cleanly

If context is exhausted or the task has grown beyond scope:
- State clearly what was completed
- State what remains
- State what information the next session needs to continue
- Do not try to compress everything into one final burst

---

## Protocol 7 - Encoding and File Write Hygiene

(Extends Platform Grounding for write-time discipline)

### Safe File Write Pattern (Any Language)

Before writing any text file:

1. Determine target encoding (UTF-8 without BOM for almost everything)
2. Determine line ending (LF for scripts/Linux, CRLF only if explicitly required)
3. Write using the explicit encoding API - never the default
4. Verify: read back the first N bytes and confirm expected header

### Language-Specific Safe Write Patterns

**PowerShell (Windows) - UTF-8 no BOM:**
```powershell
$utf8NoBom = New-Object System.Text.UTF8Encoding $false
[System.IO.File]::WriteAllText($absolutePath, $content, $utf8NoBom)
```

**Python:**
```python
with open(path, 'w', encoding='utf-8', newline='\n') as f:
    f.write(content)
```

**Node.js:**
```javascript
fs.writeFileSync(path, content, { encoding: 'utf8' });
// Note: Node does not write BOM by default - this is safe
```

**PHP (writing files):**
```php
file_put_contents($path, $content); // UTF-8 no BOM if $content is clean
// Verify: assert(substr(file_get_contents($path), 0, 3) !== "\xEF\xBB\xBF");
```

### Binary File Safety

Never open a binary file (images, compiled assets, SQLite databases) with
text-mode APIs. Always use binary mode (`'rb'`, `'wb'`) and never pass
binary content through string manipulation functions.

### PowerShell Write Quick-Test

If output includes any PowerShell file write command, verify it uses `[System.IO.File]::WriteAllText` with the `New-Object System.Text.UTF8Encoding $false` constructor and not `Set-Content -Encoding UTF8`.

---

## Protocol 8 - Structural Cadence & Syntactic Integrity

Modern models rarely fail through simple conversational filler; they fail
structurally. Cadence and syntax patterns betray machine generation even
when vocabulary is clean.

### Cadence Uniformity vs Real Variation

- **The Metronome Tell:** AI output repeatedly settles into 18-24 word
  sentences, paragraph after paragraph.
- **The Bimodal Burstiness Trap:** Models attempt to simulate variation by
  mechanically alternating a punchy fragment (2-4 words) with a 40+ word
  run-on sentence. A mechanical seesaw is just as synthetic as a metronome.
- **Correction:** Let sentence length follow technical complexity. Simple
  facts get simple sentences (8-14 words). Complex logical derivations get
  sustained, disciplined multi-clause sentences. Do not alternate by formula.

### Sentence Opener Monotony

In any paragraph of three or more sentences, never start more than half of
the sentences with "The", "This", "It", or "In". Open with verbs, subject
names, conditional conjunctions, or technical components directly.

### Participial Tack-Ons

Never attach trailing participial clauses (`-ing` clauses) to pad the end
of a claim:
- Wrong: `...applying the migration, highlighting the importance of schema isolation.`
- Right: `...applying the migration. Schema isolation prevents cross-tenant locks.`
- Wrong: `...refactoring the connection pool, thereby ensuring improved resilience.`
- Right: `...refactoring the connection pool to handle connection timeouts.`

If the trailing clause adds no concrete mechanism, delete it entirely. If it
adds a real technical fact, make it an explicit independent statement.

### Negative Parallelisms and Rhetorical Contrast

Never use rhetorical contrast formulas:
- Cut "It is not just X, it is Y"
- Cut "Not only X, but also Y"
- Cut "It is not about X, it is about Y"
- Cut "No X. No Y. Just Z."

State the actual capability or condition directly. Negative framing forces
the reader to process what a system is not before learning what it is.

### Cadence Self-Check Gate

Before finalizing any prose block of five or more sentences, count sentence lengths. If four or more sentences fall within a five-word band (e.g., all between 18 and 22 words), rewrite at least two of them to break the uniformity.

---

## Protocol 9 - Semantic Grounding & Agency Discipline

### False Agency and Anthropomorphism

Inanimate software artifacts, data structures, and algorithms do not possess
human desires, intentions, or consciousness.

| Wrong | Right | Rationale |
|-------|-------|-----------|
| "The database wants to store..." | "The database stores..." | Databases do not want. |
| "The schema attempts to validate..." | "The schema validates..." | Schemas execute validation rules. |
| "This script hopes to fix..." | "This script fixes..." | Scripts execute deterministic steps. |
| "The router tries to find..." | "The router resolves..." | Routers execute routing tables. |

State what the artifact literally does, computes, returns, or fails to do.
In code review comments, PR descriptions, and architecture summaries, check every use of "tries", "wants", "hopes", "attempts", "believes", and "expects" where the grammatical subject is a software artifact - replace each with the specific computation, return value, or failure condition.

### Compulsive Silver Linings and Forced Redemption Arcs

Models compulsively soften technical negatives with unprompted optimism
("challenges and opportunities", "while the service failed, this paves the
way for future resilience").

- In root cause analyses, bug reports, and code audits: state failures,
  bottlenecks, and defects plainly.
- Do not invent silver linings.
- Do not attach speculative positive conclusions unless requested.

### Copula Avoidance Puffery

Stop substituting inflated verbs for basic copulas:
- "serves as" -> `is`
- "stands as" -> `is`
- "boasts" -> `has`
- "features" (when meaning has) -> `has`
- "emerged as" -> `became` or `is`
- "constitutes" -> `is`

---

## Activation

This skill activates when:
- Writing or reviewing code that will run on Windows
- Any file write operation is about to be performed
- Output claims require factual grounding
- A response is running long and may contain slop patterns
- Tool operations touch files, databases, or external services
- The agent is uncertain about platform behavior

---

## References

- [Slop Taxonomy](./references/slop-taxonomy.md) - Full catalog of AI slop patterns
- [Platform Traps](./references/platform-traps.md) - OS-specific failure modes reference
- [Tool Discipline Checklist](./references/tool-discipline-checklist.md) - Printable pre-flight checklist

