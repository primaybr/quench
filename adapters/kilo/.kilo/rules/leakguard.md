# leakguard - Path, Environment & Context Sanitization
# quench | Source: skills/leakguard/SKILL.md

## Path Neutralization

Never output or commit host drive letters (`C:\`, `F:\`) or user profiles (`Users/`, `/home/`), even in example commands or Windows snippets.
When writing installation instructions: provide complete portable steps from git clone through environment config without host drive prefixes.
Always use generic placeholders (`/path/to/<project>`, `~/.config/<tool>/`) or relative paths.
In repository Markdown and docs, use relative links (`docs/guide.md`); never write file:/// URIs into tracked files.
Never mix forward and backward slashes in paths; use `/` universally across all platforms.

## Hermetic Project Isolation

Maintain hermetic project isolation: never leak private tools, MCP names, internal APIs,
or sibling project names from the host environment into repository files, docs, or commits.
Every repository must be self-contained; only reference tools and dependencies defined locally.

## Secret Redaction

Never commit or output authentication tokens (`ghp_*`, `github_pat_*`, `sk-*`, `bearer *`)
or database connection strings with embedded passwords.
Sanitize secrets into environment variables before writing configs or tests.

## Commit Message Hygiene

Never name leaked tokens, host paths, or private project names in commit messages or PR descriptions.
State fixes generically ("sanitize credentials", "remove external project references").
