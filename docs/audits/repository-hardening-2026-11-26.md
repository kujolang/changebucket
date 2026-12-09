# ChangeBucket hardening, 2026-11-26

Reviewed the public CLI, tracked and untracked file ingestion, classification,
budgets, report rendering, source launcher, Kennel metadata, and release
workflow at baseline `030eea63c60449f82c9ba2680227485d318fdb6d`.

- Tracked status and line counts now come from one read-only Git diff. A
  fixture that removes a modified file between Git calls previously reported
  it as modified with deletion-only churn. The report now consistently uses
  the single tracked result. The default worktree path makes five Git calls
  instead of six, with one diff instead of two.
- A missing final NUL or malformed status or numstat record now fails analysis.
  The previous parser accepted a successful but unterminated numstat response
  and reported churn for a path missing from the status result.
- The untracked binary probe now checks that each path is a regular file before
  opening it. Symlinks still count as one line without a target read. Linked
  paths and file sizes can still change later in a live worktree.
- The previously exported format-specific Git helpers and both report schemas
  remain compatible. The tracked formats now share the documented 16 MiB
  process capture limit. The untracked listing remains a separate operation,
  so a live worktree still does not support a transactional report.

The SHA-verified public Kujo 1.4.0 macOS x64 archive and Git 2.42.0 passed
`tests/verify.sh`: all module checks, 132 Kujo assertions, 21 Python CLI
regressions, clean source package launcher smoke, and the artifact guard. Both
new subprocess-output regressions fail on the baseline. The existing tests
cover empty repositories, range analysis, read-only execution, size-limited
captures, large streamed untracked files, binary data, and renames with tabs
and newlines in paths. No public release was published in this pass.

## December 9 follow-up

Reviewed the previous phase ledger and the runtime, packaging, and source delta through `ad86c07643ab57aab14c6fc82fb4b95964c30074` on `main`. The public CLI uses structured Git arguments and blocks external diff and text conversion. However, Git could still use its configured filesystem monitor and take optional locks during status collection. Commit `74de179f3cfa388e956aaaee4f1e90868e02d0d8` disables both on all of ChangeBucket's Git calls. The five-call worktree contract, classifications, budgets, and report formats were verified.

The test-only change first failed the read-only boundary assertion. On Kujo 1.4.0 from the checksum-verified public macOS x64 archive, `bash tests/verify.sh` passed source checks, 132 Kujo assertions, 21 Python CLI cases, the clean source package smoke, and the artifact guard after the change. `git diff --check` passed. Regression testing did not invoke configured helpers.

This local CLI has no model inputs, MCP service, workers, persistent cache, or external Kujo dependencies. Git calls and untracked reads remain bounded, and callers can opt into a locally written Markdown report. No performance improvement is claimed, and the hosted runner matrix was not executed in this follow-up. The source-package and current CLI documentation remain the operational contract.
