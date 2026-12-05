---
name: dev-process
description: >-
  Use for all code changes.
  Two modes: Auto-merge (self-approving), Review-first (human approval).
---

Single-agent workflow (this agent implements, tests the preview, and merges). The developer-agent counterpart is `dev-process-developer`; the two skills are maintained in tandem.

Summary: Pull request, Vercel preview acceptance testing, screenshots, and green CI/Codex review, optional human approval, merge, post-merge acceptance tests withs creenshots.

# Dev process
Follow the requested mode:
1. Auto-Merge
2. Human Approved
If unspecified, use Human-Approved

## Shared workflow

1. Implement the requested change and follow the repository's instructions.
   Run relevant local checks and batch related fixes before pushing.
2. Open a pull request and wait for its Vercel preview deployment.
3. In a normal desktop browser, test the preview for the latest PR commit.
   Exercise realistic user journeys through the changed functionality to
   the final result, including relevant confirmation screens.
4. Capture screenshots of every new or changed screen and relevant
   confirmation state. Present them with short captions showing what worked.
5. Keep fixing and monitoring until all applicable PR checks pass and Codex
   has completed a positive review of the latest commit. Resolve every finding
   with a fix or an evidence-backed false-positive reply, or if the issue is real and calls for a major design or requirements change, then you need to present it to the user. Use
   `babysit-pull-request` when available, with this skill's mode governing merge
   authorization.
6. After fixes, repeat affected acceptance tests on the updated preview and
   refresh the screenshots. Verify checks and review against the final commit.

## Acceptance-test safety

Confirm which data and payment services the preview uses before submitting
actions. Preserve customer data, real credit-card charges and balances, and
customer gift-card balances. Use read-only actions, isolated test records, and
verified payment sandboxes. You may create and use clearly identified test
gift cards when needed.

## Finish

- **Auto-Merge** authorizes merging once the shared workflow
  passes. Merge routine PRs and verify the merge succeeded. For an unusually
  dangerous PR, explain the concrete risk and request approval before merging.
- **Human Approved** finishes with a green, open PR. Present the screenshots
  and results for the user's review, then wait for approval before merging.

## Post-Merge
1. rerun the acceptance tests in production or, if the acceptance tests are overly extensive, rerun a subset
2. record screenshots of the production acceptance tests the same way you did in preview mode
3. if there are no discrepancies then you can just let the user know that you have completed the post-merge acceptance tests.  you can also give them the screenshots for their review.
4. if there are discrepancies they should be explained. If there are major issues then you can get started on the fix in a new pull request using the same workflow but in this case it must be a human-reviewed acceptance because that means that something went really wrong 
5. After all post-merge production acceptance tests and screenshots are complete,
   close the GitHub pull-request tabs opened by this task, including any tab used
   to merge or verify the merge. Track task-opened tabs, close them in whichever
   browser was used, and verify they are closed before the final report.

Report the PR link, preview link (Vercel branch preview URL), acceptance results, screenshots, any untested
paths or blockers, and whether the PR is merged or awaiting approval.
