# Tissue Sim Tool

A small GitHub Actions bridge for exporting the `tissue-sim-demo` source tree as downloadable workflow artifacts. The repository intentionally keeps the runner logic separate from the application repository.

## Channels

- **Release channel** — triggered when a GitHub Release is published in this tool repository. It exports the latest `main` commit from `LeHungryBoi/tissue-sim-demo`.
- **Specific-commit channel** — triggered manually with `Actions → Export specific commit → Run workflow`. Supply a branch, tag, or commit SHA.

Both channels produce an `.tar.xz` source archive plus a small `manifest.json`. Git metadata, dependency directories, and common generated caches are excluded. The archive is compressed with XZ/LZMA2 using the high-compression `-9e` preset and two threads.

## Retention and storage budget

Edit [`tool.config.json`](tool.config.json) to change:

- `channels.release.keep_latest_runs` — how many release-channel versions to retain.
- `channels.commit.keep_latest_runs` — how many manually selected commit-channel versions to retain.
- `storage_budget_mb` — combined artifact-size ceiling for both channels.
- `maintenance.keep_latest_runs` — how many cleanup-workflow runs to retain.

The defaults are **5 release versions + 5 specific-commit versions**, with a **25 MiB combined artifact budget**. The cleanup workflow deletes older workflow runs; deleting a workflow run also removes its associated artifacts and logs. The per-channel version counts are applied first, then the combined size budget removes the oldest remaining exports as needed. At least the newest run in each export channel is retained; if a single artifact alone exceeds the configured budget, cleanup reports that instead of deleting the only current copy.

Cleanup runs after pushes to `main`, daily, and on manual dispatch.

## Source pinning

The Git submodule records a known-good initial source commit. Release exports deliberately advance the submodule checkout to the latest `main` of the application repository. Manual exports use the supplied `source_ref`. Every export records the exact resolved source SHA in its manifest.

## Permissions

The cleanup workflow requires `Actions: Read and write` for `GITHUB_TOKEN`. Other workflows only need repository read access and permission to upload Actions artifacts.

## Notes

- Workflow artifacts are temporary transfer packages, not GitHub Releases.
- The configured 25 MiB budget applies to the combined compressed export artifacts. Workflow run retention also bounds associated logs.
- No application code is copied into this repository; the application remains a submodule.
