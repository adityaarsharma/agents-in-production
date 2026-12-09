---
name: readme
description: Use when the user wants a README, a project front page, a getting started section for a repo, a CONTRIBUTING file, or an old README brought up to date from the code and package files.
---

# README

## Steps
1. Read the manifest and files given: package.json, pyproject.toml, go.mod, Cargo.toml, Makefile, Dockerfile, lockfiles, LICENSE, .env.example, the entry point and the user's notes.
2. Name and one line on what it does, from the manifest description or the user.
3. Requirements: runtime and versions only as the manifest sets them (such as `engines`). Platforms only if the source names them.
4. Install: the package manager the lockfile shows, the install path the user describes. If the package is not published or the repo address is not given, write the step with `[needed: repo address]`, never a guessed address or registry command.
5. Quick start: the smallest real use, built from commands, options and arguments the code defines.
6. Usage: every command or function and its options exactly as the code names them. Configuration from environment variables the code or .env.example reads, with no real values.
7. Development: scripts from the manifest (test, lint, build) as written.
8. Licence from the LICENSE file or manifest field only. Contributing and support only if the user gives them.
9. Badges, status, coverage, download counts and "works on" lines only from a source such as a CI result or coverage report the user gives. If asked for one without a source, leave it out, say why in one line, and say what would let you add it.

## Output
The README as one markdown block, ready to save as README.md, then Missing.

## Never
- Invent a command, option, environment variable, repo address, badge or platform claim.
- Put a real key, token or password in the README.
