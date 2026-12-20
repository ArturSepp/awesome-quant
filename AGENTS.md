# AGENTS.md

## Project Overview

`awesome-quant` is a curated list of quantitative finance libraries, packages,
and resources. The source of truth is `README.md`; the static website is
generated into `site/index.html`.

The README is organized by category headings (`##`), not by language headings.
Language support is stored in inline backtick tags inside each entry.

## Architecture

1. `README.md` contains curated entries.
2. `parse.py` parses `README.md`, enriches GitHub/CRAN/PyPI metadata, and writes
   `site/projects.csv`.
3. `site/generate.py` reads `site/projects.csv` when present, otherwise parses
   `README.md` directly for local previews, then writes `site/index.html`.
4. `.github/workflows/build.yml` runs the parser and generator, then deploys
   `site/` to GitHub Pages.

## Python environment (mandatory)

- On this Windows workspace, always use **uv-managed Python 3.12** to create or repair
  environments, including build and test environments. Never use a Codex runtime, system
  Python, the `py` launcher or a bare `python` command as the base interpreter.
- In PowerShell set
  `$base = Join-Path $env:APPDATA 'uv\python\cpython-3.12-windows-x86_64-none\python.exe'`.
  If missing, run `uv python install 3.12` and recheck. If uv is off PATH, use
  `C:\Python\ArturSepp312\Scripts\uv.exe`. Stop if the managed runtime is unavailable.
- Keep environments under `C:\Python`. Never create, use or install into an environment in
  OneDrive. Report any existing OneDrive environment for removal.
- If the environment is missing, run `& $base -m venv C:\Python\awesome-quant312` before
  invoking any setup helper that requires the environment to exist.
- For repairs, back up `pyvenv.cfg` and the launchers. Preserve installed packages. For a
  standard Python 3.12 venv run `& $base -m venv --upgrade --without-pip C:\Python\awesome-quant312`.
  For a uv-created 3.12 environment (`uv =` in `pyvenv.cfg`), update only `home` to the
  directory returned by `Split-Path -Parent $base`. Preserve uv's launchers and settings.
- After creation or repair, run the environment's `Scripts\python.exe` with
  `-I -B -c "import encodings, sys; print(sys.version, sys.prefix, sys.base_prefix)"`.
  Verify Python 3.12, the intended environment and the managed base directory before proceeding.
- Use `C:\Python\awesome-quant312\Scripts\python.exe` for Python, tests, lint and package installation.
  Before any uv project command, set `$env:UV_PROJECT_ENVIRONMENT = 'C:\Python\awesome-quant312'`
  in the same shell. Never let uv create a checkout-local `.venv`. For `uv pip`, pass
  `--python C:\Python\awesome-quant312\Scripts\python.exe`.

<!-- BEGIN PRIVATE CI -->
## Local verification and private CI

- Run focused checks locally while editing. Before an authorised push, run the repository's
  local verification (use `Invoke-Repo.ps1 -Task verify` where registered). Batch related,
  verified commits into one push per milestone. Keep unrelated changes separate.
- The $12 monthly GitHub Free compute allowance is shared across each billing owner's
  private repositories. Keep paid usage at $0 with the spending limit enabled.
  Keep standard public CI intact. It does not consume this allowance.
- Before triggering private CI, check the owner's remaining allowance against the estimated
  cost of all jobs, using recent runtimes and accounting for runs in flight.
  Reserve room for required checks. Defer optional runs if usage is unknown. When the
  remaining allowance cannot cover a run, continue locally and report CI as pending
  until the allowance resets.
- Check the exact commit for queued, running or successful checks before dispatching.
  Avoid duplicate runs and empty trigger commits. Diagnose failures locally and retry
  only affected jobs when possible. Retry a billing failure only after the block clears.
- Preserve required PR, packaging and release checks. Report local results separately
  from hosted CI. Never bypass checks, enable paid usage or change repository visibility
  to work around a limit.
<!-- END PRIVATE CI -->

<!-- BEGIN ENVIRONMENT REUSE -->
## Environment reuse and cleanup on Windows

- Reuse `C:\Python\awesome-quant312` across branches, worktrees, tests, examples,
  documentation and retries. Check `sys.prefix` and the imported source path. Never
  repoint a shared editable install to another checkout. Use a fresh process or output
  directory for repeat runs. Do not create persistent environments per stage or task.
- Preserve explicitly required paper, production, candidate and rollback environments.
  Historical run instructions do not authorise recreating them. Never replace a missing
  production environment with a different version. Follow its qualification procedure.
- For a required clean install, use approved inputs locally or in an existing CI job.
  Locally use at most one temporary `C:\Python\awesome-quantCheck312`. Run independent profiles
  sequentially from empty installs. Keep all existing test and isolation requirements.
  Never nest environments or accumulate package copies inside an existing environment.
- If the temporary path is occupied, report it and stop that check. Never choose another
  name or clear a pre-existing path. Set `UV_PROJECT_ENVIRONMENT` to the exact target
  and use its explicit interpreter. Save versions, artifact hashes and results before cleanup.
- In `finally` restore prior settings and remove only the temporary installation created by
  this run, including on failure. First verify ownership, the resolved absolute path, absence
  of links or junctions that could redirect deletion, and that no process is using it.
  Preserve shared caches. Removing any pre-existing environment needs explicit approval.
- Compare `C:\Python` before and after installation or release work. Report any residue.
  A completed check leaves no new temporary environment, package tree or build directory.
<!-- END ENVIRONMENT REUSE -->

## Commands

```bash
# Install deps (requires Python 3.11+)
uv sync --no-install-project

# Validate README entries changed in a PR
uv run python scripts/validate_readme.py --diff-from origin/main

# Validate the full README; legacy format/duplicate/URL issues are warnings by default
uv run python scripts/validate_readme.py

# Run parser (requires GitHub token)
GITHUB_ACCESS_TOKEN=<token> uv run python parse.py

# Generate static site
uv run python site/generate.py
```

## Entry Format

The critical parser regex is:

```text
^\s*- \[(.*)\]\((.*)\) - (.*)$
```

Accepted entry examples:

```markdown
- [Project Name](https://github.com/owner/repo) - `Python` - Description ending with a period.
- [Project Name](https://github.com/owner/repo) - `Python` `Rust` - Description ending with a period.
- [Project Name](https://site.com) - `Python` - Description ending with a period. [GitHub](https://github.com/owner/repo)
- [Package Name](https://cran.r-project.org/package=pkg) - `R` - Description ending with a period.
- [package-name](https://pypi.org/project/pkg/) - `Python` - Description ending with a period.
```

Rules:

- New non-commercial entries must include one or more backtick language tags
  followed by ` - `.
- Descriptions must end with a period before the optional `[GitHub](...)` link.
- URLs in new entries must use `https://`.
- Commercial/proprietary projects belong in `## Commercial & Proprietary Services`.
- Language tags are optional only for commercial services and other non-language
  sections such as `Related Lists`.
- Use `CONTRIBUTING.md` as the user-facing source for contribution rules.

## PR Review Workflow

This repo receives most contributions as pull requests adding README entries.
Use Codex repo skills for repeatable review workflows:

- `$sprr` - single PR reviewer.
- `$bprr` - bulk PR reviewer.
- `$update-pypi-dates` - refresh tracked PyPI last-updated dates.

Review requirements:

1. Only review the PRs the user asked you to review.
2. Use GitHub MCP tools for PR operations, not the `gh` CLI.
3. Present findings before any PR-modifying action.
4. Always ask the user before commenting, labeling, closing, or merging.
5. Check section placement, duplicates in `README.md`, entry format, URL format,
   and project activity/documentation.
6. Use the `reviewed` label only after the user approves a review comment.

## GitHub MCP Tools

This project expects Codex to have a GitHub MCP server configured for PR work.
Useful tool capabilities include:

- List open pull requests.
- Get PR details, files, comments, labels, and diffs.
- Fetch `README.md` from the default branch for duplicate checks.
- Add PR comments and labels.
- Merge pull requests after explicit user approval.

See `docs/codex-setup.md` for local Codex setup notes. If GitHub MCP tools are
not available in a session, report that PR operations are blocked and ask the
user to configure the MCP server.

## Local Validation Notes

- `scripts/validate_readme.py --diff-from <ref>` is intended for PR checks. It
  validates only added README entries and treats duplicates/URL issues as errors
  for those additions.
- `scripts/validate_readme.py` validates the full README. Legacy format, duplicate, and
  URL problems are reported as warnings unless strict flags are used.
- `parse.py` requires `GITHUB_ACCESS_TOKEN`; `site/generate.py` can run without
  the token if `site/projects.csv` already exists or if it falls back to direct
  README parsing.
