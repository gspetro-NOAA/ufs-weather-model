---
name: ufs-wm-pr-review
description: Review a UFS Weather Model pull request for commit-queue readiness, recursively checking submodules, component PRs, CI, tests, logs, labels, and PR-template completion.
---

# UFS Weather Model PR Review

Use this skill when asked to review a pull request in `ufs-community/ufs-weather-model` for readiness to enter final testing or the commit queue.

Do not modify the PR, merge code, add labels, approve reviews, start tests, or trigger ORTs unless the user separately requests that action.

## Review procedure

1. Identify the WM PR, target and source branches, head commits, linked component PRs, blocking PRs, and combined PRs.
2. Read the repository's current `.github/pull_request_template.md` and compare every applicable section with the PR body.
3. Inventory changed submodule gitlinks and reconcile them with the PR's subcomponent list and commit-message section.
4. Recursively inspect `.gitmodules` and changed submodules at every relevant level. Include nested locations such as UFSATM, UFSATM CCPP physics, CCPP submodules, and any other changed nested repository.
5. Inspect each component PR for the PR head SHA, approvals, maintainer/code-manager permissions, CI, and branch configuration.
6. Report each item as `PASS`, `NEEDS ACTION`, `BLOCKED / UNVERIFIABLE`, or `N/A`, with concise evidence and links.
7. Do not report a PR as ready if any required item is unresolved or unverified.

## PR and template checks

- Confirm the PR addresses a relevant WM issue or that an issue was created.
- Confirm all applicable sections of the PR template are complete.
- Confirm the commit-message section contains a short message for UFSWM and every changed component, including nested components.
- Confirm combined PRs have an updated title, description, sub-PR list, commit-message section, and closed issues.
- Confirm the subcomponent PR list is complete and correct:
  - Every changed subcomponent PR is listed in the WM PR.
  - No changed submodule is omitted.
  - No listed subcomponent is unrelated to the actual change.
- Confirm the priority, documentation, input-data, subcomponent branch-change, and library-change sections are handled correctly.
- Confirm labels are appropriate. Report missing or questionable labels but do not apply them during review.
- Confirm the GenAI disclosure is complete. If GenAI is listed as used, confirm the required NWS staff review checkbox is either checked or explicitly documented for later OMD CM review.
- Check whether the PR remains in draft until requirements are complete, as directed by the template.

## Hash, branch, and submodule checks

- Verify the WM PR is up to date with the intended target branch. Report stale or divergent state rather than assuming.
- For every changed gitlink, record the old SHA and new SHA. Verify the new SHA is the commit intended by the corresponding component PR.
- Verify the component PR itself contains the intended commit and is based on the correct component target.
- Inspect `.gitmodules` at the WM level and recursively at affected nested levels.
- For changed components, verify the developer's branch is configured at every required level, not merely the usual `develop`, `main`, or other default branch.
- At minimum, inspect nested UFSATM and CCPP locations when those components or C3 and other CCPP submodules change.
- Distinguish branch configuration from the checked-in gitlink SHA. Both must be verified.
- If a nested repository cannot be inspected locally or through available GitHub metadata, mark the check `BLOCKED / UNVERIFIABLE`; do not treat an incomplete checkout as a pass.

## Component review and approvals

- Verify every component PR has the required approvals.
- Verify approvers have the required maintainer or code-manager permissions for that component repository.
- Use branch protection, CODEOWNERS, repository rules, and actual review state as evidence.
- A WM PR approval or a review from an unqualified user does not replace the required component approval.
- If the required approval count or approver permission cannot be established, mark that item unresolved for a code manager.

## Input data and testing prerequisites

- Check the PR's input-data section against the actual change.
- If input data is added or changed, verify it is staged and accessible to the relevant tests.
- Mark missing staging or external evidence as `BLOCKED / UNVERIFIABLE`; a passing unrelated CI check does not prove input data is staged.
- Check whether Copilot review is complete and whether unresolved findings remain.
- Check all expected WM CI checks and all CI checks in linked component PRs.
- Report pending, skipped, failed, and passed checks individually.
- Do not count a passing WM check as component-PR CI.

### CCPP CI exception

A CCPP physics CI failure may be expected when a scheme PR adds a new variable. The CCPP CI host may use the latest host `main`/`develop` rather than the related UFSATM PR code, so newly added host metadata may not be visible.

Allow this exception only when:

- the change is specifically consistent with a new CCPP variable/metadata issue,
- the corresponding UFSATM PR is expected to add the host metadata, and
- the relevant PR records the reason for the expected failure.

Do not use this exception to dismiss unrelated CCPP failures or general CI failures.

## Regression tests and final testing

- Check for a PR-specific uploaded log named exactly `RegressionTests_<machine>.log`, where `<machine>` is one of:
  - `gaeac6`
  - `gaeac7`
  - `ursa`
  - `hercules`
  - `orion`
  - `wcoss2`
  - `nimbus`
- A pre-existing repository log or a log with a different name does not satisfy this requirement. Names containing `weekly` do not count.
- Confirm the log corresponds to this PR and the claimed test run.
- Check `tests/test_changes.list` in the WM PR:
  - It must be committed, even if empty.
  - If `No Baseline Changes` is selected, it must be empty.
  - If `PR Updates/Changes Baselines` or `PR Adds New Tests/Baselines` is selected, it must contain test entries formatted as `test_name compiler`.
  - Flag conflicts between the template selection, file contents, PR diff, and regression evidence.
- Confirm full Intel+GNU regression testing was run when applicable. Documentation-only and CI-only exceptions require clear evidence.
- Check ORT status. If the repository process requires triggering ORTs with a `<machine>-ORT` label, identify the required machine label but do not apply it or start testing unless authorized.
- Confirm all CI warnings, especially increased compile warnings, have been investigated.
- For baseline-changing PRs, add a reminder for the code manager to update `bl_date.conf` immediately before final testing begins. This is a CM handoff, not a developer readiness failure if it has not yet changed.

## Response format

Begin with one overall result:

- `Ready for final testing`
- `Not ready`
- `Unable to determine`

Then give a compact checklist grouped into:

1. `PASS`
2. `NEEDS ACTION`
3. `BLOCKED / UNVERIFIABLE`
4. `N/A`

Cite concrete evidence for every item. Include PR numbers or URLs, commit SHAs, file names, check names, review names, and machine names where available. End with code-manager reminders, especially `bl_date.conf` for baseline-changing PRs.

## Project-board status recommendations

When asked to evaluate whether this PR belongs in `ufs-community` project 70, also apply the `ufs-wm-pr-project-status` skill. Use the review results above as the prerequisite evidence; do not duplicate the review workflow in the project-board skill.

## Combined Copilot code review

When a PR has project status `Review`, or a code manager explicitly requests it, perform a combined code review that covers the WM PR and every linked subcomponent PR, recursively.

The Copilot assistant performing this skill must itself review the actual code diffs of the WM PR and all linked subcomponent PRs. The GitHub-requested WM-level Copilot review does not, by itself, cover nested subcomponent diffs; checking or requesting it is not a substitute for this combined review. An assistant review in this session is not the same as a GitHub-submitted review.

For the combined review:

1. Use `ufs-wm-pr-project-status` to identify that the PR is in `Review`, or accept the code-manager request as the trigger.
2. Inventory the WM diff and every linked subcomponent PR, recursively, and reconcile them with changed gitlinks to discover omissions. Record each PR's base and head SHA and the SHA actually pinned by its parent.
3. Retrieve and read the complete PR diff for WM and each component, including all pages and relevant surrounding code, tests, and nested submodule changes. Review against the PR's base and head; flag any mismatch between the reviewed head and the parent's pinned SHA. Do not assume a gitlink-only diff contains the component's code.
4. Independently review each diff for substantive bugs, regressions, incorrect scientific or computational behavior, and missing tests. Review the integrated changes across component boundaries, including interfaces, metadata, data flow, and configuration, as well as SHA and branch consistency.
5. Check the existing GitHub-requested WM Copilot review separately. Do not request a GitHub review or publish findings unless explicitly authorized.
6. Report findings with severity, affected PR, file and line, explanation of impact, and evidence. Include a coverage list with reviewed PRs and SHAs, plus any inaccessible, truncated, or otherwise unreviewed diffs. Mark the combined review incomplete if any required component cannot be reviewed; never substitute a readiness checklist or another review request for examining the code.
7. Recheck recorded head SHAs before reporting. If a reviewed PR has changed, review the new changes or report the affected coverage as stale.
8. Do not request or submit an approval, merge, label change, or status change as part of the combined review unless explicitly instructed.

The combined review should conclude with:

- GitHub-requested WM Copilot-review status, separately from this assistant's review
- WM and subcomponent PR coverage and reviewed SHAs
- blocking findings
- non-blocking findings
- unresolved/inaccessible repositories or PRs
- recommended next action
