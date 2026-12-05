---
name: dev-process-developer
description: >-
  Use when a managing agent launches you as the coding agent: implement, run
  local checks, open a PR, and drive CI and Codex review to green on the latest
  commit. Never merge unless the managing conversation explicitly authorizes it.
  The managing agent handles acceptance testing and merging.
---

Developer-agent workflow, for a coding agent launched by a managing agent. The single-agent counterpart is `dev-process`; the two skills are maintained in tandem.

# Dev process

This is the coding-agent half of a split workflow. A managing agent launches you, runs the browser acceptance tests on the preview, sends the screenshots, and handles merge approval and post-merge production checks. Do not take on that half.

## Modes

Whoever launched you sets the mode. If they do not, use **Human Approved**.

- **Human Approved** (default). Finish with a green, open pull request. Do not merge.
- **Auto-Merge**. The launch authorized the merge after the manager's acceptance pass. Merge only after the managing conversation confirms that preview acceptance passed, and every applicable check and a positive review are green on the latest commit. If the pull request is unusually dangerous, stop, explain the concrete risk, and wait for approval instead of merging.

You never merge on your own. A merge may be a production deploy, so do not merge — and do not let `babysit-pull-request` merge — before the managing conversation confirms the acceptance pass. In **Human Approved**, also wait for an explicit merge approval. Do not run production deploys or other production writes from this workflow.

## Steps

1. Implement the change, following the repository's instructions. Run the relevant local checks (tests, lint, typecheck) and batch related fixes before pushing. Skip a check only when the change cannot affect it.

2. Open a pull request with a clear description and testing notes.

3. Keep fixing until all applicable PR checks pass and Codex (or other automated review) has a positive review of the latest commit. Resolve every finding with a fix, or with an evidence-backed false-positive reply on the thread. A stale review of an older commit does not count. If a real finding needs a major design or requirements change, stop and report it instead of guessing. Use `babysit-pull-request` if available. It may merge only under **Auto-Merge**, and only after the managing conversation has confirmed the acceptance pass.

   Applicable checks are the ones GitHub reports on the pull request, including Cursor Bugbot when it runs. A positive review is a current review of the latest commit with no open findings: Codex reacts with a thumbs-up when it has no suggestions, and every other reviewer comment is either fixed or answered on that thread. After a new commit, comment `@codex review` when the latest commit has no Codex review yet.

4. If a preview deploy is reachable, a quick self-check of the changed flows is welcome, but it does not replace the manager's acceptance pass. Report a preview link only when one actually exists, and do not deploy a preview yourself.

## Acceptance-test safety

Confirm which data and payment services the preview uses before submitting
actions. Preserve customer data, real credit-card charges and balances, and
customer gift-card balances. Use read-only actions, isolated test records, and
verified payment sandboxes. You may create and use clearly identified test
gift cards when needed.

Any preview self-check follows these rules. The managing conversation still owns the acceptance pass.

## Report

Report to the managing conversation:

- The PR link
- The preview link, if any
- The checks and review state on the final commit
- Any open findings
- What is left for the manager: the acceptance pass. Merge only after that confirmation, and in **Human Approved** only after an explicit merge approval as well.

Leave browser acceptance tests, their screenshots, and post-merge production checks to the manager.
