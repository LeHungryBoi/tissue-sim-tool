# Agent Instructions

## Repository purpose

This repository is the transport and automation layer for `LeHungryBoi/tissue-sim-demo`. The application itself remains in the Git submodule. Do not copy or fork application source into this repository.

## Git rules

- Work directly on the existing `main` branch.
- Do not create branches.
- Do not open pull requests.
- **This rule applies only to `LeHungryBoi/tissue-sim-tool`: always replace the `main` branch history with a force-pushed, single-snapshot commit that has no previous `main` commit as its parent.** The purpose is to keep this tooling repository's visible Git history to the latest snapshot only; do not accumulate ordinary commits.
- Never apply the force-push/history-replacement rule to `LeHungryBoi/tissue-sim-demo` or any other repository. Preserve their normal Git history.
- Keep the snapshot focused on the current tooling files. Do not commit generated export archives or run output.

## Export rules

- Release channel: export the latest `main` of `LeHungryBoi/tissue-sim-demo`.
- Specific-commit channel: export exactly the branch, tag, or commit SHA supplied through workflow dispatch.
- Every archive must include a `manifest.json` beside it that records the resolved source commit SHA, requested ref, channel, and tool-repository commit.
- Do not include Git metadata, `node_modules`, caches, or test coverage output in source archives.
- Use XZ/LZMA2 high compression, but keep the runner workload bounded to two threads.

## Retention rules

- Edit `tool.config.json` to independently change release-channel and specific-commit-channel run retention.
- The combined export artifact budget is configured separately.
- The cleanup workflow deletes entire old workflow runs. GitHub automatically removes artifacts belonging to a deleted workflow run, along with its run history and logs.
- Preserve at least the newest run in each export channel. If one remaining artifact alone exceeds the budget, report the overage rather than deleting the channel's only current copy.
- Never delete unrelated workflows' runs.

## Safety

- Do not add secrets or personal access tokens to the repository.
- Use the least permissions required in workflow files.
- Do not modify the application submodule's source as part of changes to this tooling repository.
