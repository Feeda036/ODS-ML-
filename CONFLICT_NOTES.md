# Merge Conflict Notes

## What happened

After the proposal was finalized, both branches changed the same status line in README.md. The main branch used `Project status: Dataset selected` and the proposal branch used `Project status: Proposal ready`.

## Resolution

While on the proposal branch, we ran `git merge main`. Git reported a content conflict in README.md. We removed the conflict markers and manually chose `Project status: Dataset selected and proposal reviewed` to retain both updates. We staged README.md and committed the merge.

The resolved proposal branch can now be merged into main through the pull request.
