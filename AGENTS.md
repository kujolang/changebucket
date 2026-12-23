# ChangeBucket — Agent Orientation Guide

Orientation for the next agent. The README is the user manual; this file is the
map. Don't duplicate the README — read it, then read this.

## Purpose

ChangeBucket is a small, standalone CLI that measures the **footprint** of a code
change (size, file categories, risk/blast-radius) and can **enforce a budget**.
It is read-only over git and is meant to be run right after an AI agent edits a
repo. It is a sibling of RunLedger (`/path/to/runledger`) and
follows the same structure and conventions.

## Canonical examples and search hygiene

- Canonical user-facing examples live in `README.md` and the help text in
  `src/cli.kujo`.
- Canonical output contracts live in `src/render.kujo`, the exact render tests in
  `tests/changebucket_test.kujo`, and the generated markdown sample at
  `examples/CHANGE_BUCKET.example.md`.
- Treat `examples/CHANGE_BUCKET.example.md` as generated output documentation,
  not as a style source for hand-written Kujo.
- Tests are behavior contracts first. Do not shorten fixtures when explicit
  output helps make the contract obvious.
- Start broad searches with `rg --files` and then target noisy patterns with
  `rg -n`. Exclude generated output from readability sweeps unless changing the
  report contract, for example:

```bash
rg -n "pattern" -g '!examples/CHANGE_BUCKET.example.md'
```

## Current status

Run `./tests/verify.sh` for current evidence. The full gate is hosted on four
Linux/macOS x64/ARM64 runners with a pinned Kujo v1.11.0 release. The worklist
and completion evidence live in `docs/audits/next-session-review.md`.

## First files to read (in order)

1. `README.md` — user-facing behavior, categories, risk, JSON shape.
2. `src/analyze.kujo` — the data model and the analysis pipeline (start here).
3. `src/diffsrc.kujo` — the read-only git layer.
4. `src/classify.kujo` — file → category rules.
5. `src/cli.kujo` — argument parsing, dispatch, exit codes.
6. `tests/changebucket_test.kujo` — what "correct" means.

The complete regression gate is `./tests/verify.sh` (Python 3 is test-only).
The hardening receipt is `docs/audits/repository-hardening.md`.

## Install / test / run

```bash
# Confirm Kujo is on PATH:
kujo --version

# Run:
kujo run changebucket.kujo -- --help
./bin/changebucket --help

# Test:
./tests/run.sh                     # honors kujo

# Lint every module:
for f in changebucket.kujo src/*.kujo tests/*.kujo; do kujo check "$f"; done
```

There is **no build step for ChangeBucket**. Git and Kujo v1.4.0 must be on
`PATH` or set `KUJO` to the installed runtime; the README has the pinned install.

## Repo map

```
changebucket.kujo              entrypoint: from src.cli import main; exit(main(args()))
bin/changebucket               bash launcher (KUJO env override)
kujo.toml                      package metadata
src/util.kujo                  iso_now, commas, pad_right, basename, includes, truthy
src/diffsrc.kujo               READ-ONLY git: is_repo, head_commit, resolve_refs,
                               validate_diff, numstat_text, namestatus_text,
                               untracked_list, is_binary_path, count_added_lines;
                               bounded untracked reads and NUL probe
src/classify.kujo              classify(path) -> [categories]; category_order()
src/analyze.kujo               analyze(repo, base, head) -> model; risk_level(...)
src/budget.kujo                empty_config, has_constraints, evaluate(model, cfg)
src/render.kujo                render_text, render_markdown, top_by_churn
src/cli.kujo                   parse_args, build_config, run, main
tests/changebucket_test.kujo   hand-rolled, filesystem-isolated suite
tests/run.sh                   test runner
tests/release_smoke.py          clean source-package launcher smoke
tests/benchmarks/untracked.py  optional large-file throughput probe
tests/fixtures/category_cases.json  real ecosystem category cases
examples/CHANGE_BUCKET.example.md   a real generated markdown report
```

## Architecture overview

`cli.main` parses and validates args → `analyze.analyze(repo, base, head)`
resolves the git diff spec and checks each subprocess result through `diffsrc`, parses `--numstat`
+ `--name-status` (and untracked files in worktree mode), classifies each path
(`classify`), and rolls everything into the **model** dict. If budget flags are
present (always, under `check`),
`budget.evaluate` fills the model's `budget` block. Then `render` (or
`to_json_pretty`) turns the model into output. The model is the single contract
between layers — see the JSON shape in the README.

### The model (data contract)

`{ base, head, generated_at, summary{...}, categories{cat: [paths]}, budget{checked,passed,failures[]}, files[{path,status,additions,deletions,churn,binary,categories[]}] }`

`categories` always contains all ten keys (see `category_order()`), possibly empty.

### Ref resolution (`diffsrc.resolve_refs`)

- `--head` given → **range mode**, `spec = base..head`, no untracked.
- else → **worktree mode**, `spec = base` (default `HEAD`; empty-tree hash if the
  repo has no commits), untracked files included.
- `--base` and `--head` are validated before git runs. Empty refs, leading
  dashes, whitespace, and shell metacharacters are rejected; missing git refs
  produce an explicit error instead of a zero-change report.

### Output rendering style

- In `src/render.kujo`, prefer small local append helpers (`append_lines`,
  row/table helpers) over long runs of repeated `out = push(out, ...)`.
- Keep exact output readable in `tests/changebucket_test.kujo`; change generated
  samples only when the report contract intentionally changes.

## Command reference (for agents)

```bash
changebucket                     # worktree vs HEAD, text report, exit 0
changebucket --base main         # worktree vs main
changebucket --base A --head B   # range A..B
changebucket --json              # JSON only
changebucket --markdown          # markdown to stdout
changebucket --output FILE.md    # markdown to file
changebucket --detect-renames --by-directory --json # opt-in v2 report
changebucket check --max-files N --max-churn N \
  --no-deletes --no-dependency-changes --no-lockfile-changes \
  --no-config-changes --no-generated-changes   # exit 1 if exceeded
```

## Ecosystem boundaries / non-goals

- Measures footprint only. **Not** a reviewer, **not** a diff summarizer
  (that's PatchBrief), and not a replacement for Scout/ShipCheck/Trail/Eval/
  Spec/Concord/RunLedger.
- No network, no API keys, no provider deps, no dependency on unstable Kujo
  ecosystem pieces (Kennel, workflow packs, Eval, Spec, MCP).
- Read-only git only. Never stage/commit/reset/clean/checkout/stash/apply.

## Known gotchas (Kujo runtime — these bit during the build)

- **No nested/complex index assignment.** `info[path]["status"] := x` raises
  `Complex index assignment not yet supported`. Pull the inner dict into a
  local, mutate it single-level, then reassign: `e := info[path]; e["status"] := x; info[path] := e`.
- **`test` is a reserved keyword.** Don't use it as a variable or parameter name
  (it parses as the test-framework keyword). Use `matched_test`, `is_t`, etc.
- **`kujo check` rejects >1 `for` loop per function scope.** Use index/`while`
  loops, or one `for` per helper. (The `kujo run` path, including tests, does
  not enforce this — but keep modules check-clean anyway.)
- **`write_file` refuses to overwrite** an existing path. Delete first:
  `if file_exists(p) { delete_file(p) }`.
- **The built-in `test "..." {}` framework can't see file-level imports.** The
  test suite is a hand-rolled harness run via the launcher.
- A single-line edit shows as `+1 -1` in numstat (a replacement), not `+1 -0`.
  This surprised the churn assertions — account for it when reasoning about counts.

## Verification checklist

- [ ] `for f in changebucket.kujo src/*.kujo tests/*.kujo; do kujo check "$f"; done` all pass
- [ ] `./tests/verify.sh` → checker, Kujo assertions, CLI tests, release smoke,
      and artifact guard all pass
- [ ] `kujo run changebucket.kujo -- --help` prints help
- [ ] worktree analysis in a temp repo (default, `--json`, `--markdown`)
- [ ] `check --max-files 1` in a multi-file change exits non-zero
- [ ] non-git directory prints `error: not a git repository` and exits 1
- [ ] invalid refs and invalid numeric budget flags fail with explicit errors

## Open questions / future improvements

- `--diff-file <path>`: analyze a standalone unified diff (enables non-git usage).
  Would need a numstat-equivalent parser; deferred.
- Rename detection is opt-in; default `--no-renames` retains v1 semantics.
- Configurable category rules / budget profiles (e.g. a `.changebucket.toml`).
  Resist building a plugin system until real usage demands it.
- Per-category churn breakdown if consumers need it; top-level directory
  totals are already available with `--by-directory`.

## Session notes

No dated session-notes file is currently checked in. Use this guide, the README,
and git history as the source of truth.
