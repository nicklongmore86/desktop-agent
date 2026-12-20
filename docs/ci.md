# CI

CI runs on GitHub Actions (`.github/workflows/ci.yml`). Windows runner minutes use up the monthly allowance faster than Linux minutes, so the Windows jobs only run when they are worth it.

## What runs when

| Trigger                                    | Check (ubuntu-latest) | Check (windows-latest) | Windows installer |
| ------------------------------------------ | --------------------- | ---------------------- | ----------------- |
| Push to `main`                             | yes                   | yes                    | yes               |
| Actions → CI → Run workflow (any branch)   | yes                   | yes                    | yes               |
| PR opened or pushed, draft (any labels)    | yes                   | no                     | no                |
| PR opened or pushed, labelled `windows-ci` | yes                   | yes                    | yes               |
| PR opened or pushed, not labelled          | yes                   | no                     | no                |
| PR marked ready for review                 | yes                   | yes                    | yes               |
| `windows-ci` label added to a non-draft PR | yes                   | yes                    | yes               |
| Any other label added, or label on a draft | no                    | no                     | no                |
| Documentation-only change (see below)      | no-op pass            | no                     | no                |

- A newer push to a PR or branch cancels its outdated run. Runs on `main` are never cancelled part-way, so every merge still produces the installer artifact.
- Changes that only touch `**/*.md`, `docs/**`, `.polly/**` or `LICENSE*` skip CI. For PRs, `ci-docs.yml` reports a trivial passing `Check (ubuntu-latest)` instead, so the check is never left pending. It also runs, harmlessly, on PRs that mix docs and code.
- The Windows installer job uploads the `desktop-agent-windows-x64` artifact. Its ZIP contains only the NSIS installer, `Desktop-Agent-Setup-<version>-x64.exe`, at the top level.
- Each job has a timeout (30 minutes on Linux, 45 on Windows) so a hung run can't burn the month's minutes.

## Requesting Windows CI on a PR

- Add the `windows-ci` label. This starts a run straight away and keeps Windows running on every later push to the PR.
- Or open Actions → CI → Run workflow and pick the PR branch. This runs everything once.

Maintainers: add `windows-ci` before merging any PR that touches Windows-specific code, including `src/main/tools/*` (in particular `shell-windows.ts`), `native/job-run`, `native/heif-decode`, `native/ocr-text` and their build script, `src/main/providers/`, git integration, `src/main/files/`, the document reader (`src/main/documents/`), and the installer (`electron-builder.yml`, packaging scripts, runtime pins). Merging to `main` always runs Windows CI, but catching a failure before merge is cheaper than fixing `main` afterwards.

## Local CI

`pnpm ci:local` runs the Linux check on your own machine, against one exact commit:

```sh
pnpm ci:local 123                  # the head of PR 123
pnpm ci:local <full commit SHA>    # a commit in your clone
pnpm ci:local 123 --post           # also post the result as the commit status local/check
```

It checks the commit out into a temporary detached worktree, runs the job there with a fresh `HOME` and a minimal environment, then removes the worktree. Uncommitted changes in your checkout are not tested. It exits non-zero if anything fails. Output goes to `.local-ci/<short SHA>-<random>/check.log`, which is kept until you delete it.

> **Only run commits you trust.** The worktree is not a sandbox: install scripts, builds and tests run with your privileges and can read your files and credentials. PRs from forks are refused, but a SHA is run as given.

### Prerequisites

- Linux, with Git and `xvfb-run` (the `xvfb` package) in `/usr/bin` or `/usr/local/bin`, and the system libraries Electron needs.
- Node.js and pnpm as in the [README](../README.md#prerequisites), with pnpm installed beside `node`. The job uses the Node.js that runs the command; CI pins 24.18.1.
- At least 5 GiB free on the filesystems holding the temporary directory, your clone and the pnpm store. Set `TMPDIR` to use another temporary directory, outside the clone.
- The [GitHub CLI](https://cli.github.com/), signed in, for PR numbers and `--post`. `--post` needs write access to commit statuses.

The pnpm store and the Electron and Corepack download caches are shared with your normal ones.

### What it covers

One job, `check`, with the Linux steps of `ci.yml` in the same order and the same 30-minute limit: `pnpm install --frozen-lockfile`, `typecheck`, `lint`, `format:check`, `build:helpers` (does nothing on Linux), `test`, `build` and `xvfb-run -a pnpm test:e2e`. When those steps change in `ci.yml`, change `jobs` in `scripts/local-ci.mjs` too.

Left out:

- `Check (windows-latest)` and the Windows installer job, with its packaged-runtime and helper tests. They need Windows, so a local pass does not replace `windows-ci`.
- Uploading screenshots. They are removed with the worktree.
- `ci-docs.yml`, which only reports a placeholder check for documentation-only changes.

### Recovering an abandoned lock

Only one run at a time is allowed per clone and its worktrees. Ctrl+C and `SIGTERM` stop the job's process group and clean up, but a process that started its own group or session can outlive an interrupted run, so check for leftovers. A killed process or a reboot leaves `local-ci.lock` in the Git common directory. The next run prints its path and owner record. To recover:

1. Check whether the recorded `pid` is still running. It is the same process only if `bootId` matches `/proc/sys/kernel/random/boot_id` and `startTime` matches field 22 of `/proc/<pid>/stat`. If it is, wait for it.
2. If `jobGroup` is set, check it the same way against `jobGroupStartTime`, and stop that process group only if it belongs to the run.
3. If `temp` is null, no worktree was created: delete only the lock directory. Otherwise delete `<temp>/checkout`, run `git worktree remove <temp>/checkout`, then delete the `temp` directory and the lock directory.
4. Run the recorded `sha` again (or the original PR number if `sha` is null), with `--post` if `post` is true, so that no status stays pending.
