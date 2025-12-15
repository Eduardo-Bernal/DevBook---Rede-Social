# Copilot / AI Agent Instructions — DevBook

Purpose: give an AI coding agent a small, actionable playbook to become productive in this repository. This file assumes minimal prior knowledge and favors discovery-first steps.

1) First-pass discovery (required)
- Run a repo-level file listing and quick textual search to learn the layout:
  - `git status --porcelain`
  - `ls -la` or `dir` (Windows)
  - If available, use ripgrep: `rg --hidden --glob '!vendor' "go.mod|package main|func main|module|Dockerfile|Makefile|README.md"`
  - Fallback: `grep -R "module\|package main\|func main" .`
- Note anything you find: `go.mod`, `cmd/`, `internal/`, `pkg/`, `api/`, `Dockerfile`, `Makefile`, `README.md`.

2) If this is a Go project (look for `go.mod`)
- Commands to run (local bash / Git Bash / WSL):
  - `go list ./...` — discover packages
  - `go test ./...` — run unit tests
  - `go vet ./...` — lightweight static checks
  - `gofmt -w .` and `gofmt -s -w .` — format before patching
  - `golangci-lint run` if `.golangci.yml` or config exists
- Look for common layout: `cmd/<app>/main.go` (entrypoints), `internal/` (non-public packages), `pkg/` (public libraries). Prefer edits that respect these boundaries.

3) Build / CI / Docker hints
- If `Dockerfile` exists: inspect it to understand runtime image and ports.
- If `Makefile` exists: read targets for build/test/release; use `make test` / `make build` if available.
- If there is a `.github/workflows` directory, open workflow files to learn CI checks and required environment variables.

4) Code and style conventions to follow (discovered patterns)
- Run `gofmt` before committing (enforced by many Go projects). If a linter config is present, follow it exactly.
- Preserve package boundaries: do not move code from `internal/` -> `pkg/` without explicit reason.
- Prefer small, focused changes that preserve existing tests/CI. When adding public APIs, also add basic unit tests in the same package.

5) When modifying tests or behavior
- Run `go test ./...` locally and include failing test output in PR description when relevant.
- If changing behavior across packages, update callers in `cmd/` or `api/` entrypoints as appropriate.

6) Integration and external dependencies
- Look for `go.mod` (module path and dependency versions). Avoid unnecessary upgrades; propose them explicitly in PRs.
- If external services (databases, queues, APIs) are referenced in config files, document the endpoints and credentials expectations in the PR.

7) What to include in PRs created by the agent
- Short summary of change, why it was needed, related issue/commit.
- Test plan: commands run, snapshot of failing/passing tests, linting results.
- If you changed formatting, note `gofmt` was applied.

8) When you cannot confidently proceed
- Ask the human: list 2–3 specific options (e.g., "Add a small unit test for X" vs "Refactor Y into Z") and request approval.

Notes for maintainers
- If you already have project-specific AI instructions, add them here or provide `AGENT.md` / `.cursorrules` files and the agent will merge them.

If anything in this file is unclear or incomplete, please reply with the missing files or an example area you'd like the agent to prioritize.
